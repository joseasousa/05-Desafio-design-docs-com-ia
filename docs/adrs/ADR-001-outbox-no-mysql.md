# ADR-001 — Padrão Outbox no MySQL para Publicação de Eventos de Webhook

**Status:** Aceito  
**Data:** 2026-06-26  
**Decisores:** Larissa (Tech Lead), Diego (Engenheiro Sênior), Bruno (Engenheiro Pleno)

---

## Status

Aceito.

## Contexto

O OMS precisa notificar clientes B2B externos quando o status de um pedido muda. A mudança de status já ocorre dentro de uma transação SQL que atualiza a tabela `orders`, insere um registro em `order_status_history` e ajusta `stockQuantity` nos produtos afetados (ver `src/modules/orders/order.service.ts`, método `changeStatus`).

A questão central era como garantir que a notificação fosse publicada **se e somente se** a transação de negócio comitar — sem criar acoplamento entre a disponibilidade do cliente externo e a integridade transacional do pedido.

---

## Decisão

Adotar o **padrão Outbox**: dentro da mesma transação SQL que executa a mudança de status, inserir um registro na tabela `webhook_outbox` contendo o payload renderizado do evento (snapshot no momento da inserção). Um worker separado lê essa tabela de forma assíncrona e realiza as chamadas HTTP.

O payload é renderizado e persistido no momento da inserção, não na hora do envio, para garantir que o evento reflita o estado exato da order no instante da transição de status.

---

## Alternativas Consideradas

### Chamada HTTP síncrona dentro da transação
Realizar o HTTP call diretamente no método `changeStatus`, ainda dentro de `prisma.$transaction`. Descartado porque: (1) um cliente lento ou indisponível travaria a transação e bloquearia outras mudanças de status; (2) se o cliente estiver fora do ar, seria necessário dar rollback na mudança de status do pedido, o que é semanticamente incorreto — o pedido mudou de status, a notificação é consequência, não pré-condição.

### Redis Streams como message broker externo
Publicar eventos num stream Redis após a transação comitar. Descartado porque: (1) introduz infra nova (Redis Cluster) que o time pequeno precisaria operar; (2) cria janela de falha entre o commit da transação e a publicação no Redis — se a aplicação cair nesse intervalo, o evento se perde; (3) o padrão Outbox resolve o mesmo problema com a infra MySQL já existente.

---

## Consequências

**Positivas:**
- Atomicidade garantida: evento só existe na outbox se a transação de negócio comitou; se ela fez rollback, o evento some junto.
- Sem nova infra: usa o MySQL já provisionado, sem Redis ou qualquer outro broker.
- Observabilidade natural: a tabela `webhook_outbox` é um log auditável de todos os eventos gerados.
- Compatível com o modelo de transações Prisma existente (`prisma.$transaction` / `TxClient`).

**Negativas / Trade-offs:**
- O worker precisa fazer polling, introduzindo latência mínima de 2 segundos (ver ADR-002).
- A tabela `webhook_outbox` cresce com o volume de pedidos; requer estratégia de arquivamento (definida como fora do escopo desta fase — eventos entregues são mantidos por 30 dias).
- A lógica de publicação precisa ser injetada dentro de `changeStatus` via função `publishWebhookEvent(tx, order, fromStatus, toStatus)`, aumentando o acoplamento leve entre o módulo de orders e o módulo de webhooks.
