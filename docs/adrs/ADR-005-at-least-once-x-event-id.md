# ADR-005 — Garantia At-Least-Once com X-Event-Id para Deduplicação

**Status:** Aceito  
**Data:** 2026-06-26  
**Decisores:** Diego (Engenheiro Sênior), Larissa (Tech Lead), Sofia (Engenheira de Segurança)

---

## Status

Aceito.

## Contexto

Com o padrão Outbox e a política de retry (ADR-001, ADR-003), existe cenário de entrega duplicada: o worker envia a chamada HTTP, o cliente recebe e processa, mas a resposta HTTP nunca chega ao worker (timeout de rede, crash do worker após o envio). Na próxima execução, o worker tenta novamente o mesmo evento. O cliente precisa de mecanismo para identificar e descartar duplicatas.

---

## Decisão

A plataforma garante semântica **at-least-once**: cada evento de mudança de status será entregue pelo menos uma vez; entregas duplicadas são possíveis e esperadas.

Para permitir deduplicação pelo cliente, cada evento recebe um **`event_id` UUID gerado no momento da inserção na outbox** e enviado no header `X-Event-Id` em todas as tentativas de entrega do mesmo evento. O `event_id` é estável — o mesmo evento reprocessado da DLQ via replay mantém o mesmo `event_id`. O cliente deduplica pelo `X-Event-Id` do lado dele.

---

## Alternativas Consideradas

### Semântica exactly-once
Garantir que cada evento seja entregue exatamente uma vez, nunca mais, nunca menos. Descartado porque: exige coordenação dos dois lados (cliente precisa confirmar processamento antes de a plataforma remover o evento), aumenta drasticamente a complexidade do protocolo e do worker. Não há demanda dos clientes por esta garantia; at-least-once com `X-Event-Id` resolve 99% dos casos práticos (padrão adotado por Stripe, GitHub).

### Semântica at-most-once (sem retry)
Tentar uma única vez; se falhar, não reenviar. Descartado porque: implica perda de eventos em caso de falha do cliente, que é exatamente o cenário que a feature precisa cobrir — clientes com manutenção planejada ou instabilidade momentânea não devem perder eventos de mudança de status.

---

## Consequências

**Positivas:**
- Implementação simples: `event_id` é um UUID gerado na inserção da outbox.
- O cliente tem controle total sobre a deduplicação no tempo e na granularidade que precisar.
- Padrão amplamente documentado e familiar para equipes de integração B2B.
- `event_id` estável em replays da DLQ — cliente que já processou o evento não reprocessa mesmo após replay manual.

**Negativas / Trade-offs:**
- Responsabilidade de deduplicação é do cliente, não da plataforma — deve ser comunicado claramente na documentação do portal de desenvolvedor (documentação a cargo de Marcos).
- Clientes que não implementarem deduplicação podem processar o mesmo evento de mudança de status mais de uma vez.
- O `event_id` deve ser persistido na tabela `webhook_outbox` e preservado em `webhook_dead_letter` para garantir estabilidade em replays.
