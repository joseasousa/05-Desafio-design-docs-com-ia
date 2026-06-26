# PRD — Sistema de Webhooks de Notificação de Pedidos

**Data:** 2026-06-26  
**Status:** Proposto para implementação  
**Fonte principal:** `TRANSCRICAO.md` e código atual do OMS

## Resumo e Contexto da Feature

O OMS atende clientes B2B que precisam acompanhar mudanças de status de pedidos. Hoje, clientes como Atlas Comercial, MaxDistribuição e Nova Cargo consultam periodicamente os endpoints de pedidos para descobrir se houve mudança, o que torna a integração lenta, custosa e dependente de polling do lado do cliente.

A feature proposta cria um sistema de webhooks outbound para notificar clientes externos quando o status de um pedido muda. O sistema deve ser assíncrono, seguro, rastreável e integrado ao fluxo transacional existente de pedidos.

## Problema e Motivação

Clientes B2B precisam ser informados quase em tempo real sobre mudanças de status de pedidos. A ausência de notificação ativa gera três problemas:

- Integrações dos clientes ficam lentas, pois dependem de chamadas repetidas ao OMS.
- O custo operacional aumenta para clientes que precisam consultar `GET /orders` em intervalos curtos.
- Existe risco comercial: a Atlas Comercial indicou possibilidade de migrar para concorrente se a solução não for entregue até o fim do trimestre.

## Público-Alvo e Cenários de Uso

**Público-alvo:** clientes B2B integrados ao OMS, especialmente times técnicos de clientes que automatizam logística, faturamento ou atendimento a partir do status dos pedidos.

**Cenários principais:**

- Um cliente cadastra um endpoint HTTPS para receber eventos de pedidos.
- Um cliente escolhe quais status deseja receber, por exemplo apenas `SHIPPED` e `DELIVERED`.
- Quando o status de um pedido muda, o OMS registra o evento e envia a notificação ao endpoint configurado.
- Um cliente consulta histórico de entregas para entender sucessos, falhas, payloads e tempo de resposta.
- Um administrador reprocessa manualmente eventos que caíram em DLQ.

## Objetivos e Métricas de Sucesso

- Reduzir a dependência de polling em `GET /orders` para clientes B2B integrados.
- Entregar notificações de mudança de status com latência percebida abaixo de 10 segundos em condições normais, atendendo a expectativa explicitada pelos clientes.
- Garantir que toda mudança de status com webhook elegível gere um evento persistido atomicamente junto com a transação de pedido.
- Prover mecanismo de retry para indisponibilidades temporárias do cliente, com 5 tentativas e janela de backoff de até aproximadamente 15 horas.
- Permitir que clientes dedupliquem eventos por `X-Event-Id`, aceitando semântica `at-least-once`.

## Escopo

### Incluso

- Cadastro de endpoints de webhook por cliente.
- Geração de secret por endpoint no momento do cadastro.
- Validação obrigatória de URL HTTPS.
- Configuração de filtros por status de pedido.
- Edição, remoção/desativação e listagem de webhooks.
- Rotação de secret com grace period de 24 horas.
- Criação de eventos de webhook quando pedidos mudarem de status.
- Persistência de eventos via outbox em MySQL.
- Worker separado da API, com polling a cada 2 segundos.
- Entrega HTTP com assinatura HMAC-SHA256.
- Retry com backoff `1m/5m/30m/2h/12h` e DLQ separada.
- Histórico de entregas por webhook.
- Replay manual de DLQ por endpoint administrativo com role `ADMIN`.

### Fora de Escopo

- Email ou alerta automático para clientes quando um webhook falhar repetidas vezes; a reunião registrou isso como fase futura.
- Dashboard visual para o cliente; apenas endpoints de API entram nesta fase.
- Rate limiting de envio por cliente; deve ser observado e decidido depois.
- Arquivamento/limpeza automática de eventos entregues após 30 dias; citado como estratégia posterior.
- Webhooks inbound, isto é, clientes enviando eventos para o OMS.
- Garantia `exactly-once`; a semântica escolhida é `at-least-once`.

## Requisitos Funcionais

| ID | Requisito |
| --- | --- |
| PRD-FR-01 | O sistema deve permitir cadastrar webhook outbound autenticado para um cliente. |
| PRD-FR-02 | O cadastro deve receber URL HTTPS e lista de status de pedido de interesse. |
| PRD-FR-03 | A secret deve ser gerada pela plataforma e devolvida ao cliente na criação. |
| PRD-FR-04 | O sistema deve permitir listar webhooks associados a um cliente. |
| PRD-FR-05 | O sistema deve permitir editar configurações de webhook, incluindo URL, ativo/inativo e status monitorados. |
| PRD-FR-06 | O sistema deve permitir remover ou desativar um webhook. |
| PRD-FR-07 | O sistema deve permitir rotacionar a secret, mantendo a anterior válida por 24 horas. |
| PRD-FR-08 | Ao mudar status de pedido, o OMS deve inserir evento na outbox dentro da mesma transação da mudança. |
| PRD-FR-09 | O sistema deve filtrar eventos na inserção da outbox conforme os status configurados no webhook. |
| PRD-FR-10 | O worker deve entregar notificações HTTP assinadas para os endpoints cadastrados. |
| PRD-FR-11 | O sistema deve registrar histórico das últimas entregas de um webhook, incluindo sucesso/falha, payload, response e tempo de resposta. |
| PRD-FR-12 | O sistema deve mover eventos esgotados para DLQ e permitir replay manual por endpoint admin. |

