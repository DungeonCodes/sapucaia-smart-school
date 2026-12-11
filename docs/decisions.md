# Registro de decisões

Cada ADR registra a data de lançamento no repositório, a fonte de aprovação quando aplicável e o status `PROPOSED`, `ACCEPTED`, `REJECTED` ou `SUPERSEDED`. Uma proposta requer aprovação explícita para mudar para `ACCEPTED`.

## ADR-001

### Separar o repositório técnico do planejamento pedagógico

- **Data** — 2026-12-11.
- **Contexto** — O Smart School 2027 tem objetivos educacionais e entregas de engenharia.
- **Alternativas consideradas** — Separação em repositório técnico e projeto pedagógico. Outras alternativas não foram registradas pelo gestor.
- **Decisão** — Usar um repositório técnico separado de `plano_ti_pedagogico_2027`.
- **Justificativa** — Preservar a referência pedagógica e delimitar a responsabilidade técnica.
- **Consequências** — O planejamento de origem continua orientando os requisitos educacionais.
- **Status** — `ACCEPTED`.
- **Evidência de aprovação** — Instrução explícita do gestor no Scaffolding Universal V3, versão 1.0, seção 9, para ADR-001.

## ADR-002

### Atribuir ao responsável técnico o desenvolvimento principal

- **Data** — 2026-12-11.
- **Contexto** — As centrais serão preparadas antes da utilização por estudantes.
- **Alternativas consideradas** — Desenvolvimento principal pelo responsável técnico. Outras alternativas não foram registradas pelo gestor.
- **Decisão** — O responsável técnico desenvolverá o firmware principal e o aplicativo.
- **Justificativa** — Entregar centrais desenvolvidas, programadas, montadas e testadas para uso nas atividades.
- **Consequências** — A participação estudantil concentra-se na interação com centrais e parâmetros autorizados.
- **Status** — `ACCEPTED`.
- **Evidência de aprovação** — Instrução explícita do gestor no Scaffolding Universal V3, versão 1.0, seção 9, para ADR-002.

## ADR-003

### Autorizar configuração de parâmetros pelo aplicativo

- **Data** — 2026-12-11.
- **Contexto** — Estudantes interagem com as centrais dentro de limites definidos.
- **Alternativas consideradas** — Configuração de parâmetros autorizados pelo aplicativo. Outras alternativas não foram registradas pelo gestor.
- **Decisão** — Os estudantes utilizarão o aplicativo para configurar apenas os parâmetros autorizados.
- **Justificativa** — Permitir a interação prevista para as atividades dentro dos limites do projeto.
- **Consequências** — Especificações futuras devem tratar de permissões, limites e validação na interface e no firmware.
- **Status** — `ACCEPTED`.
- **Evidência de aprovação** — Instrução explícita do gestor no Scaffolding Universal V3, versão 1.0, seção 9, para ADR-003.

## ADR-004

### Dimensionar inicialmente dez centrais

- **Data** — 2026-12-11.
- **Contexto** — Cinco projetos compartilham o dimensionamento inicial.
- **Alternativas consideradas** — Dez centrais. Outras quantidades não foram registradas pelo gestor.
- **Decisão** — Usar dez centrais inteligentes como dimensionamento inicial.
- **Justificativa** — Orientar a estimativa de materiais e montagem.
- **Consequências** — A distribuição por projeto e equipe permanece em aberto.
- **Status** — `ACCEPTED`.
- **Evidência de aprovação** — Instrução explícita do gestor no Scaffolding Universal V3, versão 1.0, seção 9, para ADR-004.

## ADR-005

### Excluir captação de áudio do P02

- **Data** — 2026-12-11.
- **Contexto** — O P02 monitora condições ambientais das salas.
- **Alternativas consideradas** — Monitoramento sem captação de áudio. Outras alternativas não foram registradas pelo gestor.
- **Decisão** — O P02 não utilizará captação de áudio.
- **Justificativa** — Cumprir a restrição expressa para o monitoramento em sala.
- **Consequências** — A seleção de sensores deve respeitar essa restrição.
- **Status** — `ACCEPTED`.
- **Evidência de aprovação** — Instrução explícita do gestor no Scaffolding Universal V3, versão 1.0, seção 9, para ADR-005.

## ADR-006

