# Requisitos recuperados — P03 — Gestão inteligente de resíduos

A [proveniência](../../hardware/bom/references/BOM_V4_PROVENANCE.md) identifica os arquivos e o commit das fontes. Aprovação de planejamento tem alcance documental. A origem não documenta prioridades específicas para estes registros.

## REQ-P03-001

Monitorar cinco lixeiras existentes por equipe com kits cabeados, uma central por equipe e IDs 01 a 05. São duas equipes, dez kits e duas centrais já incluídas no total de dez.

- **Fonte e localização** — [projetos/P03_MONITORAMENTO_INTELIGENTE_RESIDUOS.md, linhas 5–18](https://github.com/DungeonCodes/plano_ti_pedagogico_2027/blob/7745bf006f0a71aef5005f5f66cedabb0493d7c1/docs/rascunhos/1_medio/2027/central_inteligente_esp32/projetos/P03_MONITORAMENTO_INTELIGENTE_RESIDUOS.md#L5-L18)
- **Status** — CONFIRMADO para planejamento.
- **Dependências e decisões associadas** — [ADR-006](../decisions.md#adr-006), [ADR-017](../decisions.md#adr-017); [Q-011](../open_questions.md#q-011).
- **Restrições, pendências e observações** — Verificar dimensões internas e rota de cada cabo. O HC-SR04/P da central é didático.

## REQ-P03-002

Recuperar por kit uma sonda JSN-SR04T ou AJ-SR04M, condicionamento/proteção, conector, cabo, RGB adicional e três resistores.

- **Fonte e localização** — [projetos/P03_MONITORAMENTO_INTELIGENTE_RESIDUOS.md, linhas 11–20](https://github.com/DungeonCodes/plano_ti_pedagogico_2027/blob/7745bf006f0a71aef5005f5f66cedabb0493d7c1/docs/rascunhos/1_medio/2027/central_inteligente_esp32/projetos/P03_MONITORAMENTO_INTELIGENTE_RESIDUOS.md#L11-L20)
- **Status** — CONFIRMADO como arquitetura cabeada; variante PENDENTE.
- **Dependências e decisões associadas** — [ADR-006](../decisions.md#adr-006); [Q-010](../open_questions.md#q-010), [Q-011](../open_questions.md#q-011), [Q-018](../open_questions.md#q-018).
- **Restrições, pendências e observações** — Levantar metragem, vias, bitola, queda, EMI, proteção, zona cega, alimentação e nível Echo. Estrela, multiplexação, expansão e sinal diferencial são opções.

## REQ-P03-003

Estimar preenchimento por altura de 0 a 100% com calibração vazio/limite, medições sequenciais, timeout, confirmação de leituras e erro fora da faixa útil.

- **Fonte e localização** — [projetos/P03_MONITORAMENTO_INTELIGENTE_RESIDUOS.md, linhas 22–32](https://github.com/DungeonCodes/plano_ti_pedagogico_2027/blob/7745bf006f0a71aef5005f5f66cedabb0493d7c1/docs/rascunhos/1_medio/2027/central_inteligente_esp32/projetos/P03_MONITORAMENTO_INTELIGENTE_RESIDUOS.md#L22-L32)
- **Status** — DIRETRIZ recuperada.
- **Dependências e decisões associadas** — [Q-010](../open_questions.md#q-010), [Q-011](../open_questions.md#q-011), [Q-029](../open_questions.md#q-029).
- **Restrições, pendências e observações** — A estimativa depende da geometria e da superfície irregular. Avaliar interferência, latência, erro e propagação da falha entre kits.

## REQ-P03-004

Listar IDs, estimativas e falhas no TFT. No app, expor cartões individuais, calibração, limiares, registro de coleta e histórico com RTC.

- **Fonte e localização** — [projetos/P03_MONITORAMENTO_INTELIGENTE_RESIDUOS.md, linhas 22–26](https://github.com/DungeonCodes/plano_ti_pedagogico_2027/blob/7745bf006f0a71aef5005f5f66cedabb0493d7c1/docs/rascunhos/1_medio/2027/central_inteligente_esp32/projetos/P03_MONITORAMENTO_INTELIGENTE_RESIDUOS.md#L22-L26)
- **Status** — DIRETRIZ recuperada.
- **Dependências e decisões associadas** — [ADR-003](../decisions.md#adr-003), [ADR-021](../decisions.md#adr-021); [Q-026](../open_questions.md#q-026).
- **Restrições, pendências e observações** — Escopo de monitoramento e sinalização, sem tampa automática, classificação ou IA.
