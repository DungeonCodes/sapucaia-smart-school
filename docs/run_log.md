# Histórico de execuções

Os horários usam o fuso America/Sao_Paulo (UTC−03:00). Os resultados dos GATES abaixo têm alcance documental.

## RUN-001 — GATE-000

- **Data e horário** — 2026-12-11, precheck às 13:45:27 e inventário da estrutura às 13:46:53.
- **Agente** — Codex, execução individual.
- **Modelo** — MODELO NÃO VERIFICADO.
- **Objetivo** — Criar a estrutura fundamental e estabelecer a governança do repositório.
- **Pré-requisitos** — Autorização do gestor e identificação inequívoca da raiz por meio do precheck.
- **Escopo autorizado** — Estrutura básica, documentação permanente, regras de exclusão e verificação Git somente de leitura.
- **Entregáveis** — Treze arquivos da estrutura inicial em seis diretórios de trabalho e na raiz, com regras, guias e registros documentais.
- **Arquivos consultados** — Instrução do gestor no Scaffolding Universal V3, versão 1.0, especialmente escopo, regras permanentes e aceite. O precheck consultou o diretório atual, o Git e a existência dos caminhos previstos. A verificação reabriu os treze arquivos listados abaixo.
- **Arquivos criados** — `.gitignore`, `AGENTS.md`, `README.md`, `docs/README.md`, `docs/master_context.md`, `docs/open_questions.md`, `docs/decisions.md`, `docs/run_log.md`, `specs/README.md`, `src/.gitkeep`, `data/README.md`, `outputs/README.md` e `scripts/.gitkeep`. Os documentos de contexto, questões e decisões foram preenchidos no GATE-001.
- **Arquivos modificados** — O `docs/run_log.md` criado nesta execução recebeu este registro. O precheck encontrou somente `.git/` na raiz.
- **Evidências e resultados** — A raiz Git coincidiu com o diretório de trabalho `sapucaia-smart-school`, confirmado pelo caminho fornecido pelo gestor. O nome lógico do projeto é `sapucaia-smart-school-2027`. A branch era `main`, ainda sem commits e com working tree inicialmente vazia. O inventário final confirmou os caminhos previstos e os dois `.gitkeep` vazios. Foram validados links internos, estrutura do AGENTS.md, ausência de valores de credenciais na revisão e na busca por padrões, e regras do `.gitignore` em 19 exemplos de exclusão e 10 de preservação. O `git status --short` mostrou apenas itens novos. `git diff --stat` não produziu saída e `git diff --check` terminou com código 0. A checagem direta dos arquivos não rastreados cobriu leitura UTF-8, links, marcadores de conflito, espaços finais e terminadores de linha.
- **Limitações** — O diff comum não inclui arquivos não rastreados. A verificação é documental e de inventário.
- **Status** — `PASS`.
- **Pendências** — Nenhuma para o aceite do GATE-000.
- **Próxima ação recomendada** — Preencher o contexto inicial no GATE-001, etapa também autorizada pelo gestor para esta execução.

### Critérios de aceite

- [x] Precheck executado e diretório correto identificado.
- [x] Estrutura e diretórios fundamentais criados.
- [x] AGENTS.md criado com metodologias, guardrails de segurança e política Git.
- [x] Documentação de contexto disponível.
- [x] `.gitignore` criado e revisado.
- [x] Conteúdo preexistente preservado.
- [x] Execução sem instalação de dependências, inicialização de frameworks, código-fonte, atividades físicas, commits ou push.
- [x] Evidências registradas neste histórico.

## RUN-002 — GATE-001