### Considerar cinco lixeiras com sensores cabeados no P03

- **Data** — 2026-12-11.
- **Contexto** — O P03 monitora o preenchimento de lixeiras.
- **Alternativas consideradas** — Cinco lixeiras por equipe com sensores cabeados. Outras alternativas não foram registradas pelo gestor.
- **Decisão** — Considerar cinco lixeiras por equipe, com sensores ligados por cabos.
- **Justificativa** — Atender ao requisito de monitoramento definido para cada equipe.
- **Consequências** — É necessário verificar interfaces, cabos, interferência e simultaneidade das medições.
- **Status** — `ACCEPTED`.
- **Evidência de aprovação** — Instrução explícita do gestor no Scaffolding Universal V3, versão 1.0, seção 9, para ADR-006.

## ADR-007

### Apresentar o nível de água de 0 a 100% no P04

- **Data** — 2026-12-11.
- **Contexto** — O P04 monitora condições climáticas e nível de água.
- **Alternativas consideradas** — Apresentação de 0 a 100%. Outras representações não foram registradas pelo gestor.
- **Decisão** — Apresentar o nível de água de 0 a 100%.
- **Justificativa** — Atender à escala de apresentação definida pelo gestor.
- **Consequências** — O método de medição, a calibração e o tratamento de leituras inválidas seguem em aberto.
- **Status** — `ACCEPTED`.
- **Evidência de aprovação** — Instrução explícita do gestor no Scaffolding Universal V3, versão 1.0, seção 9, para ADR-007.

## ADR-008

### Limitar a aquisição do P05 aos eletrônicos

- **Data** — 2026-12-11.
- **Contexto** — A BOM do P05 tem um limite de escopo de aquisição.
- **Alternativas consideradas** — Considerar somente eletrônicos. Outras alternativas não foram registradas pelo gestor.
- **Decisão** — A aquisição de materiais do P05 contemplará apenas os componentes eletrônicos.
- **Justificativa** — Respeitar a delimitação de aquisição do projeto.
- **Consequências** — A revisão da BOM aplica essa restrição aos itens do P05.
- **Status** — `ACCEPTED`.
- **Evidência de aprovação** — Instrução explícita do gestor no Scaffolding Universal V3, versão 1.0, seção 9, para ADR-008.

## ADR-009

### Usar ESP32-S3 N16R8 como referência inicial

- **Data** — 2026-12-11.
- **Contexto** — O ESP32-S3 N16R8 aparece no handoff da BOM V4.
- **Alternativas consideradas** — ESP32-S3 N16R8 como referência inicial. Outras opções não foram registradas pelo gestor.
- **Decisão** — Usar ESP32-S3 N16R8 como referência de trabalho para a revisão do hardware.
- **Justificativa** — Dar continuidade à revisão a partir da referência recebida.
- **Consequências** — Fabricante, modelo e variante da placa permanecem pendentes. A homologação da placa requer evidências próprias.
- **Status** — `ACCEPTED`.
- **Evidência de aprovação** — Instrução explícita do gestor no Scaffolding Universal V3, versão 1.0, seção 9, para ADR-009.

## ADR-010

### Adotar Scaffolding Universal V3, SDD e GATES

- **Data** — 2026-12-11.
- **Contexto** — O repositório precisa de governança e evidências rastreáveis.
- **Alternativas consideradas** — Scaffolding Universal V3 com SDD e GATES. Outras metodologias como alternativa não foram registradas pelo gestor.
- **Decisão** — Adotar Scaffolding Universal V3, SDD e desenvolvimento por GATES, com as demais práticas definidas no AGENTS.md.
- **Justificativa** — Conduzir o trabalho por especificações, escopo autorizado e critérios verificáveis.
- **Consequências** — Cada GATE tem aceite próprio. O próximo exige autorização separada.
- **Status** — `ACCEPTED`.
- **Evidência de aprovação** — Instrução explícita do gestor no Scaffolding Universal V3, versão 1.0, seção 9, para ADR-010.

## ADR-011

### Realizar commits manualmente no Antigravity

