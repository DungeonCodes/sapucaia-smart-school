# Requisitos recuperados — P01 — Irrigação inteligente

A [proveniência](../../hardware/bom/references/BOM_V4_PROVENANCE.md) identifica os arquivos e o commit das fontes. Aprovação de planejamento tem alcance documental. A origem não documenta prioridades específicas para estes registros.

## REQ-P01-001

Irrigar pela pressão da torneira com válvula NF de 12 V DC. Cada uma das duas equipes tem uma válvula, uma fonte fechada 12 V / 2 A e um diodo de supressão.

- **Fonte e localização** — [projetos/P01_IRRIGACAO_INTELIGENTE.md, linhas 7–14](https://github.com/DungeonCodes/plano_ti_pedagogico_2027/blob/7745bf006f0a71aef5005f5f66cedabb0493d7c1/docs/rascunhos/1_medio/2027/central_inteligente_esp32/projetos/P01_IRRIGACAO_INTELIGENTE.md#L7-L14)
- **Status** — CONFIRMADO para planejamento.
- **Dependências e decisões associadas** — [ADR-019](../decisions.md#adr-019); [Q-007](../open_questions.md#q-007), [Q-017](../open_questions.md#q-017).
- **Restrições, pendências e observações** — 2 A é a capacidade da fonte. Corrente da bobina, regime, relé DC, vazão, roscas, pressão, proteção e ponto de água estão pendentes. Sem bomba ou reservatório auxiliar.

## REQ-P01-002

Usar sensor capacitivo de umidade do solo da central comum e calibrar no substrato real.

- **Fonte e localização** — [projetos/P01_IRRIGACAO_INTELIGENTE.md, linhas 11–20](https://github.com/DungeonCodes/plano_ti_pedagogico_2027/blob/7745bf006f0a71aef5005f5f66cedabb0493d7c1/docs/rascunhos/1_medio/2027/central_inteligente_esp32/projetos/P01_IRRIGACAO_INTELIGENTE.md#L11-L20)
- **Status** — DIRETRIZ recuperada.
- **Dependências e decisões associadas** — [Q-008](../open_questions.md#q-008).
- **Restrições, pendências e observações** — O modelo M05 é referência V4, sujeito a revisão e calibração.

## REQ-P01-003

Iniciar abaixo do limite calibrado, parar no limite superior, aplicar histerese, tempo máximo e intervalo mínimo. Modo manual supervisionado sob as mesmas proteções.

- **Fonte e localização** — [projetos/P01_IRRIGACAO_INTELIGENTE.md, linhas 16–20](https://github.com/DungeonCodes/plano_ti_pedagogico_2027/blob/7745bf006f0a71aef5005f5f66cedabb0493d7c1/docs/rascunhos/1_medio/2027/central_inteligente_esp32/projetos/P01_IRRIGACAO_INTELIGENTE.md#L16-L20)
- **Status** — DIRETRIZ recuperada.
- **Dependências e decisões associadas** — [ADR-003](../decisions.md#adr-003); [Q-029](../open_questions.md#q-029).
- **Restrições, pendências e observações** — A fonte não fixa valores. Toque pode solicitar ação sujeita aos limites.

## REQ-P01-004

Fechar a válvula com falha de sensor, leitura/configuração inválida, reinício ou perda de energia. Revalidar estado antes de reabrir.

- **Fonte e localização** — [projetos/P01_IRRIGACAO_INTELIGENTE.md, linhas 18–25](https://github.com/DungeonCodes/plano_ti_pedagogico_2027/blob/7745bf006f0a71aef5005f5f66cedabb0493d7c1/docs/rascunhos/1_medio/2027/central_inteligente_esp32/projetos/P01_IRRIGACAO_INTELIGENTE.md#L18-L25)
- **Status** — DIRETRIZ recuperada.
- **Dependências e decisões associadas** — [Q-007](../open_questions.md#q-007), [Q-029](../open_questions.md#q-029).
- **Restrições, pendências e observações** — Distinguir estado comandado de fluxo observado. Testar também perda de comunicação e interrupção de fluxo em etapa própria.

## REQ-P01-005

Exibir umidade, modo, limites, estado comandado, tempo restante e bloqueios. App para calibração, limites autorizados, intervalo, temporização, diagnóstico e manual supervisionado. Registrar acionamentos e bloqueios em CSV com RTC.

- **Fonte e localização** — [projetos/P01_IRRIGACAO_INTELIGENTE.md, linhas 20–30](https://github.com/DungeonCodes/plano_ti_pedagogico_2027/blob/7745bf006f0a71aef5005f5f66cedabb0493d7c1/docs/rascunhos/1_medio/2027/central_inteligente_esp32/projetos/P01_IRRIGACAO_INTELIGENTE.md#L20-L30)
- **Status** — DIRETRIZ recuperada.
- **Dependências e decisões associadas** — [ADR-003](../decisions.md#adr-003), [ADR-021](../decisions.md#adr-021); [Q-026](../open_questions.md#q-026).
- **Restrições, pendências e observações** — Autorizações de instalação e manutenção são independentes.
