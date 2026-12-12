# Alterações candidatas · GATE-004A

A BOM V4, V5 candidata, V5 REV1 e BOM mecânica continuam como histórico. A coluna de quantidade refere-se ao perfil indicado. Passivos distribuídos (desacoplamento, divisores, filtros, resistores por LED e terminais) devem ser contados por referência a partir da folha correspondente, com nova conferência eletrônica antes de comprar. Cada nova função entra uma vez.

| ID/referência | Proposta | Quantidade de trabalho | Relação anterior | Preço e condição |
|---|---|---|---|---|
| F01 | Fusível Eaton T 2 A DC + suporte coberto | 1 por central | Novo | Ruptura DC e curva; preço nacional pendente |
| U00 | TPS259474L em portador montado; TI TPS25947EVM CH4 como referência | 1 no piloto, confirmar módulo de lote | Detalha V5-PROT | EVM US$ 140; preços e encaixe do portador pendentes |
| RPP | P-MOSFET DMP3010LK3 em portador e zener/100 kΩ | 1 por unidade se aprovado | Contingência | Fusível e fonte com proteção validada; preço pendente |
| U02 | Pololu #2857 ou #2830 após ensaio | 1 por central proposta | Detalha V5-REG | Preço BRL e disponibilidade pendentes |
| U03/U04/U05/U06/Q03 | LVC244A, LVC1G125, TCA9517A, supervisor e 2N3904 | 1 de cada por central | Novo | Portadores/qualificação, custo BRL pendente |
| X02/X03/X04/X00 | Chicotes TFT/SD, RTC, UI e jack de painel | 1 de cada por central | Detalha conectores | Confirmar SK3870 e preço dos kits |
| P01-AUX | Q11 2N3904, opto LTV-817B, Q12 STP55NF06L, D11 SS54, F11, S11 e passivos | 1 conjunto por P01 | Substitui/detalha driver | Custo pendente. Identificar supressor e estratificar saída 12 V contra X00. |
| X11–X14 | Conectores P01 e retenção de saída P4 12 V | 1 de cada por P01 | Detalha V5-P01-CON | X13 bloqueado até interface não intercambiável. |
| X21/S09 | Chicote I²C de 4 vias e suporte ventilado | 1 conjunto por P02; 2 se separado | Detalha V5-P02-LIG | Medidas e preço do chicote |
| P03-LOG | U31 HCT238, U32 HC4051, U33 LVC14A, U34 LVC1G17, U37 LVC244A | 1 de cada por P03 | Detalha seleção | Preço, portador, timers e níveis |
| P03-SAFE | U35 PCA9685, U36 LVC1G123, U38, U39 e Q36 | 1 conjunto por P03 | Preserva PWM, adiciona gate | Preço e janela de timeout |
| P03-DRIVE | AO3401A + 2N3904 e passivos série/pulls | 20 células por P03: 15 RGB e 5 Trigger | Detalha acionamento | Preço kits/placa auxiliar e ensaios |
| P03-RAM | F31–35, Micro-Fit e cabo 8 vias | 5 proteções + 5 pares + 5 cabos por P03 | Refina alternativas | Dimensão/metro, preço, montagem e seletividade |
| P03-LED-R | Resistores 510/360/360 Ω | 5/5/5 por P03 | Substitui ponto de partida 330 Ω | Confirmar correntes do lote antes de compra |
| P04-ADC | TPS22918 e divisores/condicionamento, X41–43 | 1 conjunto por P04 | Detalha sensor | SKU T1592 e preço |
| P05-CHI | Duas sondas em X51/X52 e DHT11 X53 | 2 + 1 por P05 | Detalha chicote | Referência JWPF e conta de níveis |
| MEC | S000055, 221-505, S01…S10, fixadores e PETG | Por central e perfil | Detalha sem duplicar a BOM mecânica | M2/M2,5, portadores, material, disponibilidade e fatiamento pendentes |
| PASS | M12/M16/M20 e tampões | 30 ativos + 3 reserva na premissa específica | Manter V5-CABLE-GLAND | Complementos dos abrigos P03 em separado; confirmar capa e caixas |

**Fora da configuração-base**: os conectores RGB e ultrassom separados do P03 são contingência ao chicote de oito vias. O IRLML6344 da REV1 permanece histórico, com proposta de STP55NF06L no P01. Supressor 1N4007 vira SS54 candidato após qualificar o fechamento. Tampões dependem da furação. Nenhuma função de proteção foi retirada.

