# Comparativo BOM V4 × BOM V5 candidata

V4 usa o cenário B histórico, V5 usa produção C. Preços básicos não incluem frete. Itens alternativos da V5 não entram no orçamento principal. Os 73 registros da V4 são rastreados por ID. Uma relação de origem indica função ou família correspondente, não equivalência de SKU. A notação zero em alternativa significa exclusão do cenário, não necessidade física zero.

## Efeitos econômicos separados

| Efeito | Cálculo e alcance |
| --- | --- |
| Quantidade/realocação | Nas 27 linhas emparelhadas de mesmo ID e família controlada com preço dos dois lados, R$ 3.262,16 históricos de partida. Mudança de quantidade ao preço antigo: R$ -101,64. |
| Atualização de preços | Nas mesmas linhas, somar quantidade C × (preço atual − histórico): R$ -1,86. São comparações de família quando o lote físico é desconhecido. |
| Substituição | A15, A21, A02, P05-03 com preço atual e referência anterior, na mesma quantidade C: cesta histórica R$ 1.500,76, cesta candidata R$ 1.935,18. Diferença inclui mudança de SKU e de época, portanto não é inflação isolada. Driver P01 e proteção A19 ainda sem valor fechado. |
| Novas inclusões | Linhas adicionadas com preço e escopo C somam R$ 178,78. Cabo CA, painel, interfaces, proteções e demais faltantes ficam fora do subtotal até definir variante ou confirmar pacote. |
| Remoção explícita | INMP441: 2 × R$ 35,90 históricos = R$ 71,80. Linha permanece na V4 e no mapa abaixo. |
| Escopos fora da comparação | Reserva, ferramentas, opcional de chuva, funções integradas e kits didáticos são tratados em suas rubricas. Estoque de ferramentas e quantidade de cabo por trajeto impedem fechar a diferença global. |

## Rastreamento por ID V4

