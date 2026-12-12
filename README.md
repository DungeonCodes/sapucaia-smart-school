# Sapucaia Smart School 2027

Repositório técnico do Colégio Sapucaia para o Smart School 2027, projeto do 1º ano do Ensino Médio. O planejamento educacional permanece em `plano_ti_pedagogico_2027`. Este repositório reúne engenharia eletrônica, revisão de materiais, sistemas embarcados, firmware, aplicativo, testes, montagem, homologação e manutenção das centrais.

O dimensionamento inicial prevê **dez centrais inteligentes** para cinco projetos.

| ID | Projeto |
| --- | --- |
| P01 | Irrigação inteligente |
| P02 | Conforto ambiental |
| P03 | Gestão inteligente de resíduos |
| P04 | Estação meteorológica |
| P05 | Compostagem inteligente |

## Estado do projeto

O **GATE-003** concluiu a engenharia elétrica e mecânica documental com a [BOM V5 REV1](hardware/bom/BOM_V5_REV1.md) como referência. O próximo passo técnico, mediante autorização, é o **GATE-004**, pinagem, esquemas e detalhamento dos suportes. [Relatório GATE-003](outputs/GATE-003/RELATORIO_ARQUITETURA_ELETROMECANICA.md) · [Histórico](docs/run_log.md)

## Estrutura

| Caminho | Finalidade |
| --- | --- |
| [AGENTS.md](AGENTS.md) | Regras permanentes e fluxo de trabalho. |
| [docs/](docs/) | Contexto, questões, decisões e histórico. |
| [specs/](specs/) | Processo e futuras especificações técnicas. |
| [hardware/](hardware/README.md) | BOM, arquitetura e análises eletrônicas e mecânicas. |
| [src/](src/) | Área reservada para código-fonte aprovado. |
| [data/](data/) | Dados do projeto quando definidos. |
| [outputs/](outputs/) | Artefatos de execução. |
| [scripts/](scripts/) | Área reservada para scripts aprovados. |
| [.gitignore](.gitignore) | Regras iniciais de exclusão do Git. |

## Metodologia e leitura

O projeto adota Scaffolding Universal V3, Spec-Driven Development, Context Engineering, Harness Engineering, Verification-Driven Development, Gate-Driven Development e TDD quando adequado.

1. [Regras permanentes](AGENTS.md).
2. [Contexto mestre](docs/master_context.md).
3. [Decisões](docs/decisions.md).
4. [Questões em aberto](docs/open_questions.md).
5. [Especificação da tarefa](specs/), quando disponível.