## Requisitos Não Funcionais

| ID | Requisito |
| --- | --- |
| PRD-NFR-01 | A notificação deve ser assíncrona; chamadas HTTP externas não podem ocorrer dentro da transação de mudança de status. |
| PRD-NFR-02 | A latência normal deve ficar abaixo de 10 segundos, usando polling de 2 segundos no worker. |
| PRD-NFR-03 | A autenticação da entrega deve usar HMAC-SHA256 sobre o corpo da requisição. |
| PRD-NFR-04 | Cada endpoint deve ter secret única; não deve existir secret global da plataforma. |
| PRD-NFR-05 | URLs `http://` devem ser recusadas; apenas HTTPS é aceito. |
| PRD-NFR-06 | Payloads de evento devem ter limite de 64KB; payload acima disso deve falhar. |
| PRD-NFR-07 | A entrega deve assumir semântica `at-least-once`, com deduplicação pelo cliente via `X-Event-Id`. |
| PRD-NFR-08 | O novo módulo deve reutilizar padrões existentes: Prisma, Zod, `AppError`, Pino, middleware de erro e `requireRole`. |

## Decisões e Trade-offs Principais

- **Outbox em MySQL:** evita infra nova e garante atomicidade com a transação de pedido, ao custo de polling e crescimento de tabela.
- **Worker separado:** desacopla ciclo de vida da API, mas exige processo adicional em produção.
- **Retry finito com DLQ:** cobre indisponibilidade temporária sem manter eventos presos para sempre.
- **HMAC-SHA256 por endpoint:** reduz blast radius de vazamento de secret, com custo de gerenciar rotação e grace period.
- **At-least-once:** simplifica o protocolo e preserva confiabilidade, transferindo deduplicação ao cliente.

## Dependências

- Banco MySQL existente via Prisma.
- Transação atual de pedidos em `src/modules/orders/order.service.ts`.
- Modelo de status em `src/modules/orders/order.status.ts`.
- Autenticação JWT e `requireRole` em `src/middlewares/auth.middleware.ts`.
- Padrão de erros em `src/shared/errors/app-error.ts` e `src/shared/errors/http-errors.ts`.
- Logger Pino em `src/shared/logger/index.ts`.
- Revisão de segurança por Sofia antes do deploy.

## Riscos e Mitigação

| Risco | Probabilidade | Impacto | Mitigação |
| --- | --- | --- | --- |
| Cliente indisponível por horas e eventos atrasarem. | Média | Alto | Retry com backoff em 5 tentativas e DLQ com replay manual. |
| Cliente processar evento duplicado. | Média | Médio | Documentar `at-least-once` e enviar `X-Event-Id` estável para deduplicação. |
| Secret vazar em logs do cliente. | Baixa/Média | Alto | Secret única por endpoint e rotação com grace period de 24h. |
| Tabela outbox crescer e degradar polling. | Média | Médio | Índices por status/created_at e arquivamento futuro de entregues. |
| HTTP call lento bloquear processamento do worker. | Média | Médio | Timeout de 10 segundos e marcação para retry. |

## Critérios de Aceitação

- Cliente consegue cadastrar, listar, editar e remover webhook via API autenticada.
- Cadastro rejeita URL sem HTTPS.
- Secret é gerada na criação e pode ser rotacionada com grace period de 24 horas.
- Mudança de status de pedido cria evento na outbox na mesma transação.
- Worker processa eventos pendentes por polling a cada 2 segundos.
- Entregas enviam `Content-Type`, `X-Event-Id`, `X-Webhook-Id`, `X-Signature` e `X-Timestamp`.
- Falhas temporárias seguem backoff definido e, após esgotamento, vão para DLQ.
- Endpoint de replay de DLQ exige role `ADMIN` e registra auditoria de quem executou.
- Histórico de entregas exibe últimas entregas com status, payload, resposta e duração.

## Estratégia de Testes e Validação

- Testes unitários para validação de URL HTTPS, filtro por status, geração/rotação de secret e assinatura HMAC.
- Testes de service para garantir inserção de outbox dentro da transação de `changeStatus`.
- Testes de integração para CRUD de webhook e autorização do replay admin.
- Testes do worker com sucesso, timeout, erro 5xx, retry, backoff e DLQ.
- Teste de contrato do payload e headers enviados ao cliente.
- Teste de regressão para confirmar que transições inválidas e estoque continuam seguindo as regras atuais do módulo de pedidos.