- **Data e horário** — 2026-12-11, após o inventário das 13:46:53, com conferência documental às 13:49:59.
- **Agente** — Codex, execução individual.
- **Modelo** — MODELO NÃO VERIFICADO.
- **Objetivo** — Registrar o contexto técnico inicial do Smart School 2027.
- **Pré-requisitos** — Estrutura fundamental disponível e instrução do gestor com o handoff técnico.
- **Escopo autorizado** — Contextualização documental, decisões, propostas, pendências, roadmap e orientação futura para a BOM V5.
- **Entregáveis** — [Contexto mestre](master_context.md), [registro de decisões](decisions.md), [questões em aberto](open_questions.md) e este registro.
- **Arquivos consultados** — `AGENTS.md`, `README.md`, `docs/README.md`, `docs/master_context.md`, `docs/decisions.md`, `docs/open_questions.md`, `docs/run_log.md` e as seções pertinentes do Scaffolding Universal V3, versão 1.0. Nenhuma especificação de implementação integra esta etapa.
- **Arquivos criados** — Nenhum adicional. Os caminhos foram criados no GATE-000.
- **Arquivos modificados** — `docs/master_context.md`, `docs/open_questions.md`, `docs/decisions.md` e `docs/run_log.md`.
- **Evidências e resultados** — Revisão cruzada confirmou escopo técnico, relação pedagógica, cinco projetos, dez centrais, onze referências conhecidas da BOM V4 e a menção separada à placa de fenolite. Foram conferidos IDs sequenciais sem duplicação nos registros de questões, ADRs, execuções e roadmap. O registro contém 30 questões `OPEN`, 11 ADRs `ACCEPTED` por instrução do gestor e 5 ADRs `PROPOSED`. As tecnologias candidatas e lacunas da stack permaneceram em avaliação. As verificações Git e a conferência direta dos arquivos não rastreados estão descritas no registro anterior.
- **Limitações** — O handoff contém uma relação parcial da BOM V4. A fonte original não foi consultada. A avaliação deste GATE é documental e não abrange simulação, bancada, teste físico ou homologação de componentes.
- **Status** — `PASS`.
- **Pendências** — As 30 questões de projeto permanecem abertas. A recuperação da BOM V4 integral é a primeira delas. As prioridades iniciais das questões são sugestões de triagem com base no impacto técnico.
- **Próxima ação recomendada** — GATE-002, recuperação e auditoria da BOM V4 para elaborar a BOM V5, após autorização específica.

### Critérios de aceite

- [x] Objetivo, escopo técnico e relação com o projeto pedagógico registrados.
- [x] Cinco projetos e dimensionamento inicial de dez centrais documentados.
- [x] Componentes conhecidos da BOM V4 e limitações do handoff registrados.
- [x] Decisões aprovadas e propostas identificadas.
- [x] Questões pendentes documentadas.
- [x] Roadmap preliminar e próxima atividade técnica registrados.
- [x] Contexto registrado sem criar especificações de hardware nem aprovar decisões tecnológicas fora do escopo.
- [x] Evidências registradas neste histórico.

## RUN-003 — GATE-002A

