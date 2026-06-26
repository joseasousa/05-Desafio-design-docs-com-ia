# ADR-003 — Política de Retry com Backoff Exponencial e Dead Letter Queue

**Status:** Aceito  
**Data:** 2026-06-26  
**Decisores:** Larissa (Tech Lead), Diego (Engenheiro Sênior)

---

## Status

Aceito.

## Contexto

As chamadas HTTP do worker para os endpoints dos clientes podem falhar: cliente indisponível, timeout (limite de 10 segundos), erro 5xx. A política de reenvio deve balancear resiliência (cobrir janelas de manutenção do cliente) com não manter eventos pendurados indefinidamente caso o cliente tenha saído permanentemente.

---

## Decisão

O worker aplica **retry finito com backoff** com **5 tentativas de reenvio** antes de considerar o evento com falha permanente. Os intervalos definidos na reunião são:

| Falha acumulada | Próxima tentativa |
|-----------|------------------------|
| 1 | +1 minuto |
| 2 | +5 minutos |
| 3 | +30 minutos |
| 4 | +2 horas |
| 5 | +12 horas |
| Após esgotar a janela | mover para DLQ |

Janela total desde a primeira falha até a decisão de DLQ: aproximadamente 15 horas, conforme aceito na reunião.

Após esgotar as tentativas, o evento é movido para uma tabela `webhook_dead_letter` separada, com payload original, motivo da falha e timestamp. Um endpoint admin (`POST /admin/webhooks/dead-letter/:id/replay`) permite recolocar o evento na outbox como pendente para reprocessamento manual.

---

## Alternativas Consideradas

### Retry indefinido com backoff exponencial
Retentar sem limite de tentativas, apenas com backoff crescente. Descartado porque: eventos de clientes que saíram permanentemente ficariam na outbox para sempre, consumindo espaço e poluindo métricas. Com janela de 15 horas e 5 tentativas já cobre indisponibilidades de manutenção planejada longa.

### 3 tentativas com backoff mais curto
Limite de 3 retries com intervalos menores. Descartado porque: histórico real do time mostra clientes com janelas de manutenção de até 2 horas — com 3 tentativas em 30 minutos totais, eventos seriam descartados antes de o cliente voltar.

### DLQ marcada como campo `status = failed` na própria tabela `webhook_outbox`
Manter eventos com falha permanente na outbox com status `failed`. Descartado porque: a leitura da outbox fica mais complexa (precisa excluir `failed` dos polls), o tamanho da tabela principal cresce sem necessidade, e a separação em tabela dedicada facilita debug, auditoria e reprocessamento manual.

---

## Consequências

**Positivas:**
- Cobre indisponibilidades de até ~14 horas sem perder o evento.
- DLQ separada mantém a outbox principal enxuta e rápida para poll.
- Endpoint de replay permite recuperação operacional sem deploy.
- Motivo de falha persiste na DLQ para análise de causa raiz.

**Negativas / Trade-offs:**
- Com 5 retries e backoffs longos, a notificação pode chegar com até 14 horas de atraso em caso de falha total — aceitável para manutenção, mas o cliente precisa estar ciente.
- O worker precisa controlar o estado de `retry_count` e `next_retry_at` em cada linha da outbox.
- Reprocessamento manual via endpoint admin exige role ADMIN e auditoria de quem executou.
