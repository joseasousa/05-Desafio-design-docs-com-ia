# FDD — Sistema de Webhooks de Notificação de Pedidos

## Contexto e Motivação Técnica

O OMS atual possui módulos Express/TypeScript organizados por domínio e persistência MySQL via Prisma. O fluxo de pedido já tem regras fortes de transição de status, ajuste transacional de estoque e auditoria em `order_status_history`.

A feature de webhooks deve se integrar a esse fluxo sem inserir chamadas HTTP externas na transação de pedido. A solução técnica é registrar eventos em uma outbox na mesma transação e entregar depois por worker separado.

## Objetivos Técnicos

- Persistir evento de webhook atomicamente com a mudança de status do pedido.
- Entregar notificações outbound para endpoints HTTPS configurados por cliente.
- Assinar cada entrega com HMAC-SHA256 usando secret por endpoint.
- Garantir `at-least-once` com deduplicação por `X-Event-Id`.
- Implementar retry finito com backoff e DLQ.
- Reutilizar padrões existentes do projeto: Prisma, Zod, `AppError`, Pino, `authenticate`, `requireRole` e middleware de erro.

## Escopo e Exclusões

**Escopo técnico:** novo módulo documentalmente especificado como `src/modules/webhooks`, novos modelos Prisma, novo worker, endpoints REST para configuração, entregas e replay.

**Exclusões:** email de alerta, dashboard visual, rate limiting de saída, arquivamento automático de entregues, webhooks inbound e semântica `exactly-once`.

## Modelagem Proposta

### `webhook_endpoints`

Armazena configuração do endpoint:

- `id` UUID.
- `customer_id` UUID.
- `url` HTTPS.
- `secret_hash` ou secret criptografada.
- `previous_secret_hash` opcional durante rotação.
- `previous_secret_expires_at` opcional.
- `subscribed_statuses` JSON/lista de `OrderStatus`.
- `active` boolean.
- `created_at`, `updated_at`.

### `webhook_outbox`

Armazena eventos pendentes/processando/entregues:

- `id` UUID, usado como `event_id`.
- `webhook_endpoint_id`.
- `order_id`, `customer_id`.
- `event_type`, sempre `order.status_changed` nesta fase.
- `payload` JSON snapshot.
- `status`: `pending`, `processing`, `delivered`, `failed`.
- `retry_count`, `next_retry_at`, `last_error`.
- `created_at`, `updated_at`, `delivered_at`.

Índices recomendados: `(status, next_retry_at, created_at)`, `(webhook_endpoint_id)`, `(order_id)`.

### `webhook_deliveries`

Histórico de tentativas:

- `id` UUID.
- `event_id`, `webhook_endpoint_id`.
- `attempt_number`.
- `request_headers`, `payload`.
- `response_status`, `response_body`.
- `duration_ms`.
- `success`.
- `error_code`, `error_message`.
- `created_at`.

### `webhook_dead_letter`

Eventos com retry esgotado:

- `id` UUID.
- `event_id` original.
- `webhook_endpoint_id`, `order_id`, `customer_id`.
- `payload` original.
- `failure_reason`, `last_response_status`.
- `failed_at`.
- `replayed_at`, `replayed_by_user_id` opcionais.

## Fluxos Detalhados

### Criação do evento na outbox

1. `PATCH /api/v1/orders/:id/status` chega ao módulo de pedidos.
2. `OrderService.changeStatus` abre `prisma.$transaction`.
3. O pedido é carregado, a transição é validada e o estoque é debitado/reposto quando aplicável.
4. A tabela `orders` é atualizada e `order_status_history` recebe a auditoria.
5. Ainda dentro do mesmo `tx`, a função `publishWebhookEvent(tx, order, fromStatus, toStatus)` consulta webhooks ativos do cliente e filtra os que assinam o status de destino.
6. Para cada endpoint elegível, a função monta o payload snapshot e insere uma linha em `webhook_outbox`.
7. Se a inserção na outbox falhar, a transação inteira falha; não deve existir status alterado sem evento registrado quando havia webhook elegível.

### Processamento pelo worker

