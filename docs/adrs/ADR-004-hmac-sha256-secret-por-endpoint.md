# ADR-004 — Autenticação HMAC-SHA256 com Secret por Endpoint e Rotação com Grace Period

**Status:** Aceito  
**Data:** 2026-06-26  
**Decisores:** Sofia (Engenheira de Segurança), Larissa (Tech Lead), Diego (Engenheiro Sênior)

---

## Status

Aceito.

## Contexto

O worker envia payloads com dados de pedidos para endpoints HTTP externos fora da infraestrutura da plataforma. O cliente receptor precisa conseguir verificar que a requisição veio genuinamente do nosso sistema e que o payload não foi adulterado em trânsito. A solução de autenticação precisa ser padronizada o suficiente para que clientes implementem do lado deles sem fricção.

---

## Decisão

Utilizar **HMAC-SHA256** para assinar o corpo (body) de cada requisição. A assinatura é enviada no header `X-Signature`. Cada endpoint de webhook cadastrado tem uma **secret única e independente** — não existe secret global da plataforma. A secret é gerada pela plataforma no momento do cadastro e devolvida ao cliente naquele único momento.

A secret é **rotacionável**: o cliente pode solicitar uma nova via endpoint da API. Durante a rotação, a secret antiga permanece válida por **24 horas** em paralelo com a nova (grace period), permitindo que o cliente atualize seus sistemas sem downtime. Após 24 horas, a secret antiga é invalidada.

Requisito complementar: URLs de webhook devem obrigatoriamente usar HTTPS — URLs HTTP são recusadas na criação com erro de validação (validação Zod no schema, não decisão arquitetural separada).

---

## Alternativas Consideradas

### Secret global da plataforma (uma secret para todos os endpoints)
Uma única secret compartilhada com todos os clientes. Descartado porque: o vazamento de uma secret por um cliente (ex: exposta em log de aplicação — situação já ocorrida com cliente do time) compromete todos os endpoints de todos os clientes da plataforma. Secret por endpoint isola o blast radius.

### OAuth2 com fluxo client credentials
Fluxo de autenticação mútua OAuth2 ou mTLS entre plataforma e cliente. Descartado porque: exige que cada cliente configure um authorization server ou gerencie certificados, aumentando significativamente a barreira de integração. HMAC-SHA256 é o padrão de mercado adotado por Stripe, GitHub e Shopify — bibliotecas e exemplos são abundantes para qualquer linguagem.

---

## Consequências

**Positivas:**
- Secret por endpoint limita o impacto de um vazamento ao escopo do endpoint afetado.
- HMAC-SHA256 é amplamente suportado por SDKs de todas as linguagens relevantes.
- Grace period de 24h permite rotação sem janela de downtime.
- Header `X-Timestamp` enviado junto permite ao cliente detectar replay attacks (timestamp muito antigo → recusa).

**Negativas / Trade-offs:**
- A secret deve ser armazenada de forma segura (hash ou criptografada) na tabela `webhook_endpoints`; a versão em texto plano é exposta apenas uma vez, no momento da criação.
- A lógica de rotação (duas secrets válidas em paralelo) adiciona complexidade: o worker precisa saber qual secret usar para assinar (sempre a mais recente), e o cliente valida contra qualquer das duas ativas.
- A revisão do código de geração de secret e da lógica HMAC deve ser feita por Sofia antes do deploy.