| ID V4 | Item | Qtd. V4 | R$ total V4 | Disposição e IDs V5 | Qtd. C | R$ total C com preço |
| --- | --- | ---: | ---: | --- | --- | --- |
| A01 | Protoboard 830 pontos | 10 | 90,50 | A01 REALOCADO | 0 | — |
| A02 | Placa de fenolite ilhada perfurada 5 × 7 cm | 10 | 39,90 | A02 SUBSTITUIDO | 10 | 37,00 |
| A03 | Cabos jumper Macho-Macho 20 cm (pacote com 10 un.) | 20 | 35,00 | V5-BANC-KIT REALOCADO | 0 | — |
| A04 | Cabos jumper Macho-Fêmea 20 cm (pacote com 10 un.) | 20 | 11,00 | V5-BANC-KIT REALOCADO | 0 | — |
| A05 | Cabos jumper Fêmea-Fêmea 20 cm (pacote com 10 un.) | 20 | 54,80 | V5-BANC-KIT REALOCADO | 0 | — |
| A06 | Resistor 330 Ω 1/4 W 5% | 60 | 5,40 | A06 QUANTIDADE_ALTERADA | 40 | 3,60 |
| A07 | Resistor de 1 kΩ | 50 | 4,50 | P03-02 MANTIDO | 10 | — |
| A08 | Resistor 4,7 kΩ 1/4 W 5% | 20 | 1,80 | A08 MANTIDO | 20 | 1,80 |
| A09 | Resistor 10 kΩ 1/4 W 5% | 40 | 3,60 | A09 REALOCADO | 2 | — |
| A10 | Capacitor cerâmico 100 nF 50 V | 30 | 5,40 | A10 MANTIDO | 30 | 5,40 |
| A11 | Capacitor eletrolítico 100 µF 25 V | 20 | 5,60 | A11 MANTIDO | 20 | 5,60 |
| A12 | Diodo retificador 1N4007 | 20 | 4,00 | P01-03 REALOCADO | 2 | 0,40 |
| A13 | Transistor NPN BC337 | 20 | 6,00 | V5-P01-DRV SUBSTITUIDO | 2 | — |
| A14 | Conector Borne KRE 3 vias | 30 | 68,40 | A14 MANTIDO, V5-IF ADICIONADO, V5-P01-CON ADICIONADO | 30 / 10 / 2 | 68,40 / — / — |
| A15 | Fonte de alimentação fechada 5 V DC / 3 A | 10 | 466,30 | A15 SUBSTITUIDO, V5-CA ADICIONADO, V5-REG ADICIONADO | 10 / 10 / 2 | 1246,50 / — / — |
| A16 | Conector adaptador Jack DC P4 fêmea com borne | 10 | 37,00 | A16 MANTIDO | 10 | 37,00 |
| A17 | Cabo USB-A para USB-C 1 m com transmissão de dados | 10 | 48,70 | A17 QUANTIDADE_ALTERADA | 2 | 22,60 |
| A18 | Interruptor geral mini chave gangorra KCD11 | 10 | 12,60 | A18 SUBSTITUIDO | 10 | — |
| A19 | Proteção de entrada contra sobrecorrente e inversão de polaridade | 10 | 25,00 | V5-PROT SUBSTITUIDO, V5-REG ADICIONADO | 10 / 2 | — / — |
| A21 | Caixa PVC com tampa transparente | 10 | 990,00 | A21 SUBSTITUIDO | 10 | 636,80 |
| A22 | Resistor de 1,5 kΩ para nível lógico | 10 | 0,70 | P03-02 MANTIDO | 10 | — |
| A23 | Fiação interna e isolamento da central | 10 | — | A23 MANTIDO | 10 | — |
| G-RTC | RTC DS3231 com bateria | 10 | 229,90 | G-RTC MANTIDO | 10 | 229,90 |
| G-SD | Cartão microSDHC 8 GB com adaptador SD | 10 | 350,00 | G-SD MANTIDO | 10 | 350,00 |
| M01 | ESP32-S3 DevKit N16R8 | 10 | 943,00 | M01 MANTIDO | 10 | 943,00 |
| M02 | Módulo azul DHT11 de temperatura e umidade | 10 | 71,20 | V5-P02-TH SUBSTITUIDO, V5-P05-TH REALOCADO, V5-P02-ALT SUBSTITUIDO (alternativa) | 2 / 2 / 0 | 170,82 / 20,72 / — |
| M03 | Sensor de distância ultrassônico | 10 | 93,10 | V5-BANC-KIT REALOCADO | 0 | — |
| M04 | Sensor de luminosidade (fotoresistor LDR) | 10 | 4,70 | M04 REALOCADO | 2 | 1,00 |
| M05 | Sensor de umidade do solo capacitivo | 10 | 67,90 | M05 REALOCADO | 2 | 15,80 |
| M06 | Módulo relé eletromecânico 1 canal para cargas SELV de baixa tensão | 10 | 55,00 | V5-P01-DRV SUBSTITUIDO | 2 | — |
| M07 | Sensor de toque capacitivo | 10 | 22,80 | V5-BANC-KIT REALOCADO | 0 | — |
| M08 | Comunicação Bluetooth integrada ao ESP32 | 10 | 0,00 | INTEGRADO a M01. Não é peça separada nem custo extra | — | — |
| M09 | LED RGB 5 mm cátodo comum | 10 | 5,60 | M09 MANTIDO | 10 | 12,00 |
| M10 | Buzzer ativo 3 V | 10 | 23,70 | V5-BANC-KIT REALOCADO | 0 | — |
| M11 | LED indicador de estado de 5 mm | 30 | 4,20 | M11 QUANTIDADE_ALTERADA | 10 | 2,00 |
| M12 | Botões físicos tácteis de segurança, pareamento e recuperação | 20 | 4,00 | M12 MANTIDO | 20 | 7,60 |
| M15 | TFT ST7735 colorido 1,8 pol. com leitor SD integrado | 10 | 499,00 | M15 MANTIDO | 10 | 499,00 |
| P01-01 | Válvula solenoide de água NF | 2 | 103,18 | P01-01 MANTIDO | 2 | 113,48 |
| P01-02 | Fonte de irrigação fechada 12 V DC / 2 A | 2 | 76,78 | P01-02 MANTIDO | 2 | 76,78 |
| P01-03 | Diodo de supressão da bobina | 2 | 0,40 | P01-03 REALOCADO | 2 | 0,40 |
| P02-01 | Microfone MEMS digital | 2 | 71,80 | REMOVIDO. ADR-005 veda captação | — | — |
| P02-02 | Sensor de iluminância | 2 | 25,80 | P02-02 MANTIDO | 2 | 24,50 |
| P03-01 | Ultrassônico com sonda impermeável | 10 | 549,00 | P03-01 MANTIDO, V5-RP03 ADICIONADO, V5-P03-ALT SUBSTITUIDO (alternativa) | 10 / 0 / 0 | 549,00 / — / — |
| P03-02 | Proteção elétrica e adequação de nível | 10 | — | P03-02 MANTIDO | 10 | — |
| P03-03 | Conector elétrico | 10 | — | P03-03 MANTIDO, V5-P03-RGBC ADICIONADO | 10 / 10 | 98,90 / — |
| P03-04 | Cabeamento elétrico | 10 | — | P03-04 MANTIDO | 10 | — |
| P03-05 | LED RGB adicional | 10 | 5,60 | P03-05 MANTIDO | 10 | 12,00 |
| P03-06 | Resistor do LED RGB adicional | 30 | 2,70 | P03-06 MANTIDO | 30 | 2,70 |
| P04-01 | Sensor de temperatura, umidade e pressão | 2 | 160,00 | P04-01 MANTIDO | 2 | 117,00 |
| P04-02 | Sensor analógico de nível de água | 2 | 13,80 | P04-02 MANTIDO, V5-P04-ALT SUBSTITUIDO (alternativa) | 2 / 0 | 13,80 / — |
| P05-01 | Sonda encapsulada de temperatura | 4 | 44,12 | P05-01 MANTIDO, V5-RP05 ADICIONADO | 4 / 0 | 44,12 / — |
| P05-02 | Resistor de pull-up para barramento | 2 | 0,18 | P05-02 MANTIDO | 2 | 0,18 |
| P05-03 | Conector das sondas | 2 | 4,56 | P05-03 SUBSTITUIDO, V5-P05-CH ADICIONADO | 2 / 2 | 14,88 / — |
| A20 | Conjunto de espaçadores e parafusos M3 em nylon | 1 | 9,50 | V5-FIX ADICIONADO | 10 | — |
| M14A | Módulo driver MOSFET logic-level PWM para expansão DC | 1 | 12,90 | V5-P01-DRV SUBSTITUIDO | 2 | — |
| M14B | Driver ponte H dupla de baixa tensão para expansão reversível | 1 | 7,50 | OPCIONAL FORA DOS CENÁRIOS. Sem função obrigatória e limite de alimentação incompatível com o ramo nominal de 12 V | — | — |
| M14C | Conversor de nível lógico bidirecional 4 canais 3,3 V <-> 5 V | 1 | 4,90 | P03-02 MANTIDO | 10 | — |
| P04-03 | Sensor opcional de presença de chuva | 2 | 18,90 | P04-03 MANTIDO (alternativa) | 0 | — |
| R01 | Microcontrolador ESP32-S3 DevKitC-1 N16R8 sobressalente | 2 | 188,60 | R01 QUANTIDADE_ALTERADA | 0 | — |
| R02 | Sensor de umidade do solo capacitivo sobressalente | 4 | 27,16 | RESERVA NÃO PREVISTA. Reavaliar desgaste de M05 no piloto | — | — |
| R03 | Módulo sensor DHT11 sobressalente | 3 | 21,36 | RESERVA NÃO PREVISTA. Confirmar sensor ambiental selecionado | — | — |
| R04 | Sensor ultrassônico HC-SR04 sobressalente | 3 | 27,93 | V5-BANC-KIT REALOCADO | 0 | — |
| R05 | Módulo relé 5 V 1 canal sobressalente | 3 | 16,50 | RESERVA NÃO PREVISTA. Driver ainda bloqueado | — | — |
| R06 | Sensor de toque capacitivo TTP223B sobressalente | 3 | 6,84 | V5-BANC-KIT REALOCADO | 0 | — |
| R07 | Fonte 5 V DC / 3 A sobressalente | 2 | 93,26 | R07 SUBSTITUIDO | 0 | — |
| C02 | Insumos de soldagem de bancada | 1 | 55,00 | C02 MANTIDO | 0 | — |
| C03 | Verniz acrílico / resina epóxi para vedação dos sensores capacitivos de solo | 1 | 28,00 | AGUARDA ENSAIO DE VEDAÇÃO. Qualificar sensor e revestimento antes de incluir | — | — |
| C04 | Etiquetas duráveis de identificação das centrais (ID BLE, PIN e mapa de bornes) | 10 | 3,10 | C04 MANTIDO | 10 | — |
| F01 | Multímetro digital de bancada/portátil | 2 | 220,00 | F01 QUANTIDADE_ALTERADA | 0 | — |
| F02 | Estação ou ferro de solda com suporte e limpeza | 2 | 280,00 | F02 MANTIDO | 0 | — |
| F03 | Fonte de alimentação de bancada ajustável com limitação de corrente | 1 | 240,00 | F03 MANTIDO | 0 | — |
| F04 | Kit de ferramentas manuais de bancada | 2 | 170,00 | F04 MANTIDO | 0 | — |
| F05 | Conjunto de EPIs e proteção de bancada | 1 | 70,00 | F05 MANTIDO | 0 | — |

Linhas V5 com múltiplas origens aparecem em mais de uma relação. Some somente o [CSV canônico](BOM_V5_CANDIDATA.csv) para obter custos. [Cenários e limites](CENARIOS_AQUISICAO_V5.md)
