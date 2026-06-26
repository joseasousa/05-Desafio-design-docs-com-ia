# ADR-006 — Reuso Máximo dos Padrões Existentes do Projeto

**Status:** Aceito  
**Data:** 2026-06-26  
**Decisores:** Larissa (Tech Lead), Bruno (Engenheiro Pleno), Diego (Engenheiro Sênior)

---

## Status

Aceito.

## Contexto

O OMS já possui convenções estabelecidas para estrutura de módulos, tratamento de erros, logging e validação. A decisão é se o módulo de webhooks segue essas convenções ou adota abordagens próprias.

---

## Decisão

O módulo de webhooks adota **reuso máximo** dos padrões existentes, sem introduzir novas dependências ou convenções paralelas:

1. **Estrutura de módulo:** `src/modules/webhooks/` com `webhook.controller.ts`, `webhook.service.ts`, `webhook.repository.ts`, `webhook.routes.ts`, `webhook.schemas.ts`, `webhook.processor.ts` — mesmo layout dos outros módulos (`orders`, `customers`, `products`, `users`).

2. **Erros:** subclasses de `AppError` (definida em `src/shared/errors/app-error.ts`) com prefixo `WEBHOOK_` nos códigos, seguindo o padrão de `InsufficientStockError` (`INSUFFICIENT_STOCK`) e `InvalidStatusTransitionError` (`INVALID_STATUS_TRANSITION`) em `src/shared/errors/http-errors.ts`. Exemplos: `WEBHOOK_NOT_FOUND`, `WEBHOOK_INVALID_URL`, `WEBHOOK_SECRET_REQUIRED`.

3. **Logging:** instância `logger` de `src/shared/logger/index.ts` (Pino). Nenhuma nova biblioteca de logging.

4. **Error middleware:** `src/middlewares/error.middleware.ts` já trata `AppError`, `ZodError` e `PrismaClientKnownRequestError`. Erros do módulo de webhooks são capturados sem alteração.

5. **Autenticação e autorização:** `authenticate` e `requireRole` de `src/middlewares/auth.middleware.ts`. O endpoint de replay de DLQ usa `requireRole('ADMIN')`.

6. **Validação:** schemas Zod, seguindo `src/modules/orders/order.schemas.ts` e congêneres.

7. **Worker entry-point:** `src/worker.ts` como entry-point separado, espelhando o padrão de `src/server.ts`.

---

## Alternativas Consideradas

### Novo framework de eventos/filas com suas próprias abstrações
Adotar BullMQ, Agenda.js ou similar, com suas próprias convenções de job, worker e retry. Descartado porque: introduz nova dependência de runtime, curva de aprendizado para o time e divergência de convenções de log e erro. O volume atual não justifica a abstração extra.

### Biblioteca de logging diferente (Winston, Morgan, etc.)
Adicionar Winston para o worker ter configuração independente. Descartado porque: Pino já está configurado com redaction de campos sensíveis e suporte a pino-pretty para desenvolvimento; consistência entre API e worker simplifica correlação de logs em produção.

---

## Consequências

**Positivas:**
- Curva de aprendizado zero para qualquer desenvolvedor do time que já conhece um módulo existente.
- Error middleware, auth e validação funcionam para o módulo de webhooks sem nenhuma alteração nos arquivos compartilhados.
- Rastreabilidade de erros uniforme: todos os erros seguem o mesmo formato JSON `{ error: { code, message, details } }`.
- `PrismaClient` é instanciado separadamente no worker (mesmo banco, mesma `DATABASE_URL`), pois `PrismaClient` é por processo, mas toda a lógica de modelo Prisma é compartilhada.

**Negativas / Trade-offs:**
- A injeção de `publishWebhookEvent(tx, order, fromStatus, toStatus)` dentro de `changeStatus` em `src/modules/orders/order.service.ts` cria um acoplamento leve entre o módulo de orders e o módulo de webhooks; deve ser implementada como função utilitária, não como import direto do service de webhooks, para não criar dependência circular.
