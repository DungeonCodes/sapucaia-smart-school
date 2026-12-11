# SPEC-001 — Auditoria da BOM das centrais inteligentes

**Status** — `DRAFT`. Primeira versão em 11/12/2026 para orientar o GATE-002.

## Contexto, problema e objetivo

A BOM V4 foi aprovada para planejamento. Modelos comerciais, níveis elétricos, montagem e quantidades de alguns subconjuntos ainda exigem evidência técnica. O objetivo é recuperar a referência, auditar seus itens e preparar uma BOM V5 rastreável para aprovação documental.

## Escopo, dependências e restrições

Inclui o hardware comum, perfis P01 a P05, montagem, proteção e materiais auxiliares. Inclui requisitos de software apenas na medida em que sejam necessários à análise de interfaces, armazenamento, uso e segurança. A arquitetura de referência está no [contexto](../docs/master_context.md) e nos [requisitos recuperados](../docs/requirements/README.md). Dependências principais são a fonte V4 preservada, suas divergências, fichas técnicas de variantes verificáveis e critérios de aprovação do responsável.

Ficam fora da especificação o desenvolvimento de firmware e aplicativo, a atribuição de GPIOs, a montagem, compras e homologação física. Testes de bancada ou físicos exigem autorização e plano próprios. Os subgates são independentes quanto à autorização.

## Requisitos funcionais e não funcionais da auditoria

- **RF-01.** Identificar cada linha original e preservar os dados da V4 e seu escopo.
- **RF-02.** Auditar por item e perfil compatibilidade, alimentação, níveis lógicos, interfaces, proteções, riscos e lacunas de hardware.
- **RF-03.** Relacionar interfaces e limitações do firmware/app aos requisitos recuperados e distinguir requisitos de propostas.
- **RF-04.** Produzir V5 candidata com itens mantidos, alterados, adicionados ou removidos vinculados à V4, com justificativas e escopos de custo.
- **RNF-01.** Toda evidência deve ter fonte, variante, data e alcance verificáveis.
- **RNF-02.** Contabilizar blocos compartilhados uma vez, identificar ausência de preço e preservar quantidades históricas.
- **RNF-03.** Seguir limites de segurança e privacidade do [AGENTS.md](../AGENTS.md). Priorizar extrabaixa tensão e registrar qualquer condicionante de laboratório ou campo.

## Plano, entregáveis e critérios de aceite

| Etapa | Pré-requisitos | Entregáveis | Critérios de aceite |
| --- | --- | --- | --- |
| GATE-002A — Recuperação | GATE-000 e GATE-001 concluídos, origem legível e autorização do gestor. | Cópia integral, proveniência, CSV e Markdown, requisitos da central e P01–P05, relatório e SPEC-001 DRAFT. | Hash da cópia coincide com a fonte, registros e preços conferem, divergências rastreáveis, Q-001 encerrada com evidência e estado da origem preservado. |
| GATE-002B — Auditoria técnica | Evidências de 002A e autorização específica. | Matriz de auditoria de componentes, fichas e riscos por perfil, orçamento preliminar documentado e evidências de compatibilidade. | SKU/revisão ou lacuna por item, alimentação, correntes, níveis, interfaces, tolerâncias, conectores, proteções e limitações documentados, riscos sem comprovação permanecem pendentes. |
| GATE-002C — Revisão e BOM V5 candidata | Resultados de 002B, restrições de orçamento e autorização específica. | Alternativas justificadas, BOM V5 candidata, matrizes de rastreabilidade e custos por piloto, individual, lote, periféricos, compartilhados e reserva. | Equivalência e impactos avaliados, quantidades e subtotais reproduzíveis, mudanças vinculadas aos IDs originais e divergências explícitas. |
| GATE-002D — Padronização conceitual | V5 candidata, evidências e autorização específica. | ADRs, BOM REV1, cotações, cenários, arquitetura, análise de passagem e vedação e lista de ressalvas. | Escopo conceitual verificável e quantidades rastreáveis. A seleção final de componentes, engenharia e ensaios seguem condicionais. |

## Riscos, questões e validação

Tratar o microfone histórico em conflito com ADR-005, a corrente de A19 atribuída na V4, o leitor SD integrado, o consumo e fontes por perfil, o orçamento de GPIOs e cabeamento de P03, o T1592 e a segurança do RTC/bateria. Acompanhar [questões](../docs/open_questions.md) e [divergências](../outputs/GATE-002A/RELATORIO_RECUPERACAO.md#divergências).

O plano de testes de A é documental e confere hashes, IDs, relações entre JSON/Markdown e valores históricos. Para B, planejar verificações estáticas com fichas oficiais da variante e identificar evidências de bancada necessárias. Para C, verificar rastreabilidade, compatibilidade documental e aritmética da candidata. Em D, verificar o registro de aceite e as ressalvas. A aprovação documental tem alcance próprio e não substitui testes de bancada nem homologação física.

## Evidências e histórico

- 11/12/2026 — DRAFT inicial no GATE-002A. Evidências e resultado no [histórico de execuções](../docs/run_log.md#run-003--gate-002a) e no [relatório de recuperação](../outputs/GATE-002A/RELATORIO_RECUPERACAO.md).
- 11/12/2026 — GATE-002B `PASS` documental. A [matriz](../hardware/bom/BOM_V4_AUDITORIA.md) classifica os 73 registros e referencia pendências de SKU e bancada. O [relatório](../outputs/GATE-002B/RELATORIO_AUDITORIA_TECNICA.md) registra riscos, orçamentos, arquiteturas e evidências. A arquitetura híbrida segue `PROPOSED`.
- 11/12/2026 — GATE-002C `PASS` documental. A [BOM V5 candidata](../hardware/bom/BOM_V5_CANDIDATA.md) inclui custos parciais para quatro cenários, alternativas e linhas condicionais e bloqueadas. O [relatório 002C](../outputs/GATE-002C/RELATORIO_BOM_V5_CANDIDATA.md) documenta o aceite desta etapa.
- 11/12/2026 — GATE-002D `PASS` documental. Diretrizes aprovadas em conceito, [BOM REV1 candidata](../hardware/bom/BOM_V5_REV1.md) e [relatório](../outputs/GATE-002D/RELATORIO_PADRONIZACAO_V5.md). O GATE-003 requer autorização própria. A BOM executiva do piloto está prevista para GATE-004A.
