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
- **Alternativas consideradas** — Central completa, central mínima e central híbrida na auditoria 002B.
- **Decisão** — Adotar conceitualmente a arquitetura híbrida C, com central padronizada e periféricos específicos por projeto.
- **Justificativa** — Padronizar a central, limitar duplicação de componentes e facilitar montagem e manutenção.
- **Consequências** — A viabilidade elétrica e o grau de compartilhamento do circuito dependem de revisão técnica.
- **Status** — `ACCEPTED` em conceito.
- **Evidência de aprovação** — Diretriz D01, seção 4 da instrução do gestor de GATE-002D. Histórico: `PROPOSED` no Scaffolding Universal V3, versão 1.0, seção 9.

## ADR-017

### Registrar a distribuição planejada das dez centrais

- **Data** — 2026-12-11, registro no destino da definição de origem.
- **Contexto** — O ADR-004 registra o total inicial e o planejamento de origem especifica as equipes.
- **Alternativas consideradas** — Uma central por equipe, uma equipe de cada perfil por turma. A escolha de outra distribuição operacional não consta no registro.
- **Decisão** — Planejar cinco equipes em cada uma das duas turmas, com uma central por equipe. As duas centrais P03 já compõem o total de dez.
- **Justificativa** — Cobrir os cinco temas nas duas turmas conforme aprovação docente.
- **Consequências** — O cadastro e a atribuição efetiva continuam em Q-030.
- **Status** — `ACCEPTED` no escopo de planejamento.
- **Evidência de aprovação** — [Definições aprovadas por Rafael em 08/12/2026, linhas 5–7](https://github.com/DungeonCodes/plano_ti_pedagogico_2027/blob/7745bf006f0a71aef5005f5f66cedabb0493d7c1/docs/rascunhos/1_medio/2027/central_inteligente_esp32/PENDENCIAS_E_DECISOES.md#L5-L7).

## ADR-018

### Registrar o conjunto comum aprovado para planejamento

- **Data** — 2026-12-11, registro no destino da definição de origem.
- **Contexto** — A recuperação trouxe a configuração V4 que sustenta a referência inicial do ADR-009.
- **Alternativas consideradas** — A V4 sucedeu as hipóteses V3 de placa em seleção, SD/RTC em avaliação e fonte de 5 V / 2 A.
- **Decisão** — Adotar como referência aprovada de planejamento DevKit ESP32-S3 N16R8, ST7735 de 1,8 pol. com leitor integrado, cartão de 8 GB, RTC DS3231 com bateria, caixa de tampa transparente, fenolite 5 × 7 cm e fonte fechada individual de 5 V / 3 A. Definir pinagem definitiva no piloto.
- **Justificativa** — Documentar a seleção registrada para o cenário B.
- **Consequências** — Placa comercial, SKU de caixa e variantes físicas, elétricas e mecânicas seguem sujeitos a auditoria e homologação.
- **Status** — `ACCEPTED` no escopo de planejamento.
- **Evidência de aprovação** — [Definições aprovadas por Rafael em 08/12/2026, linhas 5–13](https://github.com/DungeonCodes/plano_ti_pedagogico_2027/blob/7745bf006f0a71aef5005f5f66cedabb0493d7c1/docs/rascunhos/1_medio/2027/central_inteligente_esp32/PENDENCIAS_E_DECISOES.md#L5-L13).

## ADR-019

### Registrar a escolha condicionada de válvula e fonte P01

- **Data** — 2026-12-11, registro no destino da definição de origem.
- **Contexto** — A V4 diferencia a carga e sua fonte de alimentação.
- **Alternativas consideradas** — Válvula NF alimentada por fonte fechada. Outras opções não constam na aprovação do perfil.
- **Decisão** — Usar como referência de planejamento válvula NF de 12 V DC e fonte fechada de 12 V / 2 A sujeita à confirmação da corrente da válvula.
- **Justificativa** — Preservar o estado fechado previsto quando há perda de alimentação.
- **Consequências** — Os 2 A descrevem a fonte. Corrente, regime e proteção da carga dependem da revisão técnica.
- **Status** — `ACCEPTED` no escopo de planejamento.
- **Evidência de aprovação** — [Definições aprovadas por Rafael em 08/12/2026, linhas 7–9, com tensão da válvula na ficha P01](https://github.com/DungeonCodes/plano_ti_pedagogico_2027/blob/7745bf006f0a71aef5005f5f66cedabb0493d7c1/docs/rascunhos/1_medio/2027/central_inteligente_esp32/PENDENCIAS_E_DECISOES.md#L7-L9).

## ADR-020

### Registrar seleções de sensores P04 e P05 para planejamento

- **Data** — 2026-12-11, registro no destino da definição de origem.
- **Contexto** — Os perfis de meteorologia e compostagem têm referências selecionadas na V4.
- **Alternativas consideradas** — T1592 no P04, FC-37 opcional, e duas sondas no P05. O registro exclui pluviômetro comercial, boia e anemômetro da proposta vigente.
- **Decisão** — Planejar T1592 para nível de 0 a 100% da faixa calibrada no P04 e duas sondas de temperatura por equipe no P05. Manter FC-37 opcional e umidade do composto experimental.
- **Justificativa** — Delimitar os sensores e grandezas aprovados na origem.
- **Consequências** — Faixa útil, variantes, durabilidade, calibração e instalação aguardam evidências. Permanecem as restrições dos ADR-007 e ADR-008.
- **Status** — `ACCEPTED` no escopo de planejamento.
- **Evidência de aprovação** — [Definições aprovadas por Rafael em 08/12/2026, linhas 9–11](https://github.com/DungeonCodes/plano_ti_pedagogico_2027/blob/7745bf006f0a71aef5005f5f66cedabb0493d7c1/docs/rascunhos/1_medio/2027/central_inteligente_esp32/PENDENCIAS_E_DECISOES.md#L9-L11).

## ADR-021

### Registrar arquitetura de armazenamento de planejamento

- **Data** — 2026-12-11, registro no destino da definição de origem.
- **Contexto** — O documento de firmware de origem registra seção de arquitetura aprovada e condições de verificação.
- **Alternativas consideradas** — Flash interna, SDHC e RTC para funções distintas. NVS e LittleFS constam como opções de implementação.
- **Decisão** — Usar como referência de planejamento Flash interna para configurações, SDHC de 8 GB para históricos CSV e RTC para referência temporal.
- **Justificativa** — Preservar registro local e permitir diagnóstico sem colocar a operação segura na dependência do SD.
- **Consequências** — Implementação, retenção, tempos de escrita, sincronização, perda de dados e comportamento físico continuam pendentes.
- **Status** — `ACCEPTED` no escopo de planejamento.
- **Evidência de aprovação** — [Arquitetura de armazenamento aprovada, linhas 115–127](https://github.com/DungeonCodes/plano_ti_pedagogico_2027/blob/7745bf006f0a71aef5005f5f66cedabb0493d7c1/docs/rascunhos/1_medio/2027/central_inteligente_esp32/ARQUITETURA_FIRMWARE.md#L115-L127).

## ADR-022

### Padronizar gabinete Steck de tampa transparente

- **Data** — 2026-12-11.
- **Contexto** — Padronização das centrais e revisão documental da BOM V5.
- **Alternativas consideradas** — Reutilizar Schuhmacher ou Patola.
- **Decisão** — Usar o Steck referência comercial 1399780, dimensão externa de trabalho 234 × 174 × 90 mm.
- **Justificativa** — Facilita inspeção e padroniza o invólucro.
- **Consequências** — Dimensões internas, junções, recortes e ensaios continuam condicionais.
- **Status** — `ACCEPTED` em conceito.
- **Evidência de aprovação** — Diretriz D02, seção 4 da instrução do gestor de GATE-002D. [Relatório](../outputs/GATE-002D/RELATORIO_PADRONIZACAO_V5.md)

## ADR-023

### Usar expansão ESP32-S3 nas dez centrais

- **Data** — 2026-12-11.
- **Contexto** — Padronização das centrais e revisão documental da BOM V5.
- **Alternativas consideradas** — Bornes de placa auxiliar ou chicote com headers.
- **Decisão** — Prever uma placa de expansão por central, V5-ESP-EXP.
- **Justificativa** — Facilita identificação de pinos, manutenção e repetição da montagem.
- **Consequências** — SKU, capacidade dos bornes, pinout físico e compatibilidade com a DevKit em Q-043.
- **Status** — `ACCEPTED` em conceito.
- **Evidência de aprovação** — Diretriz D03, seção 4 da instrução do gestor de GATE-002D. [Relatório](../outputs/GATE-002D/RELATORIO_PADRONIZACAO_V5.md)

## ADR-024

### Dimensionar com fonte externa 5 V DC / 3 A

- **Data** — 2026-12-11.
- **Contexto** — Padronização das centrais e revisão documental da BOM V5.
- **Alternativas consideradas** — SKU econômico 3509 e Mean Well GST18A05-P1J.
- **Decisão** — Usar 5 V / 3 A externos como referência de dimensionamento em cada central.
- **Justificativa** — Separa a potência principal da regulação lógica e uniformiza a entrada.
- **Consequências** — Qualificar a fonte no piloto. Ramo separado de 12 V do P01 permanece.
- **Status** — `ACCEPTED` em conceito.
- **Evidência de aprovação** — Diretriz D04, seção 4 da instrução do gestor de GATE-002D. [Relatório](../outputs/GATE-002D/RELATORIO_PADRONIZACAO_V5.md)

## ADR-025

### Distribuir alimentação interna em paralelo

- **Data** — 2026-12-11.
- **Contexto** — Padronização das centrais e revisão documental da BOM V5.
- **Alternativas consideradas** — Cascatear cargas pelo regulador da DevKit.
- **Decisão** — Distribuir +5 V e GND em nós separados, vermelho e preto, com ramais identificados.
- **Justificativa** — Permite analisar corrente, falha e manutenção por ramo.
- **Consequências** — Bitolas, configuração de referência comum e necessidade de 3,3 V dedicado pendentes.
- **Status** — `ACCEPTED` em conceito.
- **Evidência de aprovação** — Diretriz D05, seção 4 da instrução do gestor de GATE-002D. [Relatório](../outputs/GATE-002D/RELATORIO_PADRONIZACAO_V5.md)

## ADR-026

### Instalar conector P4 fêmea de painel

- **Data** — 2026-12-11.
- **Contexto** — Padronização das centrais e revisão documental da BOM V5.
- **Alternativas consideradas** — Adaptador P4 solto de bancada.
- **Decisão** — Fixar P4 fêmea por porca, referência 5,5 × 2,1 mm e pelo menos 3 A DC documentados para o conjunto.
- **Justificativa** — Usa a fonte com cabo preservado e retém mecanicamente a entrada.
- **Consequências** — Verificar plugue, polaridade, terminais protegidos, recorte e vedação.
- **Status** — `ACCEPTED` em conceito.
- **Evidência de aprovação** — Diretriz D06, seção 4 da instrução do gestor de GATE-002D. [Relatório](../outputs/GATE-002D/RELATORIO_PADRONIZACAO_V5.md)

## ADR-027

### Instalar interruptor geral físico DC

- **Data** — 2026-12-11.
- **Contexto** — Padronização das centrais e revisão documental da BOM V5.
- **Alternativas consideradas** — Desenergizar removendo o plugue.
- **Decisão** — Prever seccionamento geral por interruptor físico, preferencialmente de painel.
- **Justificativa** — Facilita operação e manutenção independentemente dos botões funcionais.
- **Consequências** — Capacidade DC, corrente de partida, recorte, proteção e vedação pendentes.
- **Status** — `ACCEPTED` em conceito.
- **Evidência de aprovação** — Diretriz D07, seção 4 da instrução do gestor de GATE-002D. [Relatório](../outputs/GATE-002D/RELATORIO_PADRONIZACAO_V5.md)

## ADR-028

### Exigir proteção elétrica interna

- **Data** — 2026-12-11.
- **Contexto** — Padronização das centrais e revisão documental da BOM V5.
- **Alternativas consideradas** — Proteção V4, fusível, PPTC, MOSFET ou eFuse.
- **Decisão** — Exigir proteção contra inversão, sobrecorrente e curto, desacoplamento e transientes quando necessários.
- **Justificativa** — Coordena a energia, a manutenção e a proteção dos ramais.
- **Consequências** — Circuito, componentes e posição relativa ao interruptor serão dimensionados em GATE-003.
- **Status** — `ACCEPTED` em conceito.
- **Evidência de aprovação** — Diretriz D08, seção 4 da instrução do gestor de GATE-002D. [Relatório](../outputs/GATE-002D/RELATORIO_PADRONIZACAO_V5.md)

## ADR-029

### Adotar AHT20 para temperatura e umidade do P02

- **Data** — 2026-12-11.
- **Contexto** — Padronização das centrais e revisão documental da BOM V5.
- **Alternativas consideradas** — SHT30 como contingência.
- **Decisão** — Usar AHT20 para medir o ar das salas. Manter BH1750 e a diretriz sem captação de áudio.
- **Justificativa** — A seleção corresponde às condições de uso interno.
- **Consequências** — Modelo do módulo, posição externa, cabo e pull-ups devem ser validados.
- **Status** — `ACCEPTED` em conceito.
- **Evidência de aprovação** — Diretriz D09, seção 4 da instrução do gestor de GATE-002D. [Relatório](../outputs/GATE-002D/RELATORIO_PADRONIZACAO_V5.md)

## ADR-030

### Priorizar PCA9685 para a indicação RGB do P03

- **Data** — 2026-12-11.
- **Contexto** — Padronização das centrais e revisão documental da BOM V5.
- **Alternativas consideradas** — LEDs endereçáveis como contingência.
- **Decisão** — PCA9685 é o candidato principal para os 15 canais RGB de cinco lixeiras, um módulo por equipe P03.
- **Justificativa** — Libera saídas da DevKit e mantém indicação individual.
- **Consequências** — Driver, corrente, cabos e falha segura pendentes. Captura de Echo segue via independente.
- **Status** — `ACCEPTED` em conceito.
- **Evidência de aprovação** — Diretriz D10, seção 4 da instrução do gestor de GATE-002D. [Relatório](../outputs/GATE-002D/RELATORIO_PADRONIZACAO_V5.md)

## ADR-031

### Padronizar montagem com ESP32 removível

- **Data** — 2026-12-11.
- **Contexto** — Padronização das centrais e revisão documental da BOM V5.
- **Alternativas consideradas** — Soldagem da DevKit e protoboard permanente.
- **Decisão** — Projetar montagem comum que permita retirar e substituir ESP32 e acessar as conexões.
- **Justificativa** — Reduz retrabalho e facilita manutenção.
- **Consequências** — Fixação, folgas, acesso USB, chicotes e placa auxiliar condicionados ao gabarito.
- **Status** — `ACCEPTED` em conceito.
- **Evidência de aprovação** — Diretriz D11, seção 4 da instrução do gestor de GATE-002D. [Relatório](../outputs/GATE-002D/RELATORIO_PADRONIZACAO_V5.md)

## ADR-032

### Exigir passagem e vedação mecânica de cabos

- **Data** — 2026-12-11.
- **Contexto** — Padronização das centrais e revisão documental da BOM V5.
- **Alternativas consideradas** — Prensa-cabos, membranas, passagem múltipla e divisível.
- **Decisão** — Adotar passagem mecânica com retenção, sem colas, silicone ou adesivo. Avaliar prensa-cabos IP68 como primeira opção técnica.
- **Justificativa** — Protege a capa, organiza os ramais e permite substituição.
- **Consequências** — Identificar diâmetros, conectores, tampões, furação e o grau do conjunto por perfil.
- **Status** — `ACCEPTED` em conceito.
- **Evidência de aprovação** — Diretriz D12, seção 4 da instrução do gestor de GATE-002D. [Relatório](../outputs/GATE-002D/RELATORIO_PADRONIZACAO_V5.md)

## ADR-033

### Alimentação com domínios separados e eFuse retentiva

- **Data** — 2026-12-11.
- **Contexto** — Dimensionamento e montagem no GATE-003.
- **Alternativas consideradas** — Comparar 3509 e Mean Well, fusível/PPTC/MOSFET/eFuse e regulador da DevKit.
- **Decisão proposta** — P4, fusível de respaldo, chave e eFuse, 221-415 para cada potencial e buck periférico D24V22F3.
- **Justificativa** — Limitar retorno por USB e sobrecarga de periferia da DevKit.
- **Consequências** — Qualificar tolerâncias, fonte, SOA, térmica e custo. Preserve ADR-024–028.
- **Status** — `PROPOSED`.
- **Evidência** — [Relatório GATE-003](../outputs/GATE-003/RELATORIO_ARQUITETURA_ELETROMECANICA.md). Aceite do piloto pendente.

## ADR-034

### Captura temporal P03 por seleção síncrona e RMT

- **Data** — 2026-12-11.
- **Contexto** — Dimensionamento e montagem no GATE-003.
- **Alternativas consideradas** — Comparar direto, multiplexado e captura local diferencial.
- **Decisão proposta** — Trigger e Echo selecionados com níveis protegidos, OE separado, RMT RX e chicote de oito vias.
- **Justificativa** — Manter cinco ramais e dois GPIO livres.
- **Consequências** — Comprovar geometria, atraso, retorno, níveis e falha de ramal. Preserve ADR-030.
- **Status** — `PROPOSED`.
- **Evidência** — [Relatório GATE-003](../outputs/GATE-003/RELATORIO_ARQUITETURA_ELETROMECANICA.md). Aceite do piloto pendente.

## ADR-035

### Base removível, suporte elevado de display e retenção dos WAGO

- **Data** — 2026-12-11.
- **Contexto** — Dimensionamento e montagem no GATE-003.
- **Alternativas consideradas** — Comparar chapa local, base impressa, montagem em tampa ou nervuras e suporte DIN.
- **Decisão proposta** — Avaliar Steck S000055, moldura S01 sobre a base e dois WAGO 221-505.
- **Justificativa** — Facilitar retirada da bandeja e da DevKit e proteger visor e chicotes.
- **Consequências** — Validar gabarito, resistência, proteção ambiental e térmica. Preserve ADR-022/031/032.
- **Status** — `PROPOSED`.
- **Evidência** — [Relatório GATE-003](../outputs/GATE-003/RELATORIO_ARQUITETURA_ELETROMECANICA.md). Aceite do piloto pendente.

## ADR-036

### Estrutura paramétrica para suportes e fabricação interna

- **Data** — 2026-12-11.
- **Contexto** — Dimensionamento e montagem no GATE-003.
- **Alternativas consideradas** — Comparar PETG, ABS, ASA, chapa usinada e oferta original.
- **Decisão proposta** — Usar OpenSCAD ou FreeCAD como propostas de ferramenta, com PETG para protótipos funcionais em temperatura adequada.
- **Justificativa** — Reproduzir a geometria medida, permitir troca e qualificar os materiais.
- **Consequências** — Registrar tolerâncias de cupom, lote, orientação e tempo depois de medir. Sem liberação de modelo executivo.
- **Status** — `PROPOSED`.
- **Evidência** — [Relatório GATE-003](../outputs/GATE-003/RELATORIO_ARQUITETURA_ELETROMECANICA.md). Aceite do piloto pendente.
