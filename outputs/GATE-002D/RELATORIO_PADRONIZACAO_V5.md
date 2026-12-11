# GATE-002D · Padronização das centrais

**PASS documental.** Precheck em 11/12/2026, com os dois repositórios em main e limpos. O escopo de aceite abrange a padronização conceitual da central e a revisão candidata. A proteção elétrica definitiva, a seleção comercial, o gabarito físico e o grau de proteção do conjunto exigem trabalhos posteriores.

## Escopo aprovado e resultados

| Diretrizes | ADR | Evidência |
| --- | --- | --- |
| D01 · híbrida | ADR-016 | [Arquitetura](../../hardware/architecture/CENTRAL_CONCEITUAL.md) |
| D02–D03 · Steck e expansão | ADR-022–023 | [Gabarito](../../hardware/analysis/GABARITO_DIMENSIONAL_PRELIMINAR.md), [expansão](../../hardware/analysis/ANALISE_EXPANSAO_ESP32.md) |
| D04–D08 · fonte, distribuição, P4, interruptor e proteção | ADR-024–028 | [Fontes e proteção](../../hardware/analysis/COMPARATIVO_FONTES.md), [P4](../../hardware/analysis/ANALISE_CONECTOR_P4_PAINEL.md), [interruptor](../../hardware/analysis/ANALISE_INTERRUPTOR_DC.md) |
| D09–D10 · AHT20 e PCA9685 | ADR-029–030 | [Central](../../hardware/architecture/CENTRAL_CONCEITUAL.md), [P03](../../hardware/architecture/P03_CONCEITUAL.md) |
| D11–D12 · manutenção e vedação mecânica | ADR-031–032 | [Layout](../../hardware/architecture/LAYOUT_MECANICO_CONCEITUAL.svg), [vedação](../../hardware/analysis/ANALISE_PASSAGEM_E_VEDACAO.md), [corte](../../hardware/architecture/PRENSA_CABO_CONCEITUAL.svg) |

O [registro de decisões](../../docs/decisions.md) mantém diretrizes distintas de aprovação de SKU. A [REV1](../../hardware/bom/BOM_V5_REV1.md) contém 80 linhas e deriva das 72 da candidata preservada. Produção mantém dez centrais e duas equipes por perfil. P03 usa cinco lixeiras cabeadas por equipe e separa os furos das centrais dos furos dos abrigos. P02 mantém a restrição de áudio. O comparativo financeiro reúne preços históricos e reconsultados com indicação de origem, incluindo R$ 378,37 de A, R$ 1.080,77 de B, R$ 5.150,10 de C e R$ 6.498,81 de D. São subtotais conhecidos e sujeitos à engenharia e a cotações. [Cenários e omissões](../../hardware/bom/CENARIOS_AQUISICAO_V5_REV1.md) · [Cotações](../../hardware/bom/COTACOES_V5_REV1.csv)

A hipótese-base é a furação por perfil com P03 combinado, 30 posições ativas em centrais e três reservas. Na universal de cinco posições seriam 20 tampões instalados. A escolha depende de medição de cabos, conectores, parede, espaçamento, folga interna e critério de proteção ambiental. A classificação IP68 do prensa-cabo tem alcance de componente. [Matriz](../../hardware/analysis/MATRIZ_CABOS_PRENSA_CABOS.md) · [Proteção ambiental](../../hardware/analysis/ANALISE_PROTECAO_AMBIENTAL.md)

## Verificação e handoff

Método documental: comparação de tabelas com CSV, vínculos de cotações, cálculo com centavos, IDs, SVG, referências locais, hashes do acervo e status Git nos dois repositórios. Gabarito e diagramas são conceituais. Os ensaios pendentes incluem fonte/USB, queda e ripple, retenção e temperatura de P4/interruptor, coordenação da proteção, cabo e I²C, PWM e Echo, encaixe, tração, junta, exposição a água desenergizada e térmica. Os critérios de teste físico serão detalhados após a arquitetura.

O [RUN-006](../../docs/run_log.md#run-006--gate-002d) registra a execução. Q-043 a Q-049 detalham as [pendências](../../docs/open_questions.md). A próxima etapa autorizável é GATE-003, arquitetura elétrica e dimensionamento. A BOM executiva está prevista para GATE-004A e o lote depende da homologação do piloto.
