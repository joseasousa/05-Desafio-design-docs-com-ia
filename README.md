# Da Reunião ao Documento: Design Docs Gerados por IA

## Sobre o Desafio

Este repositório documenta a proposta de uma feature de webhooks outbound para um Order Management System (OMS). A tarefa foi transformar a transcrição de uma reunião técnica em um pacote completo de documentos acionáveis para engenharia: PRD, RFC, FDD, ADRs e tracker de rastreabilidade.

O ponto central do trabalho foi separar o que era decisão fechada, requisito funcional, restrição técnica, item fora de escopo e pergunta em aberto. Toda afirmação relevante nos documentos foi vinculada a uma fonte: a transcrição da reunião ou arquivos reais do código existente.

## Ferramentas de IA Utilizadas

- **Claude Code (Claude Sonnet 4.6):** ferramenta principal. Leitura e análise do repositório, exploração dos padrões de código existentes, análise da transcrição, geração e revisão iterativa dos documentos.
- **Busca local com `grep`/shell:** mapeamento de arquivos reais, padrões de módulo, transação de pedidos, auth, erros, logger e rotas — para garantir que os documentos referenciem caminhos que existem no código.
- **Prompts dirigidos:** extração de decisões, separação entre PRD/RFC/FDD/ADR e montagem do tracker de rastreabilidade.

## Workflow Adotado

1. Li o enunciado do desafio e confirmei que a entrega deveria ser exclusivamente documental.
2. Analisei `TRANSCRICAO.md` para extrair requisitos, decisões, alternativas descartadas, itens adiados e timestamps.
3. Inspecionei o código existente para mapear pontos de integração reais, especialmente `OrderService.changeStatus`, Prisma, middleware de auth, erros e logger.
4. Revisei os ADRs existentes e usei as seis decisões principais como espinha dorsal da solução.
5. Produzi PRD, RFC e FDD em alturas diferentes: produto, arquitetura e implementação.
6. Criei o tracker por último, garantindo que os itens documentados tivessem fonte em transcrição ou código.
7. Revisei a entrega contra os critérios de aceite do enunciado.

## Prompts Customizados

```text
Leia a transcrição da reunião e separe apenas itens com fonte explícita em:
1. requisitos funcionais,
2. requisitos não funcionais,
3. decisões arquiteturais,
4. alternativas descartadas,
5. pontos fora de escopo,
6. questões em aberto.
Para cada item, mantenha timestamp e nome do falante. Não transforme sugestões
rejeitadas em requisito.
```

```text
Analise o código do OMS e liste os pontos reais de integração para uma feature
de webhooks. Priorize arquivos que demonstrem padrões existentes: transação de
pedidos, máquina de status, Prisma schema, auth/roles, erros, middleware central,
logger e registro de rotas. Não proponha alteração de código; apenas descreva como
a documentação deve referenciar esses pontos.
```

```text
Reescreva o RFC de forma concisa, em nível de arquitetura, sem duplicar detalhes
do FDD. Inclua proposta, trade-offs, alternativas descartadas e questões em aberto.
Cada decisão precisa apontar para um ADR correspondente.
```

## Iterações e Ajustes

- **Iteração 1:** a primeira leitura tendia a misturar detalhes de implementação no RFC. Ajustei a divisão: RFC ficou com proposta e trade-offs; FDD ficou com contratos, fluxos, erros e integração com código.
- **Iteração 2:** alguns itens pareciam requisitos, mas eram explicitamente adiados, como email de alerta, dashboard visual e rate limiting. Eles foram movidos para fora de escopo ou questões em aberto.
- **Iteração 3:** a política de retry precisava refletir exatamente a reunião: 5 tentativas com backoff `1m/5m/30m/2h/12h` e DLQ depois. Revisei PRD, RFC, FDD e ADR-003 para manter consistência.
- **Iteração 4:** os documentos precisavam citar arquivos reais. Validei os caminhos em `src/` e `prisma/` antes de usá-los no FDD e no tracker.

## Como Navegar a Entrega

1. [`docs/PRD.md`](docs/PRD.md): comece aqui para entender problema, objetivos, escopo e requisitos.
2. [`docs/RFC.md`](docs/RFC.md): leia a proposta técnica em nível arquitetural.
3. [`docs/adrs/`](docs/adrs/): consulte as decisões arquiteturais isoladas e seus trade-offs.
4. [`docs/FDD.md`](docs/FDD.md): use como guia de implementação.
5. [`docs/TRACKER.md`](docs/TRACKER.md): confira a rastreabilidade de cada item até a transcrição ou código.

## Entregáveis

- `docs/PRD.md`
- `docs/RFC.md`
- `docs/FDD.md`
- `docs/TRACKER.md`
- `docs/adrs/ADR-001-outbox-no-mysql.md`
- `docs/adrs/ADR-002-worker-polling-processo-separado.md`
- `docs/adrs/ADR-003-retry-backoff-dlq.md`
- `docs/adrs/ADR-004-hmac-sha256-secret-por-endpoint.md`
- `docs/adrs/ADR-005-at-least-once-x-event-id.md`
- `docs/adrs/ADR-006-reuso-padroes-projeto.md`