1. `src/worker.ts` inicializa logger e PrismaClient próprio.
2. A cada 2 segundos, o processor busca batch pequeno de eventos `pending` com `next_retry_at <= now`.
3. O evento é marcado como `processing`.
4. O worker envia HTTP `POST` para `webhook_endpoints.url` com body JSON e headers assinados.
5. Resposta `2xx` marca evento como `delivered` e registra delivery com sucesso.
6. Timeout, erro de rede ou resposta não `2xx` registra delivery com falha e calcula próxima tentativa.

### Retry

Política decidida:

| Falha acumulada | Próxima tentativa |
| --- | --- |
| 1 | +1 minuto |
| 2 | +5 minutos |
| 3 | +30 minutos |
| 4 | +2 horas |
| 5 | +12 horas |
| Após esgotar | mover para DLQ |

O timeout HTTP por tentativa é de 10 segundos. O worker não deve bloquear indefinidamente esperando cliente lento.

### DLQ e replay

Ao esgotar as 5 tentativas, o worker move o evento para `webhook_dead_letter` com payload, motivo da falha e timestamp. O endpoint `POST /api/v1/admin/webhooks/dead-letter/:id/replay` exige `ADMIN`, registra quem executou e recoloca o evento na outbox como pendente para reprocessamento manual.

## Contratos Públicos

Todos os endpoints usam autenticação JWT no padrão existente. Exemplos omitem campos de auditoria quando irrelevantes.

### `POST /api/v1/webhooks`

Cria webhook para um cliente.

**Request**

```json
{
  "customerId": "8ed2a5b8-0d28-45b9-9f56-c92c945bdb7f",
  "url": "https://cliente.example.com/oms/webhooks",
  "subscribedStatuses": ["SHIPPED", "DELIVERED"]
}
```

**Response `201`**

```json
{
  "id": "7b090fa0-aefe-4a07-9fdc-a9c7b35a8424",
  "customerId": "8ed2a5b8-0d28-45b9-9f56-c92c945bdb7f",
  "url": "https://cliente.example.com/oms/webhooks",
  "subscribedStatuses": ["SHIPPED", "DELIVERED"],
  "active": true,
  "secret": "whsec_gerada_apenas_uma_vez",
  "createdAt": "2026-06-26T12:00:00.000Z"
}
```

**Erros:** `400 WEBHOOK_INVALID_URL`, `400 WEBHOOK_STATUS_REQUIRED`, `404 NOT_FOUND`.

### `GET /api/v1/webhooks?customerId=:customerId`

Lista webhooks de um cliente.

**Response `200`**

```json
{
  "items": [
    {
      "id": "7b090fa0-aefe-4a07-9fdc-a9c7b35a8424",
      "customerId": "8ed2a5b8-0d28-45b9-9f56-c92c945bdb7f",
      "url": "https://cliente.example.com/oms/webhooks",
      "subscribedStatuses": ["SHIPPED", "DELIVERED"],
      "active": true,
      "createdAt": "2026-06-26T12:00:00.000Z"
    }
  ],
  "page": 1,
  "pageSize": 20,
  "total": 1
}
```

### `PATCH /api/v1/webhooks/:id`

Atualiza URL, status assinados ou estado ativo.

**Request**

```json
{
  "url": "https://cliente.example.com/new-webhook",
  "subscribedStatuses": ["PAID", "SHIPPED", "DELIVERED"],
  "active": true
}
```

**Response `200`**

```json
{
  "id": "7b090fa0-aefe-4a07-9fdc-a9c7b35a8424",
  "url": "https://cliente.example.com/new-webhook",
  "subscribedStatuses": ["PAID", "SHIPPED", "DELIVERED"],
  "active": true,
  "updatedAt": "2026-06-26T12:20:00.000Z"
}
```

### `DELETE /api/v1/webhooks/:id`

Remove ou desativa webhook.

**Response `204`** sem body.

### `POST /api/v1/webhooks/:id/rotate-secret`

Gera nova secret e mantém a anterior válida por 24 horas.

**Response `200`**

```json
{
  "id": "7b090fa0-aefe-4a07-9fdc-a9c7b35a8424",
  "secret": "whsec_nova_secret_apenas_uma_vez",
  "previousSecretExpiresAt": "2026-06-27T12:00:00.000Z"
}
```

