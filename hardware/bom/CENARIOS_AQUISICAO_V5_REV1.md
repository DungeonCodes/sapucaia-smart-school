# Cenários de aquisição REV1

Valores documentais em reais. Preços reconsultados em 11/12/2026 e preços-base herdados do GATE-002C estão identificados por linha na [BOM](BOM_V5_REV1.csv) e nas [cotações](COTACOES_V5_REV1.csv). Frete, estoque de lote e itens sem cotação permanecem em aberto. As somas incluem itens condicionais com preço e excluem alternativas sem quantidade, ferramentas já inventariadas e itens de preço desconhecido.

| Cenário | V5 anterior | REV1 conhecida | Candidatos com preço | Condicionais com preço | Linhas sem preço | Linhas bloqueadas |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| A · central piloto | 419,86 | 378,37 | 13,60 | 364,77 | 9 | 4 |
| B · piloto completo | 1.147,29 | 1.080,77 | 25,85 | 1.054,92 | 20 | 13 |
| C · dez centrais e periféricos | 5.563,06 | 5.150,10 | 70,10 | 5.080,00 | 19 | 13 |
| D · produção, reservas e bancada | 6.976,16 | 6.498,81 | 70,10 | 6.428,71 | 23 | 14 |

- **Central comum** — R$ 378,37 conhecidos antes das passagens específicas, com 8 linhas sem preço. A acrescenta o ferramental ou material de piloto já previsto na candidata quando ativo.
- **B** — Uma central, um conjunto P01 a P05 e cinco lixeiras. As cinco entradas de referência são reutilizadas na validação dos perfis em sequência. Execução simultânea exigiria outra configuração. Subtotais conhecidos por perfil antes das entradas da central: P01 R$ 103,23, P02 R$ 59,63, P03 R$ 420,69, P04 R$ 65,90, P05 R$ 39,95.
- **C** — Dez centrais, duas equipes por perfil e dez lixeiras. Pressupõe furação específica e cinco chicotes combinados por equipe P03. O piloto aproveitável integra as dez unidades.
- **D** — Reservas conhecidas de R$ 220,49, ferramentas conhecidas de R$ 1.128,22 e total sem ferramentas de R$ 5.370,59. Inventariar a escola antes de fechar o custo de bancada.
- **V4** — R$ 5.348,22 históricos no recorte obrigatório, com quatro linhas sem preço. O escopo e as condições de oferta diferem. A redução conhecida em C de R$ 412,96 ante a V5 anterior é parcial. Inclui fonte −R$ 721,90, AHT20 −R$ 76,06, entrada P4 antiga −R$ 37,00, placa principal antiga tornada contingencial −R$ 68,40, expansão +R$ 299,00, distribuição +R$ 113,40 e entradas centrais +R$ 78,00. O novo P4, o interruptor e a proteção ainda precisam de preço. A reserva de fonte passa a espelhar a candidata principal em D.
- **Furação e vedação** — No modelo específico combinado, 30 entradas centrais custam R$ 78,00 e três reservas custam R$ 7,80 ao preço-modelo M12. O universal combinado acrescenta 20 tampões de preço pendente. O específico segregado tem 40 entradas e quatro reservas, R$ 114,40 se todas aceitassem o mesmo M12. O cálculo de 55 × R$ 2,60 = R$ 143,00 é uma sensibilidade de orçamento. Posições ociosas exigem obturação apropriada. Abrigos P03 retêm as suas 20 unidades conservadoras de PG7 em C. Consulte a [análise](../analysis/ANALISE_PASSAGEM_E_VEDACAO.md).

## Linhas ativas sem preço em D

- V5-PROT · Proteção coordenada da base · BLOCKED
- A18 · Seccionamento da entrada DC · BLOCKED
- A16 · Entrada DC da central · BLOCKED
- V5-FIX · Fixação e isolamento internos · CONDITIONAL
- A23 · Chicote interno e isolamento · CONDITIONAL
- V5-IF · Interface externa polarizada da base · BLOCKED
- V5-REG · Regulador dedicado 3,3 V · CONDITIONAL
- C04 · Identificação da central · CONDITIONAL
- V5-P01-DRV · Driver de válvula · BLOCKED
- V5-P01-CON · Conectores e cabo da válvula · BLOCKED
- V5-P02-LIG · Interligação dos sensores de sala · CONDITIONAL
- P03-02 · Proteção e condicionamento por ramal · BLOCKED
- V5-P03-RGBC · Conector do RGB por ramal · BLOCKED
- P03-04 · Cabeamento dos pontos · BLOCKED
- V5-P03-DRV · Driver dos 15 canais e disparo/seleção · BLOCKED
- V5-P03-ABR · Proteção ambiental da placa do kit · BLOCKED
- A09 · Resistor divisor do LDR · CONDITIONAL
- V5-P04-AMB · Conexão e proteção ambiental · BLOCKED
- V5-P05-CH · Ramificação, cabo e proteção das sondas · BLOCKED
- V5-BANC-KIT · Kit compartilhado de aula e prototipagem · BLOCKED
- C02 · Consumíveis de soldagem · CONDITIONAL
- F04 · Ferramentas manuais · CONDITIONAL
- F05 · EPI e proteção de bancada · CONDITIONAL

## Linhas ativas bloqueadas em D

- V5-PROT · Proteção coordenada da base · Dimensionar proteção inversão/sobrecorrente/curto e transientes. Definir coordenação e ordenação com chave no GATE-003.
- A18 · Seccionamento da entrada DC · Confirmar corrente DC da variante, inrush, resistência de contato, junta e recorte.
- A16 · Entrada DC da central · Medir plug e parede, garantir fixação por porca, corrente DC mínima 3 A, proteção dos terminais e vedação.
- V5-IF · Interface externa polarizada da base · Especificar interfaces removíveis, dimensões, vedação e corrente.
- V5-P01-DRV · Driver de válvula · Qualificar RDS(on), térmica e estado de falha do conjunto
- V5-P01-CON · Conectores e cabo da válvula · Bitola, comprimento, intertravamento e proteção do ramo
- P03-02 · Proteção e condicionamento por ramal · Definir topologia e medir Echo, corrente e falha por ramal
- V5-P03-RGBC · Conector do RGB por ramal · Porta, corrente total, proteção e incompatibilidade física com conector do sensor
- P03-04 · Cabeamento dos pontos · Levantamento de metros, vias, bitola, queda e integridade
- V5-P03-DRV · Driver dos 15 canais e disparo/seleção · Determinar queda e corrente no cabo, níveis e estado seguro no boot
- V5-P03-ABR · Proteção ambiental da placa do kit · Definir material, condensação e vedação
- V5-P04-AMB · Conexão e proteção ambiental · Medir condensação, calor, UV e comprimento
- V5-P05-CH · Ramificação, cabo e proteção das sondas · Levantar comprimentos, proteção e vedação
- V5-BANC-KIT · Kit compartilhado de aula e prototipagem · Gestor confirmar recursos e estoque para preservar atividades
