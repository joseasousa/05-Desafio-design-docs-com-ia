# ADR-002 — Worker em Processo Separado com Polling de 2 Segundos

**Status:** Aceito  
**Data:** 2026-06-26  
**Decisores:** Larissa (Tech Lead), Diego (Engenheiro Sênior), Bruno (Engenheiro Pleno)

---

## Status

Aceito.

## Contexto

Definido o padrão Outbox (ADR-001), a questão seguinte é como o worker lê a tabela `webhook_outbox` e dispara as chamadas HTTP. O requisito de latência dos clientes é "abaixo de 10 segundos" para considerar a notificação em tempo real. O MySQL em uso não tem mecanismo de notificação push nativo equivalente ao `NOTIFY/LISTEN` do PostgreSQL.

---

## Decisão

O worker executa como **processo Node.js separado**, com um entry-point próprio (`src/worker.ts`, análogo ao `src/server.ts` existente), invocado por um script `npm run worker`. Ele executa um loop de polling: a cada **2 segundos**, busca eventos com status `pendente` na tabela `webhook_outbox` (ordenados por `created_at`), processa um batch e marca os processados como `entregue` ou `falhou`.

O worker instancia seu próprio `PrismaClient` — mesmo `DATABASE_URL`, mas instância separada, pois `PrismaClient` é por processo. A lógica de processamento fica em `src/modules/webhooks/webhook.processor.ts`.

A garantia de ordering é implícita: com single-worker e ordering por `created_at`, eventos de um mesmo `order_id` chegam ao cliente na sequência correta. Ordenação global entre pedidos diferentes não é garantida nem foi requisitada.

---

## Alternativas Consideradas

### Trigger MySQL + notificação ao worker
Usar uma trigger no banco que, ao inserir na `webhook_outbox`, escrevesse num arquivo ou chamasse um endpoint para acordar o worker. Descartado porque: (1) MySQL triggers executam SQL, não notificam processos externos; (2) qualquer improviso (arquivo, endpoint interno) adiciona complexidade e pontos de falha sem ganho real de latência, já que polling de 2 segundos atende o requisito de 10 segundos com folga.

### Worker in-process na mesma instância da API
Rodar o loop de polling dentro do processo Express via `setInterval`. Descartado porque: se a API reiniciar (deploy, crash), o worker para de processar enquanto a API não sobe — janela de parada acoplada ao ciclo de vida da API. Processo separado pode ser reiniciado e escalado independentemente.

### Múltiplos workers em paralelo
Rodar N instâncias do worker para throughput maior. Descartado para esta fase porque perde a garantia de ordering por `order_id` sem implementar particionamento ou lock pessimista por `order_id`. Registrado como limitação conhecida: se a necessidade de escalar surgir, implementar particionamento ou `SELECT ... FOR UPDATE SKIP LOCKED` por `order_id`.

---

## Consequências

**Positivas:**
- Ciclos de vida desacoplados: API e worker podem reiniciar, escalar e ser monitorados independentemente.
- Latência atende o requisito: pior caso de 2 segundos de atraso, dentro do limite de 10 segundos exigido pelos clientes.
- Implementação simples: sem dependências novas; mesmo Prisma e mesma stack TypeScript da API.

**Negativas / Trade-offs:**
- Polling consome conexão de banco a cada 2 segundos mesmo quando não há eventos — custo baixo mas não zero.
- Ordering entre pedidos diferentes não é garantida; apenas ordering por `created_at` dentro de single-worker.
- Exige orquestração adicional em produção (processo supervisor, health check separado do da API).
