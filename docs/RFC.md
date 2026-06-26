# RFC — Sistema de Webhooks de Notificação de Pedidos

## Metadados

| Campo | Valor |
| --- | --- |
| Autor | Jose Alves, com suporte de Claude Code (Claude Sonnet 4.6) |
| Status | Proposto |
| Data | 2026-06-26 |
| Revisores | Larissa, Marcos, Bruno, Diego, Sofia |
| Documentos relacionados | [PRD](./PRD.md), [FDD](./FDD.md), [Tracker](./TRACKER.md) |

## TL;DR

Propomos implementar webhooks outbound para mudanças de status de pedidos usando o padrão Outbox no MySQL existente. A mudança de status continua sendo confirmada transacionalmente no OMS; a notificação externa passa a ser registrada na outbox dentro da mesma transação e entregue depois por um worker Node.js separado, em polling a cada 2 segundos.

A entrega será assinada com HMAC-SHA256 usando secret única por endpoint. A garantia será `at-least-once`, com `X-Event-Id` para deduplicação do lado do cliente. Falhas terão retry com backoff `1m/5m/30m/2h/12h` e, ao esgotar as tentativas, o evento irá para DLQ com replay manual por endpoint admin.

## Contexto e Problema

Três clientes B2B pediram notificação quase em tempo real quando pedidos mudarem de status. Hoje eles consultam `GET /orders` repetidamente, o que aumenta latência e custo de integração. A expectativa de "tempo real" foi definida como atraso abaixo de 10 segundos.

O OMS atual não possui mecanismo de eventos, filas ou notificações externas. O módulo de pedidos já possui transação crítica em `OrderService.changeStatus`: valida transição, ajusta estoque, atualiza `orders` e registra `order_status_history`. A solução não pode acoplar essa transação a chamadas HTTP de clientes externos.

## Proposta Técnica

Criar um módulo `src/modules/webhooks` seguindo o padrão dos demais domínios. O módulo gerencia configurações de endpoints, secrets, histórico de entregas, outbox e DLQ.

Quando `changeStatus` confirmar uma transição elegível, uma função de publicação recebe o `tx` Prisma da transação atual e insere um evento em `webhook_outbox`. O payload é renderizado nesse momento para preservar o snapshot da mudança.

Um worker separado, com entry-point planejado `src/worker.ts`, consulta eventos pendentes em batches pequenos a cada 2 segundos, envia HTTP para os endpoints configurados, registra entregas e atualiza estado da outbox. O worker usa o mesmo banco e mesma stack TypeScript/Prisma da API, mas roda em processo separado.

A entrega externa usará:

- HMAC-SHA256 no body e header `X-Signature`.
- Secret única por endpoint e rotacionável com 24 horas de grace period.
- Headers `X-Event-Id`, `X-Webhook-Id`, `X-Timestamp` e `Content-Type: application/json`.
- Timeout de 10 segundos por chamada.
- Semântica `at-least-once`, com deduplicação pelo cliente.

## Alternativas Consideradas

### Chamada HTTP síncrona dentro de `changeStatus`

Descartada porque clientes lentos ou indisponíveis travariam a transação de pedidos. A reunião também descartou rollback da mudança de status por falha na notificação: o pedido mudou de estado e a notificação é consequência, não pré-condição.

### Redis Streams ou broker externo

Descartado por exigir nova infraestrutura para um time pequeno. O outbox no MySQL existente atende a necessidade sem Redis Cluster e evita janela de falha entre commit SQL e publicação em broker externo.

### Trigger MySQL para acordar worker

Descartada porque triggers MySQL não notificam processos externos de forma nativa. Soluções improvisadas, como escrever arquivo ou chamar endpoint interno, adicionariam complexidade sem necessidade, já que polling de 2 segundos atende o requisito de 10 segundos.

### Exactly-once

Descartada porque exigiria coordenação complexa entre OMS e clientes externos. A decisão foi `at-least-once` com `X-Event-Id`, seguindo padrão comum de mercado.

## Questões em Aberto

- **Rate limiting de saída por cliente:** citado como preocupação, mas decidido para observação posterior.
- **Escala com múltiplos workers:** nesta fase, single-worker preserva ordering por `order_id` de forma implícita. Escalar exigirá particionamento por `order_id` ou locking.
- **Arquivamento de eventos entregues:** eventos entregues podem ser arquivados após 30 dias, mas isso ficou fora do escopo da primeira fase.

## Impacto e Riscos

- **Impacto operacional:** será necessário operar um processo worker adicional além da API.
- **Impacto no banco:** novas tabelas e índices para endpoints, outbox, deliveries e DLQ.
- **Risco de duplicidade:** clientes podem receber o mesmo evento mais de uma vez; mitigado por `X-Event-Id`.
- **Risco de segurança:** payloads saem da infra para endpoints externos; mitigado por HTTPS obrigatório, HMAC-SHA256 e secret por endpoint.
- **Risco de backlog:** se muitos endpoints falharem, outbox/DLQ podem crescer; mitigado por índices, retry finito e monitoramento.

## Decisões Relacionadas

- [ADR-001 — Padrão Outbox no MySQL](./adrs/ADR-001-outbox-no-mysql.md)
- [ADR-002 — Worker em Processo Separado com Polling](./adrs/ADR-002-worker-polling-processo-separado.md)
- [ADR-003 — Retry com Backoff e DLQ](./adrs/ADR-003-retry-backoff-dlq.md)
- [ADR-004 — HMAC-SHA256 com Secret por Endpoint](./adrs/ADR-004-hmac-sha256-secret-por-endpoint.md)
- [ADR-005 — At-Least-Once com X-Event-Id](./adrs/ADR-005-at-least-once-x-event-id.md)
- [ADR-006 — Reuso dos Padrões do Projeto](./adrs/ADR-006-reuso-padroes-projeto.md)