**Cordão 12 V.** O SKU PS11 anterior é anunciado com plugue **P4 5,5 × 2,1 mm**, que pode entrar no X00 de 5 V. Um adaptador removível não resolve por si. Exigir fonte fechada com saída de 12 V exclusiva ou retenção cativa do plug P4 no conjunto isolado, inacessível como plugue avulso, e saída chaveada X13. A proposta fica **BLOCKED** até confirmar a mitigação, queda de tensão, polaridade, manutenção e identificação.

### Cobertura das linhas V5 REV1

| ID REV1 | Componente registrado | Uso, exclusão ou referência GATE-004 |
|---|---|---|
| M01 | Placa ESP32-S3 N16R8 | U01 · folha 02 |
| M15 | Display 1,8 pol. com leitor integrado | T01/X02 · folha 03 |
| G-RTC | RTC com suporte de bateria | RTC01/BT01 · folha 04 |
| G-SD | Armazenamento microSDHC | Slot T01 · folha 03 |
| M09 | LED RGB local | LED01/X04 · folha 04 |
| M11 | LED independente de falha | LED02/X04 · folha 04 |
| M12 | Botões de parada/recuperação | SW01/02 · folha 04 |
| A06 | Resistores dos indicadores da base | LED01/02 · revisar 680/390 Ω · folha 04 |
| A08 | Pull-up auxiliar para interfaces | RP05A/B · folha 04 |
| A10 | Desacoplamento local | 100 nF de bypass local · folhas 03/04/07 |
| A11 | Reserva local | Bulk condicionado em T01/TB03 · folhas 03/07 |
| A15 | Fonte principal fechada | PS01 · folha 01 |
| V5-CA | Cabo de entrada CA da fonte | Alternativa PS01 Mean Well exige cabo CA externo conforme modelo; fora do circuito interno |
| V5-PROT | Proteção coordenada da base | F01/U00 · folha 01 |
| A18 | Seccionamento da entrada DC | S01 · folha 01 |
| A16 | Entrada DC da central | X00 · folha 01 |
| A14 | Bornes internos | Bornes TB01–03, cota e quantidade dependem do ensaio · folhas 01/07 |
| A21 | Gabinete de tampa transparente | Gabinete 1399780 · gabarito e S02 |
| A02 | Placa auxiliar de proteção ou drivers | Placa auxiliar/isolações · base e montagem |
| V5-FIX | Fixação e isolamento internos | S01–S10 e fixadores, matriz anterior e requisitos 004 |
| A23 | Chicote interno e isolamento | Tabela master de chicotes |
| V5-IF | Interface externa polarizada da base | X00…X53 · folha 10 |
| V5-REG | Regulador dedicado 3,3 V | U02 · folha 01 |
| C04 | Identificação da central | Etiquetas e nomenclatura em PADRAO_CORES |
| A17 | Cabo de dados USB | USB01 · folha 02 |
| M05 | Sensor capacitivo de solo | SOLO01/X11 · folha 05 |
| P01-01 | Válvula NF 12 V | V11/X14 · folha 05 |
| P01-02 | Fonte fechada da válvula | PS11/X13 · folha 05; adaptar a saída P4 sem possibilidade de troca |
| V5-P01-DRV | Driver de válvula | U11/Q11/Q12 · folha 05; trocar candidato IRLML6344 |
| P01-03 | Supressor da bobina | D11 SS54 candidato na folha 05; 1N4007 sai da configuração-base |
| V5-P01-CON | Conectores e cabo da válvula | X11–X14 · folha 05 |
| V5-P02-TH | Temperatura e umidade | AHT20 · folha 06 |
| P02-02 | Iluminância em lux | BH1750 · folha 06 |
| V5-P02-LIG | Interligação dos sensores de sala | X21/SB21 · folha 06 |
| P03-01 | Sonda ultrassônica para lixeira | US31–35 · folha 07 |
| P03-02 | Proteção e condicionamento por ramal | F31–35/U33/U34 · folha 07 |
| P03-03 | Conector polarizado de sinais por ramal | X31–35 · folha 07; candidato Micro-Fit de oito vias |
| V5-P03-RGBC | Conector do RGB por ramal | Integrado em X31–35 no chicote único; item separado só na contingência |
| P03-04 | Cabeamento dos pontos | X31–35, oito vias por ramal · folha 07 |
| P03-05 | Indicador RGB individual | LED31–35 · folha 07 |
| P03-06 | Resistores dos RGB P03 | 510/360 Ω começando no piloto · folha 07 |
| V5-P03-PWM | Expansão PWM central | U35 PCA9685 · folha 07 |
| V5-P03-SEL | Seleção de canal Echo | U31/U32/U37 · folha 07, 74HC4051 após adaptação |
| V5-P03-DRV | Driver dos 15 canais e disparo/seleção | QT3x e QR/QG/QB, U36/U38/U39 · folha 07 |
| V5-P03-PASS | Prensa-cabos dos abrigos periféricos P03 | Entradas dos abrigos P03, distintas do gabinete · gabarito |
| V5-P03-ABR | Proteção ambiental da placa do kit | S10 e junções dos ramais · mecânica |
| P04-01 | Temperatura, UR e pressão | BM41/X41 · folha 08 |
| P04-02 | Nível de água 0–100% | NR41/X42 · folha 08 |
| M04 | Luminosidade relativa | LDR41/X43 · folha 08 |
| A09 | Resistor divisor do LDR | R43/R44/C42 · folha 08 |
| V5-P04-AMB | Conexão e proteção ambiental | Abrigo ventilado e interfaces folha 08; S10 |
| P05-01 | Sondas de temperatura | DS51/DS52 · folha 09 |
| P05-02 | Pull-up 1-Wire | PU 4,7 kΩ · folha 09 |
| P05-03 | Conector polarizado das sondas, lado protegido | X51/X52 · folha 09 |
| V5-P05-CH | Ramificação, cabo e proteção das sondas | Chicote e conectores · folha 09 |
| V5-P05-TH | Sensor ambiental comparativo | DHT51/X53 · folha 09 |
| A01 | Protoboard de validação compartilhada | Recurso de prototipagem fora da montagem permanente |
| V5-BANC-KIT | Kit compartilhado de aula e prototipagem | Inventário pedagógico, fora da central |
| R01 | Placa reserva | Peça de reposição, mesma referência de função quando instalada |
| R07 | Fonte reserva | Peça de reposição, mesma referência de função quando instalada |
| V5-RP03 | Sonda P03 reserva | Peça de reposição, mesma referência de função quando instalada |
| V5-RP05 | Sonda P05 reserva | Peça de reposição, mesma referência de função quando instalada |
| C02 | Consumíveis de soldagem | Consumível, não componente de circuito |
| F01 | Multímetro | Ferramenta ou EPI de bancada, fora do circuito |
| F02 | Estação de solda | Ferramenta ou EPI de bancada, fora do circuito |
| F03 | Fonte de bancada | Ferramenta ou EPI de bancada, fora do circuito |
| F04 | Ferramentas manuais | Ferramenta ou EPI de bancada, fora do circuito |
| F05 | EPI e proteção de bancada | Ferramenta ou EPI de bancada, fora do circuito |
| V5-P02-ALT | Sensor de temperatura e umidade, contingência | Alternativa ou opcional REV1, fora do circuito-base; consultar trilha de origem antes de incorporar. |
| V5-P03-ALT | Ultrassônico alternativo | Alternativa ou opcional REV1, fora do circuito-base; consultar trilha de origem antes de incorporar. |
| P04-03 | Indicador opcional de presença de chuva | Alternativa ou opcional REV1, fora do circuito-base; consultar trilha de origem antes de incorporar. |
| V5-P04-ALT | Sonda de nível contínuo alternativa | Alternativa ou opcional REV1, fora do circuito-base; consultar trilha de origem antes de incorporar. |
| A15-ALT | Fonte principal alternativa | PS01 Mean Well, alternativa de fonte externa · folha 01 |
| V5-P02-SHT-ALT | Temperatura e umidade — alternativa | Alternativa ou opcional REV1, fora do circuito-base; consultar trilha de origem antes de incorporar. |
| V5-ESP-EXP | Placa de expansão ESP32-S3 | EX01 · folha 02 |
| V5-POWER-DIST | Bloco de distribuição 5 V/GND | W01/W02 · folha 01 |
| V5-CABLE-GLAND | Prensa-cabos das centrais | 30 ativas no cenário tratado; gabarito |
| V5-CABLE-GLAND-R | Reserva de prensa-cabos das centrais | Três reservas no cenário; sem ligação própria |
| V5-CABLE-PLUG | Tampão de posições ociosas | Apenas em posições ociosas; gabarito |
| V5-P4-BANC | Adaptador P4 para uso exclusivo de bancada | Acessório de bancada, não é X00 |

Mecânica: 20 linhas da [BOM mecânica anterior](BOM_MECANICA_CANDIDATA.md) mantêm classificação de consumíveis, alternativas, itens orçados e funções do mesmo suporte. [Otimização e custos](../mechanical/OTIMIZACAO_FIXADORES.md) · [Mapas e esquemas](../schematics/README.md)