- **Data** — 2026-12-11.
- **Contexto** — O gestor definiu o fluxo de versionamento do repositório.
- **Alternativas consideradas** — Commits manuais pelo responsável no Antigravity. Outras alternativas não foram registradas pelo gestor.
- **Decisão** — O responsável realizará os commits manualmente pelo Antigravity.
- **Justificativa** — Preservar o controle do responsável sobre o versionamento.
- **Consequências** — Operações Git de escrita exigem autorização.
- **Status** — `ACCEPTED`.
- **Evidência de aprovação** — Instrução explícita do gestor no Scaffolding Universal V3, versão 1.0, seção 9, para ADR-011.

## ADR-012

### Compartilhar firmware com cinco perfis

- **Data** — 2026-12-11.
- **Contexto** — Os cinco projetos podem compartilhar funções embarcadas.
- **Alternativas consideradas** — Firmware compartilhado com perfis P01 a P05. A avaliação comparativa permanece pendente.
- **Decisão** — Propor firmware modular compartilhado, com cinco perfis de operação.
- **Justificativa** — Avaliar potencial de reutilização e manutenção.
- **Consequências** — A viabilidade depende de especificações, limites e periféricos de cada perfil.
- **Status** — `PROPOSED`.
- **Evidência de aprovação** — Pendente. Proposta registrada pelo gestor no Scaffolding Universal V3, versão 1.0, seção 9.

## ADR-013

### Compartilhar o aplicativo entre os projetos

- **Data** — 2026-12-11.
- **Contexto** — As centrais terão configuração e monitoramento pelo aplicativo.
- **Alternativas consideradas** — Aplicativo compartilhado com interface adaptada ao perfil ativo. A avaliação comparativa permanece pendente.
- **Decisão** — Propor um aplicativo compartilhado entre os cinco projetos.
- **Justificativa** — Avaliar a reutilização dos fluxos de configuração e monitoramento.
- **Consequências** — Permissões, compatibilidade e funcionalidades por perfil precisam de especificação.
- **Status** — `PROPOSED`.
- **Evidência de aprovação** — Pendente. Proposta registrada pelo gestor no Scaffolding Universal V3, versão 1.0, seção 9.

## ADR-014

### Homologar uma central piloto antes da escala

- **Data** — 2026-12-11.
- **Contexto** — O dimensionamento inicial considera dez centrais.
- **Alternativas consideradas** — Uma central piloto antes da escala. A avaliação comparativa permanece pendente.
- **Decisão** — Propor o desenvolvimento e a homologação de uma central piloto antes de produzir as demais.
- **Justificativa** — Avaliar riscos técnicos antes de ampliar a montagem.
- **Consequências** — A sequência depende de aprovação e critérios de homologação física.
- **Status** — `PROPOSED`.
- **Evidência de aprovação** — Pendente. Proposta registrada pelo gestor no Scaffolding Universal V3, versão 1.0, seção 9.

## ADR-015

### Priorizar operação autônoma da central

- **Data** — 2026-12-11.
- **Contexto** — A conectividade com o aplicativo pode variar conforme o ambiente de uso.
- **Alternativas consideradas** — Operação essencial sem conexão permanente com o aplicativo. A avaliação comparativa permanece pendente.
- **Decisão** — Propor a operação autônoma das funções essenciais da central.
- **Justificativa** — Preservar as funções essenciais durante indisponibilidade de conexão com o aplicativo.
- **Consequências** — Funções essenciais e modos de falha precisam de especificação e validação.
- **Status** — `PROPOSED`.
- **Evidência de aprovação** — Pendente. Proposta registrada pelo gestor no Scaffolding Universal V3, versão 1.0, seção 9.

## ADR-016

### Padronizar hardware com periféricos por projeto

- **Data** — 2026-12-11.
- **Contexto** — A arquitetura precisa atender cinco perfis com potencial de reutilização.
- **Alternativas consideradas** — Central padronizada com periféricos específicos. A avaliação comparativa permanece pendente.
- **Decisão** — Propor arquitetura de hardware padronizada com periféricos específicos por projeto.
- **Justificativa** — Avaliar ganhos de montagem, manutenção e custo.
- **Consequências** — A viabilidade elétrica e o grau de compartilhamento do circuito dependem de revisão técnica.
- **Status** — `PROPOSED`.
- **Evidência de aprovação** — Pendente. Proposta registrada pelo gestor no Scaffolding Universal V3, versão 1.0, seção 9.