- **Data e horário** — 11/12/2026, precheck às 14:09:24, America/Sao_Paulo (UTC−03:00). Verificação final na mesma execução.
- **Agente** — Codex, execução individual.
- **Modelo** — MODELO NÃO VERIFICADO.
- **Objetivo** — Recuperar a BOM V4 integral da CENTRAL e os requisitos técnicos da central comum e dos perfis P01 a P05.
- **Pré-requisitos** — GATE-000 e GATE-001 em PASS, autorização explícita para 002A, raízes dos dois repositórios identificadas.
- **Escopo autorizado** — Leitura da origem, recuperação e consolidação documental no destino. Auditoria técnica 002B, BOM V5 e aprovação 002D permanecem fora do escopo.
- **Arquivos consultados** — `AGENTS.md`, `docs/master_context.md`, `docs/decisions.md`, `docs/open_questions.md`, `docs/run_log.md` e as fontes da CENTRAL na [proveniência](../hardware/bom/references/BOM_V4_PROVENANCE.md), incluindo a V4 Markdown e JSON, as fichas por perfil, o registro docente, o gerador de quantidades em leitura e a revisão comercial REV2.
- **Arquivos criados** — `hardware/README.md`, `hardware/bom/README.md`, `hardware/bom/references/BOM_V4_ORIGINAL.md`, `hardware/bom/references/BOM_V4_PROVENANCE.md`, `hardware/bom/BOM_V4_CONSOLIDADA.csv`, `hardware/bom/BOM_V4_CONSOLIDADA.md`, `docs/requirements/README.md`, `docs/requirements/REQ_CENTRAL_COMUM.md`, `docs/requirements/REQ_P01_IRRIGACAO.md`, `docs/requirements/REQ_P02_CONFORTO_AMBIENTAL.md`, `docs/requirements/REQ_P03_RESIDUOS.md`, `docs/requirements/REQ_P04_ESTACAO_METEOROLOGICA.md`, `docs/requirements/REQ_P05_COMPOSTAGEM.md`, `specs/SPEC-001-auditoria-bom.md` e `outputs/GATE-002A/RELATORIO_RECUPERACAO.md`.
- **Arquivos modificados** — `docs/master_context.md`, `docs/decisions.md`, `docs/open_questions.md` e `docs/run_log.md`.
- **Entregáveis e resultados** — Cópia integral, 29 hashes e commits de fontes, 73 registros no CSV e no Markdown, 32 requisitos, Q-001 encerrada e divergências documentadas. A SPEC-001 permanece DRAFT. O cenário B da referência histórica soma R$ 5.348,22 sem frete, com quatro linhas a cotar.
- **Verificações e evidências** — Comparação de bytes e SHA-256 da cópia Markdown. Conferência por ID, quantidade, metadados, preços e referências entre JSON, Markdown original, CSV e representação. Subtotais recalculados. Conferidos IDs, status, referências no histórico Git, links locais e indícios de credenciais. Os links relativos do fac-símile foram verificados com a pasta CENTRAL como base. No Git, foi usada leitura de status, HEAD, `diff --stat` e `diff --check` nos dois repositórios. Arquivos não rastreados do destino foram conferidos diretamente. Os dois estados iniciais estavam limpos. O HEAD da origem permaneceu em `a9016f62af6b2d70dcfb32bd291d30b1ce852af8` na `main`, com estado Git limpo. O destino permaneceu na `main`, HEAD `7ac16ad86de7a9ec64427fb6ed2a0cacb94d3f89`, com os arquivos desta entrega como alterações locais. Não houve operação de escrita Git.
- **Limitações** — Recuperação documental de fontes históricas. Quantidades misturam unidades de fornecimento, conjuntos e função integrada. Quatro linhas não têm preço. Links comerciais foram preservados como registros históricos, sem consulta externa. Não houve validação elétrica, de bancada ou física.
- **Status** — `PASS`.
- **Pendências** — 32 questões permanecem abertas, incluindo as divergências de captação do P02, proteção A19 e identificação. As definições recuperadas de planejamento não substituem a seleção comercial, ensaios e homologação.
- **Próxima ação recomendada** — GATE-002B, auditoria técnica dos componentes, mediante autorização.

### Critérios de aceite

- [x] Origem, pasta CENTRAL e V4 integral localizadas.
- [x] Fonte original preservada e proveniência com hashes registrada.
- [x] CSV e Markdown consistentes, com granularidade, preços históricos e quantidades preservados.
- [x] Requisitos da central e P01 a P05, divergências, questões e SPEC-001 DRAFT documentados.
- [x] Origem preservada, sem dados técnicos presumidos, troca de componentes, novos preços, implementações, compras, commit ou push.
- [x] Evidências e limitações registradas neste histórico.

## RUN-004 — GATE-002B