### `GET /api/v1/webhooks/:id/deliveries`

Consulta histórico das últimas entregas.

**Response `200`**

```json
{
  "items": [
    {
      "id": "1bf18d57-8b1b-43fa-92d5-dac57e656d4a",
      "eventId": "4dd2c771-e6dd-4ce2-af40-065c2f915f51",
      "success": false,
      "responseStatus": 500,
      "durationMs": 10000,
      "attemptNumber": 2,
      "createdAt": "2026-06-26T12:10:00.000Z"
    }
  ],
  "page": 1,
  "pageSize": 100,
  "total": 1
}
```

### `POST /api/v1/admin/webhooks/dead-letter/:id/replay`

Reprocessa evento em DLQ. Exige `requireRole('ADMIN')`.

**Request**

```json
{
  "reason": "Cliente confirmou retorno do endpoint após manutenção"
}
```

**Response `202`**

```json
{
  "deadLetterId": "673d5248-309a-4fef-a6c6-3764ca1e2814",
  "eventId": "4dd2c771-e6dd-4ce2-af40-065c2f915f51",
  "status": "queued"
}
```

## Contrato Outbound para o Cliente

**Request enviado pelo worker**

```http
POST /oms/webhooks HTTP/1.1
Content-Type: application/json
X-Event-Id: 4dd2c771-e6dd-4ce2-af40-065c2f915f51
X-Webhook-Id: 7b090fa0-aefe-4a07-9fdc-a9c7b35a8424
X-Signature: sha256=...
X-Timestamp: 2026-06-26T12:00:02.000Z
```

```json
{
  "event_id": "4dd2c771-e6dd-4ce2-af40-065c2f915f51",
  "event_type": "order.status_changed",
  "timestamp": "2026-06-26T12:00:00.000Z",
  "order_id": "ecdb87ef-a8c1-4a64-ae7b-1cc9726cdde5",
  "order_number": "ORD-000123",
  "from_status": "PROCESSING",
  "to_status": "SHIPPED",
  "customer_id": "8ed2a5b8-0d28-45b9-9f56-c92c945bdb7f",
  "total_cents": 15990
}
```

Itens do pedido não são enviados para manter payload enxuto. Clientes que precisarem de detalhes devem consultar `GET /orders/:id`.

## Matriz de Erros Previstas

| Código | HTTP | Quando ocorre |
| --- | --- | --- |
| `WEBHOOK_NOT_FOUND` | 404 | Webhook não encontrado. |
| `WEBHOOK_INVALID_URL` | 400 | URL não é HTTPS ou é inválida. |
| `WEBHOOK_SECRET_REQUIRED` | 400 | Operação exige secret ausente/inválida. |
| `WEBHOOK_STATUS_REQUIRED` | 400 | Lista de status está vazia ou inválida. |
| `WEBHOOK_PAYLOAD_TOO_LARGE` | 422 | Payload renderizado excede 64KB. |
| `WEBHOOK_DELIVERY_TIMEOUT` | 504 | Endpoint externo não respondeu em 10 segundos. |
| `WEBHOOK_DELIVERY_FAILED` | 502 | Endpoint externo retornou erro ou falha de rede. |
| `WEBHOOK_DLQ_NOT_FOUND` | 404 | Registro de DLQ não encontrado para replay. |
| `WEBHOOK_REPLAY_FORBIDDEN` | 403 | Usuário sem role `ADMIN` tenta replay. |
| `WEBHOOK_SECRET_ROTATION_CONFLICT` | 409 | Rotação solicitada durante grace period ativo, se a implementação bloquear rotação concorrente. |

## Estratégias de Resiliência

- **Timeout:** 10 segundos por chamada HTTP outbound.
- **Retry:** 5 tentativas com backoff `1m/5m/30m/2h/12h`.
- **DLQ:** eventos esgotados saem da outbox principal e vão para tabela separada.
- **Idempotência:** `X-Event-Id` fixo por evento permite deduplicação externa.
- **Falha de outbox:** erro ao inserir outbox aborta a transação de status.
- **Payload snapshot:** evento reflete o estado no momento da transição, mesmo se o pedido mudar depois.

## Observabilidade

**Métricas:**

