# Requisitos recuperados — Central comum

A [proveniência](../../hardware/bom/references/BOM_V4_PROVENANCE.md) identifica os arquivos e o commit das fontes. Aprovação de planejamento tem alcance documental. A origem não documenta prioridades específicas para estes registros.

## REQ-CORE-001

Dimensionar dez centrais para dez equipes, com cinco equipes por turma e uma equipe de cada perfil em cada turma. Reservar uma das dez centrais para cada equipe P03.

- **Fonte e localização** — [PENDENCIAS_E_DECISOES.md, linhas 5–7](https://github.com/DungeonCodes/plano_ti_pedagogico_2027/blob/7745bf006f0a71aef5005f5f66cedabb0493d7c1/docs/rascunhos/1_medio/2027/central_inteligente_esp32/PENDENCIAS_E_DECISOES.md#L5-L7)
- **Status** — CONFIRMADO para planejamento.
- **Dependências e decisões associadas** — [ADR-004](../decisions.md#adr-004), [ADR-017](../decisions.md#adr-017).
- **Restrições, pendências e observações** — Vínculo nominal entre centrais e equipes ainda a confirmar em Q-030.

## REQ-CORE-002

Usar a plataforma ESP32-S3 DevKit N16R8 como referência aprovada de planejamento, com 16 MB de Flash, 8 MB de PSRAM e acesso a SPI, I²C, I²S, UART, ADC, GPIO e BLE/Wi-Fi. O 1-Wire por software consta na arquitetura.

- **Fonte e localização** — [ARQUITETURA_TECNICA.md, linhas 3–7](https://github.com/DungeonCodes/plano_ti_pedagogico_2027/blob/7745bf006f0a71aef5005f5f66cedabb0493d7c1/docs/rascunhos/1_medio/2027/central_inteligente_esp32/ARQUITETURA_TECNICA.md#L3-L7)
- **Status** — CONFIRMADO para planejamento.
- **Dependências e decisões associadas** — [ADR-009](../decisions.md#adr-009), [ADR-018](../decisions.md#adr-018); [Q-002](../open_questions.md#q-002) e [Q-018](../open_questions.md#q-018).
- **Restrições, pendências e observações** — Preferir USB-C com esquema. Placa comercial, revisão, pinagem e capacidades reais dependem de verificação.

## REQ-CORE-003

Integrar TFT ST7735 colorido de 1,8 pol. e 128 × 160 com leitor SD integrado e cartão SDHC de 8 GB, e RTC DS3231 com bateria.

- **Fonte e localização** — [ARQUITETURA_TECNICA.md, linhas 22–26](https://github.com/DungeonCodes/plano_ti_pedagogico_2027/blob/7745bf006f0a71aef5005f5f66cedabb0493d7c1/docs/rascunhos/1_medio/2027/central_inteligente_esp32/ARQUITETURA_TECNICA.md#L22-L26)
- **Status** — CONFIRMADO para planejamento.
- **Dependências e decisões associadas** — [ADR-018](../decisions.md#adr-018); [Q-003](../open_questions.md#q-003) a [Q-005](../open_questions.md#q-005).
- **Restrições, pendências e observações** — SPI com CS separados se compartilhado, cartão FAT32 e RTC I²C 0x68 são a referência. Confirmar pinagem, níveis, MISO, formato do slot, pull-ups e recarga/compatibilidade da célula.

## REQ-CORE-004

Usar fonte fechada individual de 5 V DC / 3 A e proteções SELV. Manter USB e P4 mutuamente exclusivos até validar a placa comercial e o caminho VBUS.

- **Fonte e localização** — [ARQUITETURA_TECNICA.md, linhas 28–46](https://github.com/DungeonCodes/plano_ti_pedagogico_2027/blob/7745bf006f0a71aef5005f5f66cedabb0493d7c1/docs/rascunhos/1_medio/2027/central_inteligente_esp32/ARQUITETURA_TECNICA.md#L28-L46)
- **Status** — CONFIRMADO para planejamento.
- **Dependências e decisões associadas** — [ADR-018](../decisions.md#adr-018); [Q-006](../open_questions.md#q-006) e [Q-017](../open_questions.md#q-017).
- **Restrições, pendências e observações** — Os valores de consumo da fonte são reservas de engenharia sem medição. Dimensionar fusível e condutores, conferir polaridade, corrente, picos, ripple, queda, recuperação e térmica do regulador.

## REQ-CORE-005

Prototipar em protoboard e montar em fenolite ilhada de 5 × 7 cm, com caixa de tampa transparente e acesso ao TFT, cartão e conexões.

- **Fonte e localização** — [REQUISITOS_CENTRAL.md, linhas 7–9](https://github.com/DungeonCodes/plano_ti_pedagogico_2027/blob/7745bf006f0a71aef5005f5f66cedabb0493d7c1/docs/rascunhos/1_medio/2027/central_inteligente_esp32/REQUISITOS_CENTRAL.md#L7-L9)
- **Status** — CONFIRMADO para planejamento.
- **Dependências e decisões associadas** — [ADR-018](../decisions.md#adr-018); [Q-015](../open_questions.md#q-015) e [Q-016](../open_questions.md#q-016).
- **Restrições, pendências e observações** — Schuhmacher 185 × 155 × 85 mm é referência. Falta gabarito, volume útil, ventilação, IP após furação, conectores e alívio de tração.

## REQ-CORE-006

Entregar base pré-montada e programada pelo responsável técnico. Permitir a verificação de leituras válidas, discrepantes ou indisponíveis e identificação da central, perfil e dispositivos.

- **Fonte e localização** — [REQUISITOS_CENTRAL.md, linhas 3–6](https://github.com/DungeonCodes/plano_ti_pedagogico_2027/blob/7745bf006f0a71aef5005f5f66cedabb0493d7c1/docs/rascunhos/1_medio/2027/central_inteligente_esp32/REQUISITOS_CENTRAL.md#L3-L6)
- **Status** — CONFIRMADO quanto à responsabilidade e DIRETRIZ recuperada quanto às funções.
- **Dependências e decisões associadas** — [ADR-002](../decisions.md#adr-002), [ADR-003](../decisions.md#adr-003).
- **Restrições, pendências e observações** — Alterações estudantis limitadas às interações e aos parâmetros autorizados. Compatibilidade entre hardware e perfis ainda depende de validação.

## REQ-CORE-007

Usar base de sensores, sinalização, relé e conectores compartilhada e complementar por perfil, conforme a matriz de sensores.

- **Fonte e localização** — [MATRIZ_SENSORES_PROJETOS.md, linhas 3–11](https://github.com/DungeonCodes/plano_ti_pedagogico_2027/blob/7745bf006f0a71aef5005f5f66cedabb0493d7c1/docs/rascunhos/1_medio/2027/central_inteligente_esp32/MATRIZ_SENSORES_PROJETOS.md#L3-L11)
- **Status** — PROPOSTO para arquitetura técnica.
- **Dependências e decisões associadas** — [ADR-016](../decisions.md#adr-016); [Q-018](../open_questions.md#q-018).
- **Restrições, pendências e observações** — O ultrassônico didático é distinto dos kits P03. Pinagem definitiva postergada ao piloto no registro docente.

## REQ-CORE-008

Exibir localmente central, projeto, sensores, atuadores, leituras, alertas, conexão, modo, erros e parâmetros-chave, com texto ou símbolo além de cor.

- **Fonte e localização** — [REQUISITOS_CENTRAL.md, linhas 5–10](https://github.com/DungeonCodes/plano_ti_pedagogico_2027/blob/7745bf006f0a71aef5005f5f66cedabb0493d7c1/docs/rascunhos/1_medio/2027/central_inteligente_esp32/REQUISITOS_CENTRAL.md#L5-L10)
- **Status** — DIRETRIZ recuperada.
- **Dependências e decisões associadas** — [ADR-013](../decisions.md#adr-013).
- **Restrições, pendências e observações** — Telas específicas por perfil. Ajustes avançados no app conforme permissões.

## REQ-CORE-009

Operar com motor local e configuração válida mesmo sem conexão contínua. Modo manual supervisionado, retorno seguro após falha e diagnóstico local.

- **Fonte e localização** — [REQUISITOS_CENTRAL.md, linhas 5–10](https://github.com/DungeonCodes/plano_ti_pedagogico_2027/blob/7745bf006f0a71aef5005f5f66cedabb0493d7c1/docs/rascunhos/1_medio/2027/central_inteligente_esp32/REQUISITOS_CENTRAL.md#L5-L10)
- **Status** — PROPOSTO no repositório técnico.
- **Dependências e decisões associadas** — [ADR-012](../decisions.md#adr-012), [ADR-015](../decisions.md#adr-015); [Q-023](../open_questions.md#q-023).
- **Restrições, pendências e observações** — Teto de atuação, parada e validação de falhas prevalecem sobre ações do app.

## REQ-CORE-010

Persistir configurações versionadas e calibrações em Flash interna. Registrar histórico no SD com referência temporal do RTC e sinalizar falha sem interromper automação segura.

- **Fonte e localização** — [ARQUITETURA_FIRMWARE.md, linhas 115–127](https://github.com/DungeonCodes/plano_ti_pedagogico_2027/blob/7745bf006f0a71aef5005f5f66cedabb0493d7c1/docs/rascunhos/1_medio/2027/central_inteligente_esp32/ARQUITETURA_FIRMWARE.md#L115-L127)
- **Status** — CONFIRMADO como arquitetura de armazenamento de planejamento.
- **Dependências e decisões associadas** — [ADR-021](../decisions.md#adr-021); [Q-024](../open_questions.md#q-024) e [Q-026](../open_questions.md#q-026).
- **Restrições, pendências e observações** — NVS/LittleFS, retenção, extração, limites, retirada segura, integridade e recuperação precisam de avaliação. Sem homologação do armazenamento.

## REQ-CORE-011

Usar um painel determinístico de telemetria, calibração, diagnóstico e regras, com identificação, sessão autorizada, medições com unidades, modos, alertas e condições das saídas.

- **Fonte e localização** — [REQUISITOS_APLICATIVO.md, linhas 9–45](https://github.com/DungeonCodes/plano_ti_pedagogico_2027/blob/7745bf006f0a71aef5005f5f66cedabb0493d7c1/docs/rascunhos/1_medio/2027/central_inteligente_esp32/REQUISITOS_APLICATIVO.md#L9-L45)
- **Status** — PROPOSTO para interface e conjunto de funções.
- **Dependências e decisões associadas** — [ADR-003](../decisions.md#adr-003), [ADR-013](../decisions.md#adr-013); [Q-021](../open_questions.md#q-021) e [Q-025](../open_questions.md#q-025).
- **Restrições, pendências e observações** — O catálogo FA-01 a FA-22 é proposto. Permissões e limites nas duas pontas são mandatórios por AGENTS.md. Controle manual, histórico e importação/exportação passam por futuras especificações.

## REQ-CORE-012

Recuperar BLE GATT como protocolo documentado de origem e PWA/Web Bluetooth como candidata. Prever identificação, escrita autorizada com confirmação, reconexão e histórico paginado ou fragmentado.

- **Fonte e localização** — [PROTOCOLO_COMUNICACAO.md, linhas 69–103](https://github.com/DungeonCodes/plano_ti_pedagogico_2027/blob/7745bf006f0a71aef5005f5f66cedabb0493d7c1/docs/rascunhos/1_medio/2027/central_inteligente_esp32/PROTOCOLO_COMUNICACAO.md#L69-L103)
- **Status** — PROPOSTO no repositório técnico.
- **Dependências e decisões associadas** — [Q-020](../open_questions.md#q-020) a [Q-023](../open_questions.md#q-023) e [Q-025](../open_questions.md#q-025).
- **Restrições, pendências e observações** — Compatibilidade com Chromebooks institucionais, contexto de implantação, integração e protocolos seguem pendentes. Consultar também COMPARATIVO_TECNOLOGIAS_APP.md, linhas 32–55.

## REQ-CORE-013

Priorizar estados seguros, rotinas de parada, proteção contra configuração inválida e ações de diagnóstico sob falhas e reinicialização.

- **Fonte e localização** — [SEGURANCA_OPERACIONAL.md, linhas 41–70](https://github.com/DungeonCodes/plano_ti_pedagogico_2027/blob/7745bf006f0a71aef5005f5f66cedabb0493d7c1/docs/rascunhos/1_medio/2027/central_inteligente_esp32/SEGURANCA_OPERACIONAL.md#L41-L70)
- **Status** — DIRETRIZ recuperada.
- **Dependências e decisões associadas** — [Q-017](../open_questions.md#q-017), [Q-025](../open_questions.md#q-025) e [Q-029](../open_questions.md#q-029).
- **Restrições, pendências e observações** — Limiar, perda de conexão, tempos e rearme dependerão de especificação aprovada. Em ambiente escolar manter SELV e restrição local para 127/220 V.