- **Data e horário** — 11/12/2026, precheck às 14:41:52 e conclusão documental na mesma execução, America/Sao_Paulo (UTC−03:00).
- **Agente** — Codex, execução individual.
- **Modelo** — MODELO NÃO VERIFICADO.
- **Objetivo e pré-requisitos** — Auditar 73 registros, após GATE-002A PASS e autorização explícita para 002B.
- **Escopo autorizado** — Auditoria documental de engenharia, orçamentos preliminares, candidatos, análise histórica de custos e pendências de bancada. Origem somente leitura.
- **Arquivos consultados** — AGENTS.md, contexto, ADRs, questões, histórico, SPEC-001, Markdown original e consolidado, CSV V4, proveniência, requisitos e relatório GATE-002A. Da CENTRAL, arquitetura técnica, compatibilidade elétrica e comparativo REV2. Referências externas na [lista técnica](../docs/references/FONTES_TECNICAS_HARDWARE.md).
- **Arquivos criados** — `hardware/bom/BOM_V4_AUDITORIA.csv`, `hardware/bom/BOM_V4_AUDITORIA.md`, `hardware/bom/COMPONENTES_AUSENTES_CANDIDATOS.md`, `hardware/bom/ANALISE_ECONOMICA_PRELIMINAR.md`, `hardware/analysis/README.md`, `hardware/analysis/ANALISE_CENTRAL_COMUM.md`, `hardware/analysis/ORCAMENTO_PRELIMINAR_GPIO.md`, `hardware/analysis/ORCAMENTO_PRELIMINAR_CORRENTE.md`, `hardware/analysis/ANALISE_ALIMENTACAO_PROTECAO.md`, `hardware/analysis/ANALISE_MONTAGEM_MECANICA.md`, `hardware/analysis/ANALISE_P01.md`, `hardware/analysis/ANALISE_P02.md`, `hardware/analysis/ANALISE_P03.md`, `hardware/analysis/ANALISE_P04.md`, `hardware/analysis/ANALISE_P05.md`, `docs/references/FONTES_TECNICAS_HARDWARE.md` e `outputs/GATE-002B/RELATORIO_AUDITORIA_TECNICA.md`.
- **Arquivos modificados** — `docs/master_context.md`, `docs/open_questions.md`, `docs/run_log.md` e `specs/SPEC-001-auditoria-bom.md`. A especificação permanece em DRAFT.
- **Evidências e resultados** — 73 IDs únicos alinhados à V4, quantidades preservadas e matriz CSV/Markdown consistente. 27 KEEP, 3 REPLACE, 1 REMOVE, 12 OPTIONAL, 6 RELOCATE e 24 REVIEW. Orçamentos de GPIO e corrente e cálculos históricos conferidos. Links locais, IDs de fonte, estados das questões e integridade dos arquivos verificados, incluindo arquivos não rastreados. Hashes SHA-256 da V4 original e consolidada iguais aos do precheck.
- **Git** — Raízes verificadas e working trees inicialmente limpas. Em `main`, o destino manteve HEAD `3bbb9b14983d6360512d3f2e03928fdbf525d5cf` e recebeu apenas os arquivos documentais deste GATE. A origem manteve HEAD `a9016f62af6b2d70dcfb32bd291d30b1ce852af8` e working tree limpa. Status, diff stat e diff check executados nos dois repositórios, sem escrita Git.
- **Limitações** — Parte dos módulos comerciais tem fabricante/revisão desconhecidos. Características de CI e de placa de referência têm escopos limitados. Correntes de sistema, compatibilidade física e de interfaces, proteção, campo e térmica aguardam ensaio. Nenhum equipamento foi alterado ou homologado. A análise econômica é histórica e condicional.
- **Status** — `PASS` documental. [Relatório da auditoria](../outputs/GATE-002B/RELATORIO_AUDITORIA_TECNICA.md)
- **Pendências** — Q-034 a Q-040 abertas. As questões anteriores permanecem com seus estados. Arquitetura híbrida C segue PROPOSED. Pressupostos de perfil e SKU, estoque, Q-032 e ensaios permanecem pendentes.
- **Próxima ação recomendada** — GATE-002C, revisão e elaboração da BOM V5 candidata, mediante autorização específica.

## RUN-005 — GATE-002C

