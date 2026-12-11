# Requisitos recuperados — P02 — Conforto ambiental

A [proveniência](../../hardware/bom/references/BOM_V4_PROVENANCE.md) identifica os arquivos e o commit das fontes. Aprovação de planejamento tem alcance documental. A origem não documenta prioridades específicas para estes registros.

## REQ-P02-001

Monitorar temperatura, umidade e iluminação em salas, com referências DHT11, LDR e BH1750FVI I²C. Uma unidade BH1750 por equipe e duas no cenário B.

- **Fonte e localização** — [projetos/P02_MONITORAMENTO_AMBIENTAL_SALAS.md, linhas 7–14](https://github.com/DungeonCodes/plano_ti_pedagogico_2027/blob/7745bf006f0a71aef5005f5f66cedabb0493d7c1/docs/rascunhos/1_medio/2027/central_inteligente_esp32/projetos/P02_MONITORAMENTO_AMBIENTAL_SALAS.md#L7-L14)
- **Status** — DIRETRIZ recuperada.
- **Dependências e decisões associadas** — [Q-009](../open_questions.md#q-009).
- **Restrições, pendências e observações** — O LDR mede iluminação relativa na proposta. Posição, precisão, calibração e amostragem em aberto.

## REQ-P02-002

Excluir captação de áudio no P02.

- **Fonte e localização** — Instrução atual do gestor, seção 6 do GATE-002A, e [ADR-005](../decisions.md#adr-005).
- **Status** — CONFIRMADO e vigente.
- **Dependências e decisões associadas** — [ADR-005](../decisions.md#adr-005); D-001.
- **Restrições, pendências e observações** — A restrição alcança amostras temporárias para agregação. A instrução explícita atual prevalece.

## REQ-P02-003

Preservar como histórico o INMP441 I²S, duas unidades, processamento em RAM, janela e limiar para alerta visual de intensidade sonora agregada.

- **Fonte e localização** — [projetos/P02_MONITORAMENTO_AMBIENTAL_SALAS.md, linhas 13–30](https://github.com/DungeonCodes/plano_ti_pedagogico_2027/blob/7745bf006f0a71aef5005f5f66cedabb0493d7c1/docs/rascunhos/1_medio/2027/central_inteligente_esp32/projetos/P02_MONITORAMENTO_AMBIENTAL_SALAS.md#L13-L30)
- **Status** — CONFLITANTE com a restrição vigente.
- **Dependências e decisões associadas** — [ADR-005](../decisions.md#adr-005); [Q-031](../open_questions.md#q-031).
- **Restrições, pendências e observações** — O trecho histórico previa alerta visual de intensidade e buzzer inativo em aula. A linha histórica P02-01 permanece na BOM.

## REQ-P02-004

Exibir grandezas ambientais e falhas no TFT e prever calibração comparativa e limites autorizados no aplicativo.

- **Fonte e localização** — [projetos/P02_MONITORAMENTO_AMBIENTAL_SALAS.md, linhas 16–30](https://github.com/DungeonCodes/plano_ti_pedagogico_2027/blob/7745bf006f0a71aef5005f5f66cedabb0493d7c1/docs/rascunhos/1_medio/2027/central_inteligente_esp32/projetos/P02_MONITORAMENTO_AMBIENTAL_SALAS.md#L16-L30)
- **Status** — DIRETRIZ recuperada com restrição vigente.
- **Dependências e decisões associadas** — [ADR-003](../decisions.md#adr-003), [ADR-005](../decisions.md#adr-005); [Q-009](../open_questions.md#q-009) e [Q-026](../open_questions.md#q-026).
- **Restrições, pendências e observações** — Suspender as funções exclusivamente acústicas. Critérios de retenção e ensaios ambientais permanecem em aberto.
