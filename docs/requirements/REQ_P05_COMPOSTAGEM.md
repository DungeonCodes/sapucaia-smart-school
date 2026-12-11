# Requisitos recuperados — P05 — Compostagem inteligente

A [proveniência](../../hardware/bom/references/BOM_V4_PROVENANCE.md) identifica os arquivos e o commit das fontes. Aprovação de planejamento tem alcance documental. A origem não documenta prioridades específicas para estes registros.

## REQ-P05-001

Acompanhar temperatura em duas regiões com duas sondas DS18B20 identificadas por ROM, um pull-up de 4,7 kΩ e um conector compartilhado por equipe. Comparar com ambiente por DHT11.

- **Fonte e localização** — [projetos/P05_COMPOSTAGEM_INTELIGENTE.md, linhas 9–20](https://github.com/DungeonCodes/plano_ti_pedagogico_2027/blob/7745bf006f0a71aef5005f5f66cedabb0493d7c1/docs/rascunhos/1_medio/2027/central_inteligente_esp32/projetos/P05_COMPOSTAGEM_INTELIGENTE.md#L9-L20)
- **Status** — CONFIRMADO para planejamento.
- **Dependências e decisões associadas** — [ADR-020](../decisions.md#adr-020); [Q-014](../open_questions.md#q-014).
- **Restrições, pendências e observações** — Barramento 1-Wire, quatro sondas, dois resistores e dois conectores no cenário B. Confirmar cabo, integridade da sonda, vedação e posições.

## REQ-P05-002

Exibir diferenças, tendências, falhas e alertas. Registrar séries e intervenções com RTC e permitir configurar associação e limites autorizados no app.

- **Fonte e localização** — [projetos/P05_COMPOSTAGEM_INTELIGENTE.md, linhas 16–30](https://github.com/DungeonCodes/plano_ti_pedagogico_2027/blob/7745bf006f0a71aef5005f5f66cedabb0493d7c1/docs/rascunhos/1_medio/2027/central_inteligente_esp32/projetos/P05_COMPOSTAGEM_INTELIGENTE.md#L16-L30)
- **Status** — DIRETRIZ recuperada.
- **Dependências e decisões associadas** — [ADR-003](../decisions.md#adr-003), [ADR-021](../decisions.md#adr-021); [Q-026](../open_questions.md#q-026) e [Q-029](../open_questions.md#q-029).
- **Restrições, pendências e observações** — Limiar e tempo de ensaio em aberto. Sondas devem ser distinguíveis quando uma falhar.

## REQ-P05-003

Tratar umidade do composto como atividade experimental até comparação com referência. Limitar a aquisição institucional do P05 a eletrônicos.

- **Fonte e localização** — [projetos/P05_COMPOSTAGEM_INTELIGENTE.md, linhas 11–26](https://github.com/DungeonCodes/plano_ti_pedagogico_2027/blob/7745bf006f0a71aef5005f5f66cedabb0493d7c1/docs/rascunhos/1_medio/2027/central_inteligente_esp32/projetos/P05_COMPOSTAGEM_INTELIGENTE.md#L11-L26)
- **Status** — HIPÓTESE quanto à umidade; CONFIRMADO quanto à aquisição.
- **Dependências e decisões associadas** — [ADR-008](../decisions.md#adr-008), [ADR-020](../decisions.md#adr-020); [Q-014](../open_questions.md#q-014).
- **Restrições, pendências e observações** — Composteiras, estruturas e insumos permanecem com as equipes. Sem motores, ventiladores, bombas, pH ou revolvimento automático no escopo da ficha.