- **Data e horário** — 11/12/2026, precheck às 15:09:10, America/Sao_Paulo (UTC−03:00).
- **Agente** — Codex, execução individual.
- **Modelo** — MODELO NÃO VERIFICADO.
- **Objetivo e pré-requisitos** — Elaborar e comparar a BOM V5 candidata após GATE-002B PASS documental e autorização específica.
- **Escopo autorizado** — Seleção documental, pesquisa comercial brasileira, rastreabilidade e orçamento parcial dos quatro cenários. A etapa excluiu compra, testes físicos, produção e aprovação de ADRs.
- **Arquivos consultados** — AGENTS.md, contexto, decisões, questões, histórico, SPEC-001, V4 consolidada, matriz 002B CSV e Markdown, componentes ausentes, análise econômica, análises de central, GPIO, corrente, proteção, montagem e P01–P05, fontes técnicas, requisitos recuperados e relatório 002B. As consultas comerciais estão no CSV próprio, datadas de 11/12/2026.
- **Arquivos criados** — `hardware/bom/BOM_V5_CANDIDATA.csv`, `hardware/bom/BOM_V5_CANDIDATA.md`, `hardware/bom/COMPARATIVO_BOM_V4_V5.md`, `hardware/bom/COTACOES_V5.csv`, `hardware/bom/ALTERNATIVAS_COMPONENTES_V5.md`, `hardware/bom/CENARIOS_AQUISICAO_V5.md`, `hardware/bom/PENDENCIAS_SELECAO_V5.md` e `outputs/GATE-002C/RELATORIO_BOM_V5_CANDIDATA.md`.
- **Arquivos modificados** — `docs/master_context.md`, `docs/open_questions.md`, `docs/run_log.md` e `specs/SPEC-001-auditoria-bom.md`. Essas quatro trilhas já continham as alterações do GATE-002B no precheck, preservadas com adições pontuais.
- **Resultados** — 72 linhas V5, quatro alternativas fora dos cenários, 73 IDs V4 rastreados e 72 registros comerciais incluindo fontes sem preço ou estoque confirmado. Subtotais conhecidos A R$ 419,86, B R$ 1.147,29, C R$ 5.563,06 e D R$ 6.976,16 com ferramentas. D sem ferramentas R$ 5.847,94. Todos excluem frete e linhas sem preço.
- **Verificações** — Reabertura das entregas, equivalência de linha CSV/Markdown, referências comerciais e locais, cobertura e unicidade de IDs, estados de seleção, totalizações e quantidades dos cenários. Conferidos hashes SHA-256 da V4 original, consolidada e matriz de auditoria antes e depois. Conferidos `git status --short`, `git diff --stat` e `git diff --check`, incluindo inventário dos não rastreados. Origem em `main`, HEAD `a9016f62af6b2d70dcfb32bd291d30b1ce852af8`, limpa no início e no fim. Destino em `main`, HEAD `3bbb9b14983d6360512d3f2e03928fdbf525d5cf`, com 17 arquivos não rastreados preexistentes do 002B e oito novos de 002C.
- **Limitações** — CEP e condições comerciais não garantidos, inventário escolar desconhecido, variantes e geometrias a confirmar. Frete, pacote efetivo, estoque por lote e preços das linhas abertas precisam de confirmação. O aceite não é de compra ou homologação física.
- **Status** — `PASS` documental. [Relatório da BOM candidata](../outputs/GATE-002C/RELATORIO_BOM_V5_CANDIDATA.md)
- **Pendências** — Q-041 e Q-042 abertas. Proteção de entrada, drive de P01, P03 e condições físicas do piloto permanecem pendentes. Nenhuma questão anterior encerrada.
- **Próxima ação recomendada** — GATE-002D, revisão e aprovação documental pelo responsável, mediante autorização.

## RUN-006 — GATE-002D

- **Data e horário** — 11/12/2026, precheck às 15:50:26, America/Sao_Paulo (UTC−03:00). Revisão e validações documentais na mesma sessão.
- **Agente** — Codex, execução individual.
- **Modelo** — MODELO NÃO VERIFICADO.
- **Pré-requisitos e objetivo** — GATE-002C PASS documental, autorização do gestor e 12 diretrizes conceituais. Padronizar dez centrais, interfaces, energia, montagem e vedação mecânica e preparar a BOM candidata REV1.
- **Arquivos consultados** — AGENTS.md, contexto, ADRs, questões, histórico, SPEC-001, requisitos central e P01–P05, BOM V5 candidata CSV e Markdown, cotações anteriores, cenários e pendências, componentes ausentes, análises de central, alimentação, montagem, GPIO, corrente e relatório 002C. Consultas comerciais e técnicas de 11/12/2026 registradas no CSV de cotações e análises.
- **Arquivos criados** — 21 arquivos identificados no [índice de hardware](../hardware/README.md) e no [relatório](../outputs/GATE-002D/RELATORIO_PADRONIZACAO_V5.md): cinco de BOM, nove de análise, seis de arquitetura e um de evidência.
- **Arquivos modificados** — README.md, docs/README.md, docs/master_context.md, docs/decisions.md, docs/open_questions.md, docs/run_log.md, specs/SPEC-001-auditoria-bom.md, hardware/README.md, hardware/bom/README.md e hardware/analysis/README.md.
- **Verificações** — Reabertura de arquivos rastreados e não rastreados. 80 IDs da REV1, 72 IDs anteriores preservados, 99 registros de cotação (72 da base e 27 reconsultas ou referências), 16 linhas da matriz, 32 ADRs e 49 questões sem duplicidade. Confrontados quantitativos, custos em centavos, CSV e Markdown, links locais, renderização estrutural dos três SVG como XML e padrões de credenciais. Nove SHA-256 de versões anteriores conferidos. Git de leitura em ambos os repositórios, incluindo `status --short`, `diff --stat` e `diff --check`.
- **Resultado** — ADR-016 atualizado, ADR-022 a ADR-032 incluídos e Q-043 a Q-049 abertas. Subtotais A R$ 378,37, B R$ 1.080,77, C R$ 5.150,10 e D R$ 6.498,81 conhecidos. D sem ferramentas R$ 5.370,59. A hipótese contábil usa 30 passagens nas centrais e três reservas. O P03 preserva as entradas dos abrigos separadas da central.
- **Estado Git** — Destino em main, HEAD `d71d5b7c4be59d53cd58a0cb8044624c044f8936`, inicialmente limpo e ao fim com as 31 alterações documentais da execução. Origem em main, HEAD `a9016f62af6b2d70dcfb32bd291d30b1ce852af8`, limpa no precheck e na verificação final. Nenhum commit ou push executado.
- **Limitações** — Preços sem frete, quantidades de estoque não asseguradas, ausência de BRL em ofertas críticas, faixa de aperto divergente entre fontes e montagem sem medidas físicas. Sem ensaios de carga, encaixe, tração ou vedação. Grau do conjunto em aberto. Compra, obra física, implementação e homologação ficaram fora do escopo.
- **Status** — `PASS` documental. REV1 candidata, aprovada em conceito e pendente de engenharia elétrica.
- **Próxima ação recomendada** — GATE-003, arquitetura elétrica e dimensionamento, mediante autorização. Prever BOM executiva do piloto no GATE-004A e compra do lote após homologação do piloto.

