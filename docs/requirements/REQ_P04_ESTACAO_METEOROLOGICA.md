# Requisitos recuperados — P04 — Estação meteorológica

A [proveniência](../../hardware/bom/references/BOM_V4_PROVENANCE.md) identifica os arquivos e o commit das fontes. Aprovação de planejamento tem alcance documental. A origem não documenta prioridades específicas para estes registros.

## REQ-P04-001

Medir temperatura, umidade, pressão e luz. Referência de expansão por equipe é um BME280 I²C, com DHT11 comparativo e LDR da central.

- **Fonte e localização** — [projetos/P04_ESTACAO_METEOROLOGICA.md, linhas 9–20](https://github.com/DungeonCodes/plano_ti_pedagogico_2027/blob/7745bf006f0a71aef5005f5f66cedabb0493d7c1/docs/rascunhos/1_medio/2027/central_inteligente_esp32/projetos/P04_ESTACAO_METEOROLOGICA.md#L9-L20)
- **Status** — DIRETRIZ recuperada.
- **Dependências e decisões associadas** — [Q-002](../open_questions.md#q-002), [Q-029](../open_questions.md#q-029).
- **Restrições, pendências e observações** — Confirmar SKU BME280, alimentação e pull-ups pelo lote, unidades, posição em abrigo ventilado e proteção contra água, radiação e condensação.

## REQ-P04-002

Apresentar nível de água de 0 a 100% da faixa calibrada. T1592 analógico na referência V4, um por equipe e dois no lote.

- **Fonte e localização** — [projetos/P04_ESTACAO_METEOROLOGICA.md, linhas 13–26](https://github.com/DungeonCodes/plano_ti_pedagogico_2027/blob/7745bf006f0a71aef5005f5f66cedabb0493d7c1/docs/rascunhos/1_medio/2027/central_inteligente_esp32/projetos/P04_ESTACAO_METEOROLOGICA.md#L13-L26)
- **Status** — CONFIRMADO para planejamento.
- **Dependências e decisões associadas** — [ADR-007](../decisions.md#adr-007), [ADR-020](../decisions.md#adr-020); [Q-012](../open_questions.md#q-012) e [Q-013](../open_questions.md#q-013).
- **Restrições, pendências e observações** — Área ativa publicada aproximadamente 40 × 16 mm. Confirmar recipiente, alcance útil, saída no ADC, linearidade, repetibilidade, corrosão, deriva e alimentação no lote. Percentual sem conversão direta para chuva em milímetros.

## REQ-P04-003

Avaliar FC-37 apenas para presença de chuva. Exibir condição dos sensores e nível no TFT, configurar referências vazio/cheio e limites autorizados no app, e manter histórico sincronizado pelo RTC.

- **Fonte e localização** — [projetos/P04_ESTACAO_METEOROLOGICA.md, linhas 16–30](https://github.com/DungeonCodes/plano_ti_pedagogico_2027/blob/7745bf006f0a71aef5005f5f66cedabb0493d7c1/docs/rascunhos/1_medio/2027/central_inteligente_esp32/projetos/P04_ESTACAO_METEOROLOGICA.md#L16-L30)
- **Status** — PROPOSTO quanto ao FC-37 e alertas; DIRETRIZ quanto a leitura e histórico.
- **Dependências e decisões associadas** — [ADR-003](../decisions.md#adr-003), [ADR-021](../decisions.md#adr-021); [Q-013](../open_questions.md#q-013) e [Q-026](../open_questions.md#q-026).
- **Restrições, pendências e observações** — Sem atuador externo, pluviômetro comercial, boia ou anemômetro no escopo descrito.