- `webhook_outbox_pending_total`
- `webhook_delivery_success_total`
- `webhook_delivery_failure_total`
- `webhook_delivery_duration_ms`
- `webhook_dlq_total`
- `webhook_retry_scheduled_total`

**Logs estruturados com Pino:**

- `webhook_event_enqueued`
- `webhook_delivery_started`
- `webhook_delivery_succeeded`
- `webhook_delivery_failed`
- `webhook_event_moved_to_dlq`
- `webhook_dlq_replayed`

Campos recomendados: `eventId`, `webhookId`, `orderId`, `customerId`, `attemptNumber`, `durationMs`, `responseStatus`, `errorCode`.

**Tracing:**

- Propagar `requestId` quando evento nasce de request HTTP.
- Criar span/trace lógico para `order.status_changed -> webhook_outbox -> webhook_delivery`.
- Correlacionar `X-Event-Id` nos logs da API e worker.

## Integração com o Sistema Existente

- `src/modules/orders/order.service.ts`: estender `changeStatus` para chamar `publishWebhookEvent(tx, order, fromStatus, toStatus)` dentro de `prisma.$transaction`, após atualizar pedido/histórico e antes do commit.
- `src/modules/orders/order.status.ts`: reutilizar `OrderStatus` e regras de transição existentes para garantir que webhooks só sejam emitidos após transições válidas.
- `prisma/schema.prisma`: adicionar modelos `WebhookEndpoint`, `WebhookOutbox`, `WebhookDelivery` e `WebhookDeadLetter`, preservando padrão UUID e mapeamento para tabelas snake_case.
- `src/middlewares/auth.middleware.ts`: reutilizar `authenticate` em todos os endpoints e `requireRole('ADMIN')` no replay de DLQ.
- `src/shared/errors/app-error.ts` e `src/shared/errors/http-errors.ts`: criar erros do módulo como subclasses/padrões `AppError`, com códigos `WEBHOOK_*`.
- `src/middlewares/error.middleware.ts`: aproveitar tratamento existente de `AppError`, `ZodError` e erros Prisma sem criar middleware novo.
- `src/shared/logger/index.ts`: usar logger Pino atual para API e worker, mantendo redaction de dados sensíveis.
- `src/routes/index.ts`: registrar `buildWebhookRouter` em `/webhooks` e rota admin em `/admin/webhooks`.
- `src/app.ts`: instanciar repository/service/controller do módulo de webhooks em `buildControllers`, seguindo o padrão de `orders`, `products` e `customers`.

## Dependências e Compatibilidade

- Node.js >= 20, TypeScript e Express já existentes.
- Prisma 5 e MySQL já configurados.
- `uuid` já presente para identificadores.
- `zod` já presente para validação de payloads.
- Nenhuma fila externa, broker ou biblioteca de logging nova deve ser introduzida nesta fase.

## Critérios de Aceite Técnicos

- Mudança de status com webhook elegível cria outbox na mesma transação.
- Evento não é criado quando nenhum webhook ativo assina o status.
- Worker processa eventos pendentes por polling de 2 segundos.
- Entrega outbound contém headers e payload especificados.
- HMAC é calculado sobre o body enviado.
- URL HTTP é rejeitada na criação/edição.
- Payload acima de 64KB falha com `WEBHOOK_PAYLOAD_TOO_LARGE`.
- Falhas seguem backoff e chegam a DLQ após tentativas esgotadas.
- Replay exige `ADMIN` e registra usuário responsável.
- Logs e métricas permitem rastrear evento por `eventId`.

## Riscos e Mitigação

| Risco | Mitigação |
| --- | --- |
| Crescimento da outbox afetar polling. | Índices por status/created_at e arquivamento futuro. |
| Cliente não deduplica eventos. | Documentar `at-least-once` e enviar `X-Event-Id` em todas as tentativas. |
| Secret ser exposta. | Secret por endpoint, HTTPS obrigatório e rotação com grace period. |
| Worker cair durante processamento. | Eventos permanecem persistidos e voltam a ser processados por estado/retry. |
| Múltiplos workers quebrarem ordering por pedido. | Manter single-worker nesta fase; estudar particionamento por `order_id` antes de escalar. |