## RUN-007 — GATE-003

- **Data e hora** — 11/12/2026, precheck às 16:26:35, America/Sao_Paulo (UTC−03:00).
- **Agente** — Codex, execução individual.
- **Modelo** — MODELO NÃO VERIFICADO.
- **Objetivo** — Engenharia elétrica e mecânica documental da central comum e cinco perfis após aceite 002D.
- **Arquivos consultados** — AGENTS, contexto, ADRs, questões, histórico, SPEC-001, REV1, cotações, cenários, requisitos, análises de expansão, fonte, P4, chave, vedação, GPIO/corrente, arquitetura/P03 conceituais, gabarito e relatório 002D. Consultas externas datadas no registro de fontes.
- **Arquivos criados** — 90 arquivos, incluindo SPEC-002/003, arquitetura elétrica, engenharia mecânica, matrizes, orçamento, FMEA, ensaios, BOM mecânica, 24 Mermaid e 24 SVG com dois índices, fontes e relatório.
- **Arquivos modificados** — README.md, docs/README.md, docs/master_context.md, docs/decisions.md, docs/open_questions.md, docs/run_log.md, specs/README.md, hardware/README.md, hardware/architecture/README.md, hardware/analysis/README.md e hardware/bom/README.md.
- **Resultados** — P03 1,290 A nominal, 1,323 A no estresse e 22 de 24 GPIO candidatos. BOM mecânica com 20 linhas, R$ 82,64 por central e R$ 826,40 em dez, rateados e parciais. Matriz mecânica com 21, cabos V2 com 17 e FMEA com 24 registros. ADR-033 a ADR-036 são `PROPOSED`, Q-050 a Q-054 `OPEN`.
- **Verificações** — Reabertura de arquivos, referências locais, equivalência CSV/Markdown, recálculo elétrico e mecânico, pares Mermaid/SVG e validade XML. Cinco SHA-256 da REV1 preservados. Git de leitura nos dois repositórios e revisão do conjunto não rastreado.
- **Estado Git** — Destino main em `f797b55ad0e159b6ad2d61dbc6d19ef1f80ce690`, inicialmente limpo, com 90 arquivos novos e 11 modificados nesta execução. Origem main em `a9016f62af6b2d70dcfb32bd291d30b1ce852af8`, limpa e hash do arquivo-base conferido. Sem commit ou push.
- **Limitações** — Ensaios físicos pendentes, placa e módulos por lote, parede e furação sem cotas medidas, seletividade e vedação global condicionadas, modelo de fabricação, preço WAGO BRL, estoque e custo final de impressão pendentes. Compra, fabricação e homologação ficaram fora do escopo.
- **Status** — `PASS` documental. [Relatório](../outputs/GATE-003/RELATORIO_ARQUITETURA_ELETROMECANICA.md)
- **Próxima ação** — GATE-004 apenas após autorização, com levantamento dimensional antes do detalhamento de fixadores e suportes. GATE-004A mantém a BOM executiva do piloto.
