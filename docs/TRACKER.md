# Tracker de Rastreabilidade

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
| --- | --- | --- | --- | --- | --- |
| PRD-CTX-01 | docs/PRD.md | Contexto | Clientes B2B querem notificação em tempo real de mudança de status. | TRANSCRICAO | [09:00] Marcos |
| PRD-OBJ-01 | docs/PRD.md | Métrica | Notificação abaixo de 10 segundos atende expectativa de tempo real. | TRANSCRICAO | [09:02] Marcos |
| PRD-FR-01 | docs/PRD.md | Requisito Funcional | Cadastrar webhook outbound autenticado para cliente. | TRANSCRICAO | [09:31] Marcos |
| PRD-FR-02 | docs/PRD.md | Requisito Funcional | Cadastro recebe URL e lista de status de interesse. | TRANSCRICAO | [09:31] Marcos |
| PRD-FR-03 | docs/PRD.md | Requisito Funcional | Secret é gerada pela plataforma e devolvida na criação. | TRANSCRICAO | [09:31] Marcos |
| PRD-FR-04 | docs/PRD.md | Requisito Funcional | Listar webhooks de um customer. | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-05 | docs/PRD.md | Requisito Funcional | Editar configuração de webhook. | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-06 | docs/PRD.md | Requisito Funcional | Remover webhook. | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-07 | docs/PRD.md | Requisito Funcional | Rotacionar secret com grace period de 24 horas. | TRANSCRICAO | [09:21] Sofia |
| PRD-FR-08 | docs/PRD.md | Requisito Funcional | Inserir evento na outbox na mesma transação da mudança de status. | TRANSCRICAO | [09:06] Diego |
| PRD-FR-09 | docs/PRD.md | Requisito Funcional | Filtrar eventos na inserção da outbox conforme status assinados. | TRANSCRICAO | [09:34] Bruno |
| PRD-FR-10 | docs/PRD.md | Requisito Funcional | Worker entrega notificações HTTP assinadas. | TRANSCRICAO | [09:20] Sofia |
| PRD-FR-11 | docs/PRD.md | Requisito Funcional | Cliente consulta histórico das últimas entregas. | TRANSCRICAO | [09:34] Marcos |
| PRD-FR-12 | docs/PRD.md | Requisito Funcional | Endpoint admin permite replay manual de DLQ. | TRANSCRICAO | [09:18] Diego |
| PRD-NFR-01 | docs/PRD.md | Requisito Não Funcional | HTTP externo não deve ser síncrono dentro de status change. | TRANSCRICAO | [09:04] Bruno |
| PRD-NFR-02 | docs/PRD.md | Requisito Não Funcional | Worker usa polling de 2 segundos. | TRANSCRICAO | [09:09] Diego |
| PRD-NFR-03 | docs/PRD.md | Segurança | Entregas usam HMAC-SHA256. | TRANSCRICAO | [09:20] Sofia |
| PRD-NFR-04 | docs/PRD.md | Segurança | Cada endpoint tem secret única. | TRANSCRICAO | [09:21] Sofia |
| PRD-NFR-05 | docs/PRD.md | Segurança | Webhook deve usar HTTPS; HTTP é recusado. | TRANSCRICAO | [09:23] Sofia |
| PRD-NFR-06 | docs/PRD.md | Restrição | Payload limitado a 64KB. | TRANSCRICAO | [09:24] Diego |
| PRD-NFR-07 | docs/PRD.md | Decisão | Garantia at-least-once com deduplicação por X-Event-Id. | TRANSCRICAO | [09:24] Diego |
| PRD-OOS-01 | docs/PRD.md | Fora de Escopo | Email/fallback de alerta fica para fase futura. | TRANSCRICAO | [09:37] Larissa |
| PRD-OOS-02 | docs/PRD.md | Fora de Escopo | Dashboard visual fica fora desta fase. | TRANSCRICAO | [09:39] Larissa |
| PRD-OOS-03 | docs/PRD.md | Fora de Escopo | Rate limiting de saída será observado depois. | TRANSCRICAO | [09:39] Larissa |
| RFC-ALT-01 | docs/RFC.md | Alternativa Descartada | Chamada HTTP síncrona foi descartada. | TRANSCRICAO | [09:04] Bruno |
| RFC-ALT-02 | docs/RFC.md | Alternativa Descartada | Redis Streams foi descartado por nova infra/overengineering. | TRANSCRICAO | [09:07] Diego |
| RFC-ALT-03 | docs/RFC.md | Alternativa Descartada | Trigger MySQL para notificar worker foi descartada. | TRANSCRICAO | [09:09] Diego |
| RFC-ALT-04 | docs/RFC.md | Alternativa Descartada | Exactly-once foi descartado por complexidade de coordenação. | TRANSCRICAO | [09:25] Diego |
| RFC-OPEN-01 | docs/RFC.md | Questão em Aberto | Rate limiting de envio por cliente fica para observação futura. | TRANSCRICAO | [09:38] Diego |
| RFC-OPEN-02 | docs/RFC.md | Questão em Aberto | Escala com múltiplos workers exige decisão futura de particionamento/lock. | TRANSCRICAO | [09:13] Diego |
| RFC-OPEN-03 | docs/RFC.md | Questão em Aberto | Arquivamento de entregues após 30 dias está fora do escopo inicial. | TRANSCRICAO | [09:08] Diego |
| FDD-FLOW-01 | docs/FDD.md | Fluxo | `changeStatus` deve inserir outbox dentro da transação. | TRANSCRICAO | [09:40] Bruno |
| FDD-FLOW-02 | docs/FDD.md | Fluxo | Worker roda em processo separado, não na API. | TRANSCRICAO | [09:11] Diego |
| FDD-FLOW-03 | docs/FDD.md | Fluxo | Worker usa PrismaClient próprio no mesmo banco. | TRANSCRICAO | [09:29] Bruno |
| FDD-FLOW-04 | docs/FDD.md | Fluxo | Payload é snapshot renderizado na inserção. | TRANSCRICAO | [09:52] Larissa |
| FDD-CONTRACT-01 | docs/FDD.md | Contrato | CRUD de webhook inclui POST, PATCH, DELETE, GET. | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRACT-02 | docs/FDD.md | Contrato | Histórico de entregas em GET /webhooks/:id/deliveries. | TRANSCRICAO | [09:34] Marcos |
| FDD-CONTRACT-03 | docs/FDD.md | Contrato | Replay de DLQ em POST /admin/webhooks/dead-letter/:id/replay. | TRANSCRICAO | [09:18] Diego |
| FDD-CONTRACT-04 | docs/FDD.md | Contrato | Replay de DLQ exige role ADMIN. | TRANSCRICAO | [09:35] Sofia |
| FDD-HEADERS-01 | docs/FDD.md | Contrato | Headers incluem X-Event-Id, X-Signature, X-Timestamp e Content-Type. | TRANSCRICAO | [09:44] Diego |
| FDD-HEADERS-02 | docs/FDD.md | Contrato | Header X-Webhook-Id identifica endpoint cadastrado. | TRANSCRICAO | [09:44] Sofia |
| FDD-PAYLOAD-01 | docs/FDD.md | Contrato | Payload inclui event_id, event_type, timestamp, order_id, order_number, from_status, to_status, customer_id e total_cents. | TRANSCRICAO | [09:43] Diego |
| FDD-PAYLOAD-02 | docs/FDD.md | Restrição | Payload não envia items; cliente consulta GET /orders/:id se precisar. | TRANSCRICAO | [09:43] Diego |
| FDD-ERR-01 | docs/FDD.md | Padrão | Erros do módulo devem usar prefixo WEBHOOK_. | TRANSCRICAO | [09:28] Bruno |
| FDD-RES-01 | docs/FDD.md | Resiliência | Timeout HTTP outbound de 10 segundos. | TRANSCRICAO | [09:42] Diego |
| FDD-RES-02 | docs/FDD.md | Resiliência | Retry com backoff 1m/5m/30m/2h/12h. | TRANSCRICAO | [09:17] Diego |
| FDD-RES-03 | docs/FDD.md | Resiliência | DLQ em tabela separada com payload, motivo e timestamp. | TRANSCRICAO | [09:18] Diego |
| ADR-001 | docs/adrs/ADR-001-outbox-no-mysql.md | Decisão | Adotar Outbox no MySQL. | TRANSCRICAO | [09:06] Diego |
| ADR-002 | docs/adrs/ADR-002-worker-polling-processo-separado.md | Decisão | Worker em processo separado com polling de 2 segundos. | TRANSCRICAO | [09:11] Diego |
| ADR-003 | docs/adrs/ADR-003-retry-backoff-dlq.md | Decisão | Retry finito com backoff e DLQ. | TRANSCRICAO | [09:15] Diego |
| ADR-004 | docs/adrs/ADR-004-hmac-sha256-secret-por-endpoint.md | Decisão | HMAC-SHA256 com secret única por endpoint. | TRANSCRICAO | [09:20] Sofia |
| ADR-005 | docs/adrs/ADR-005-at-least-once-x-event-id.md | Decisão | At-least-once com X-Event-Id para deduplicação. | TRANSCRICAO | [09:25] Diego |
| ADR-006 | docs/adrs/ADR-006-reuso-padroes-projeto.md | Decisão | Reutilizar padrões existentes do projeto. | TRANSCRICAO | [09:30] Larissa |
| CODE-ORDER-01 | docs/FDD.md | Código | `OrderService.changeStatus` usa `prisma.$transaction`. | CODIGO | src/modules/orders/order.service.ts |
| CODE-ORDER-02 | docs/FDD.md | Código | Regras de transição ficam em `canTransition`, `shouldDebitStock` e `shouldReplenishStock`. | CODIGO | src/modules/orders/order.status.ts |
| CODE-PRISMA-01 | docs/FDD.md | Código | Banco usa Prisma com MySQL e ids UUID em modelos principais. | CODIGO | prisma/schema.prisma |
| CODE-AUTH-01 | docs/FDD.md | Código | Auth usa JWT e disponibiliza `requireRole('ADMIN')`. | CODIGO | src/middlewares/auth.middleware.ts |
| CODE-ERROR-01 | docs/FDD.md | Código | `AppError` define `statusCode`, `errorCode` e `details`. | CODIGO | src/shared/errors/app-error.ts |
| CODE-ERROR-02 | docs/FDD.md | Código | Classes HTTP existentes seguem códigos de erro estruturados. | CODIGO | src/shared/errors/http-errors.ts |
| CODE-ERROR-03 | docs/FDD.md | Código | Middleware central trata `AppError`, Zod e erros Prisma. | CODIGO | src/middlewares/error.middleware.ts |
| CODE-LOG-01 | docs/FDD.md | Código | Logger Pino existente deve ser reutilizado. | CODIGO | src/shared/logger/index.ts |
| CODE-ROUTES-01 | docs/FDD.md | Código | Rotas da API são registradas em `/api/v1` via `buildApiRouter`. | CODIGO | src/routes/index.ts |
| CODE-APP-01 | docs/FDD.md | Código | `buildControllers` instancia repositórios, services e controllers por módulo. | CODIGO | src/app.ts |
