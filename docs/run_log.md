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
