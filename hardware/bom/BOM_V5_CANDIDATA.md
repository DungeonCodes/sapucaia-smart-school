# BOM V5 candidata — arquitetura C

**Status de projeto — PROPOSED.** O [CSV canônico](BOM_V5_CANDIDATA.csv) usa UTF-8 e ponto e vírgula. Preços em reais sem frete, consultados em 11/12/2026 na condição registrada em [cotações](COTACOES_V5.csv). A tabela projeta a mesma seleção e os mesmos valores. Quantidades A/B/C/D seguem os [cenários](CENARIOS_AQUISICAO_V5.md). Total B/C vazio na fonte corresponde a — aqui. Candidato não é aprovação de compra. Condicionais têm subtotal separado. Alternativas são exclusivas e ficam com quantidades zero. Itens bloqueados não recebem valor presumido.

## Central comum

| ID | Item e modelo | A | B | C | D | R$ un. | R$ B | R$ C | Oferta | Status |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- |
| M01 | Placa ESP32-S3 N16R8 · DevKitC-1 N16R8, lote a confirmar | 1 | 1 | 10 | 10 | 94,30 | 94,30 | 943,00 | [Curto Circuito](https://curtocircuito.com.br/placa-devkitc-1-esp32-s3-n16r8.html) | CONDITIONAL |
| M15 | Display 1,8 pol. com leitor integrado · SK3870 ST7735 128×160 | 1 | 1 | 10 | 10 | 49,90 | 49,90 | 499,00 | [Smart Kits](https://www.smartkits.com.br/display-lcd-tft-1-8-128x160-driver-st7735) | CONDITIONAL |
| G-RTC | RTC com suporte de bateria · DS3231 A2 Robotics | 1 | 1 | 10 | 10 | 22,99 | 22,99 | 229,90 | [A2 Robotics](https://www.a2robotics.com.br/modulo-relogio-ds3231-c-bateria) | CONDITIONAL |
| G-SD | Armazenamento microSDHC · SanDisk SDSDQM-008G-B35A 8 GB | 1 | 1 | 10 | 10 | 35,00 | 35,00 | 350,00 | [Atera](https://www.atera.com.br/produto/sdsdqm-008g/Memory%2BCard%2Bmicro%2BSDHC%2B8GB%2BSandisk%2BSDSDQM-008G-B35A) | CONDITIONAL |
| M09 | LED RGB local · Difuso cátodo comum 5 mm | 1 | 1 | 10 | 10 | 1,20 | 1,20 | 12,00 | [Smart Kits](https://www.smartkits.com.br/led-rgb-difuso-5mm-catodo-comum) | CANDIDATE |
| M11 | LED independente de falha · Difuso vermelho 5 mm | 1 | 1 | 10 | 10 | 0,20 | 0,20 | 2,00 | [Smart Kits](https://www.smartkits.com.br/led-difuso-5mm-vermelho) | CANDIDATE |
| M12 | Botões de parada/recuperação · Táctil 6×6×5 mm | 2 | 2 | 20 | 20 | 0,38 | 0,76 | 7,60 | [MakerHero](https://www.makerhero.com/produto/chave-tactil-push-button-6-x-6-x-5-mm/) | CONDITIONAL |
| A06 | Resistores dos indicadores da base · 330 Ω 1/4 W candidato | 4 | 4 | 40 | 40 | 0,09 | 0,36 | 3,60 | [MakerHero](https://www.makerhero.com/produto/resistor-330%CF%89-1-4w/) | CANDIDATE |
| A08 | Pull-up auxiliar para interfaces · 4,7 kΩ 1/4 W candidato | 2 | 2 | 20 | 20 | 0,09 | 0,18 | 1,80 | [MakerHero](https://www.makerhero.com/produto/resistor-47k%CF%89-1-4w/) | CONDITIONAL |
| A10 | Desacoplamento local · 100 nF 50 V candidato | 3 | 3 | 30 | 30 | 0,18 | 0,54 | 5,40 | [MakerHero](https://www.makerhero.com/produto/capacitor-ceramico-100nf-50v/) | CANDIDATE |
| A11 | Reserva local · 100 µF 25 V candidato | 2 | 2 | 20 | 20 | 0,28 | 0,56 | 5,60 | [Eletrogate](https://www.eletrogate.com/capacitor-eletrolitico-100uf-x-25v) | CONDITIONAL |
| A15 | Fonte principal fechada · Mean Well GST18A05-P1J | 1 | 1 | 10 | 10 | 124,65 | 124,65 | 1246,50 | [Mean Well Brasil/LRI](https://www.meanwellbrasil.com.br/fontes-acdc/adaptadores/fonte-industrial-de-mesa-acdc-de-5v-3a-15w-com-plug-de-2-1mm-nivel-vi) | CONDITIONAL |
| V5-CA | Cabo de entrada CA da fonte · IEC C7 conforme variante e tomada | 1 | 1 | 10 | 10 | — | — | — | — | CONDITIONAL |
| V5-PROT | Proteção coordenada da base · TPS25947 ou arranjo dimensionado com fusível | 1 | 1 | 10 | 10 | — | — | — | [Texas Instruments](https://www.ti.com/product/TPS25947) | BLOCKED |
| A18 | Seccionamento da entrada DC · Chave com capacidade DC documentada | 1 | 1 | 10 | 10 | — | — | — | — | BLOCKED |
| A16 | Entrada DC da central · P4 fêmea com borne | 1 | 1 | 10 | 10 | 3,70 | 3,70 | 37,00 | [RoboCore](https://www.robocore.net/conector/conector-adaptador-p4-femea-borne) | CONDITIONAL |
| A14 | Bornes internos · KRE 3 vias | 3 | 3 | 30 | 30 | 2,28 | 6,84 | 68,40 | [MakerHero](https://www.makerhero.com/produto/conector-borne-kre-3-vias/) | CONDITIONAL |
| A21 | Gabinete de tampa transparente · Steck 234×174×90 mm ref. 1399780 | 1 | 1 | 10 | 10 | 63,68 | 63,68 | 636,80 | [Telhanorte](https://www.telhanorte.com.br/caixa-de-passagem-cega-23-4x17-5cm-14-transparente-steck-1399780/p) | CONDITIONAL |
| A02 | Placa de montagem · Fenolite 7×9 cm, candidata | 1 | 1 | 10 | 10 | 3,70 | 3,70 | 37,00 | [Eletrogate](https://www.eletrogate.com/placa-fenolite-perfurada-7-cm-9-cm) | CONDITIONAL |
| V5-FIX | Fixação, isolamento e soquetes · Suportes isolantes e par de headers/soquetes da DevKit | 1 | 1 | 10 | 10 | — | — | — | — | CONDITIONAL |
| A23 | Chicote interno e isolamento · Terminais, fiação e termo-retrátil dimensionados | 1 | 1 | 10 | 10 | — | — | — | — | CONDITIONAL |
| V5-IF | Interface externa polarizada da base · Conector de painel e alívio de tração por perfil | 1 | 1 | 10 | 10 | — | — | — | — | BLOCKED |
| V5-REG | Regulador dedicado 3,3 V · Pololu D24V22F3 2857 como candidato | 1 | 1 | 2 | 2 | — | — | — | [Pololu](https://www.pololu.com/product/2857) | CONDITIONAL |
| C04 | Identificação da central · Etiqueta durável e mapa de bornes | 1 | 1 | 10 | 10 | — | — | — | — | CONDITIONAL |
| A17 | Cabo de dados USB · USB-C dados 1 m | 1 | 1 | 2 | 2 | 11,30 | 11,30 | 22,60 | [Bit Maker](https://www.bitmaker.com.br/cabo-usb-tipo-c-reforcado-dados-e-carregamento-1-metro) | CANDIDATE |

## P01 — Irrigação

| ID | Item e modelo | A | B | C | D | R$ un. | R$ B | R$ C | Oferta | Status |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- |
| M05 | Sensor capacitivo de solo · Módulo capacitivo Curto Circuito | 0 | 1 | 2 | 2 | 7,90 | 7,90 | 15,80 | [Curto Circuito](https://curtocircuito.com.br/sensor-de-umidade-do-solo-capacitivo.html) | CONDITIONAL |
| P01-01 | Válvula NF 12 V · Usinainfo 4572 90° 3/4 pol. | 0 | 1 | 2 | 2 | 56,74 | 56,74 | 113,48 | [Usinainfo](https://www.usinainfo.com.br/valvulas-solenoides/valvula-solenoide-para-agua-12v-90-nf-34-x-34-4572.html) | CONDITIONAL |
| P01-02 | Fonte fechada da válvula · Unitel 07235 12 V / 2 A P4 | 0 | 1 | 2 | 2 | 38,39 | 38,39 | 76,78 | [Usinainfo](https://www.usinainfo.com.br/fonte-chaveada-usb-e-p4/fonte-de-alimentacao-chaveada-12vdc-2a-plug-p4-55x21mm-3921.html) | CONDITIONAL |
| V5-P01-DRV | Driver de válvula · IRLML6344 ou driver protegido documentado | 0 | 1 | 2 | 2 | — | — | — | [TME Brasil](https://www.tme.com/br/pt/details/irlml6344trpbf/transistores-com-canal-n-smd/infineon-technologies/) | BLOCKED |
| P01-03 | Supressor da bobina · 1N4007 como referência de preço | 0 | 1 | 2 | 2 | 0,20 | 0,20 | 0,40 | [Smart Kits](https://www.smartkits.com.br/diodo-retificador-1n4007) | CONDITIONAL |
| V5-P01-CON | Conectores e cabo da válvula · Conjunto polarizado para ramo 12 V | 0 | 1 | 2 | 2 | — | — | — | — | BLOCKED |

## P02 — Conforto ambiental

| ID | Item e modelo | A | B | C | D | R$ un. | R$ B | R$ C | Oferta | Status |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- |
| V5-P02-TH | Temperatura e umidade · SHT30 MW-SHT30-I2C com sonda IP44 | 0 | 1 | 2 | 2 | 85,41 | 85,41 | 170,82 | [Smart Kits](https://www.smartkits.com.br/sensor-de-temperatura-e-umidade-sht30-ip44) | CONDITIONAL |
| P02-02 | Iluminância em lux · BH1750FVI Lux | 0 | 1 | 2 | 2 | 12,25 | 12,25 | 24,50 | [MakerHero](https://www.makerhero.com/produto/sensor-de-luz-bh1750fvi-lux/) | CANDIDATE |
| V5-P02-LIG | Interligação dos sensores de sala · Aquisição I²C em trecho curto com conector | 0 | 1 | 2 | 2 | — | — | — | — | CONDITIONAL |
| V5-P02-ALT | Sensor de temperatura e umidade, contingência · DHT11 módulo com cabos | 0 | 0 | 0 | 0 | 10,36 | — | — | [Eletrogate](https://www.eletrogate.com/modulo-sensor-de-umidade-e-temperatura-dht11-cabos) | ALTERNATIVE |

## P03 — Resíduos

| ID | Item e modelo | A | B | C | D | R$ un. | R$ B | R$ C | Oferta | Status |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- |
| P03-01 | Sonda ultrassônica para lixeira · JSN-SR04T OEM, revisão pendente | 0 | 5 | 10 | 10 | 54,90 | 274,50 | 549,00 | [Smart Kits](https://www.smartkits.com.br/sensor-ultrassonico-jsn-sr04t) | CONDITIONAL |
| P03-02 | Proteção e condicionamento por ramal · Limitação, proteção, níveis e placa do ponto | 0 | 5 | 10 | 10 | — | — | — | [DigiKey Brasil](https://www.digikey.com.br/pt/products/detail/texas-instruments/SN74LVC2T45DCTR/639457) | BLOCKED |
| P03-03 | Conector polarizado de sinais por ramal · JST-SM 4 vias candidato em área protegida | 0 | 5 | 10 | 10 | 9,89 | 49,45 | 98,90 | [Eletroparts](https://www.eletropartscomponentes.com.br/produto/conector-jst-sm-4-vias-macho-femea/) | CONDITIONAL |
| V5-P03-RGBC | Conector do RGB por ramal · Quatro vias com chaveamento distinto do sinal | 0 | 5 | 10 | 10 | — | — | — | — | BLOCKED |
| P03-04 | Cabeamento dos pontos · Cabo manga 6×24 AWG para estudo de trecho | 0 | 5 | 10 | 10 | — | — | — | [Smart Projects Brasil](https://www.smartprojectsbrasil.com.br/cabo-manga-06-x-24-awg-com-blindagem-metro) | BLOCKED |
| P03-05 | Indicador RGB individual · RGB difuso cátodo comum 5 mm | 0 | 5 | 10 | 10 | 1,20 | 6,00 | 12,00 | [Smart Kits](https://www.smartkits.com.br/led-rgb-difuso-5mm-catodo-comum) | CONDITIONAL |
| P03-06 | Resistores dos RGB P03 · 330 Ω 1/4 W candidato | 0 | 15 | 30 | 30 | 0,09 | 1,35 | 2,70 | [MakerHero](https://www.makerhero.com/produto/resistor-330%CF%89-1-4w/) | CONDITIONAL |
| V5-P03-PWM | Expansão PWM central · PCA9685 16 canais 010-0113 | 0 | 1 | 2 | 2 | 53,19 | 53,19 | 106,38 | [Eletroparts](https://www.eletropartscomponentes.com.br/produto/modulo-driver-servo-pwm16-canais-pca9685/?v=3f53433e0145) | CONDITIONAL |
| V5-P03-SEL | Seleção de canal Echo · 74HC4051 DIP para avaliação | 0 | 1 | 2 | 2 | 3,50 | 3,50 | 7,00 | [Evatron](https://evatron.com.br/produto/74hc4051-dip/) | CONDITIONAL |
| V5-P03-DRV | Driver dos 15 canais e disparo/seleção · Estágio de saídas de LED e roteamento de Trigger | 0 | 1 | 2 | 2 | — | — | — | — | BLOCKED |
| V5-P03-PASS | Passagem e fixação de cabos nos kits · PG7 candidato | 0 | 10 | 20 | 20 | 3,27 | 32,70 | 65,40 | [Proesi](https://www.proesi.com.br/prensa-cabo-pg7-preto) | CONDITIONAL |
| V5-P03-ABR | Proteção ambiental da placa do kit · Abrigo e vedação por lixeira | 0 | 5 | 10 | 10 | — | — | — | — | BLOCKED |
| V5-P03-ALT | Ultrassônico alternativo · JSN-SR04M-2 Usinainfo 4704 | 0 | 0 | 0 | 0 | 98,17 | — | — | [Usinainfo](https://www.usinainfo.com.br/sensor-ultrassonico/sensor-ultrassonico-jsn-sr04m-2-a-prova-d-agua-modulo-para-arduino-4704.html) | ALTERNATIVE |

## P04 — Estação meteorológica

| ID | Item e modelo | A | B | C | D | R$ un. | R$ B | R$ C | Oferta | Status |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- |
| P04-01 | Temperatura, UR e pressão · BME280 3,3 V Circuito Fácil | 0 | 1 | 2 | 2 | 58,50 | 58,50 | 117,00 | [Circuito Fácil](https://www.circuitofacil.com.br/produto/sensor-temperatura-umidade-e-pressao-bme280/) | CONDITIONAL |
| P04-02 | Nível de água 0–100% · T1592 SSR0025 como referência de piloto | 0 | 1 | 2 | 2 | 6,90 | 6,90 | 13,80 | [Curto Circuito](https://curtocircuito.com.br/sensor-de-nivel-de-agua.html) | CONDITIONAL |
| M04 | Luminosidade relativa · LDR 5 mm, GL5528 ou equivalente verificado | 0 | 1 | 2 | 2 | 0,50 | 0,50 | 1,00 | [Smart Kits](https://www.smartkits.com.br/sensor-de-luminosidade-ldr-5mm) | CONDITIONAL |
| A09 | Resistor divisor do LDR · 10 kΩ a confirmar após calibração | 0 | 1 | 2 | 2 | — | — | — | — | CONDITIONAL |
| V5-P04-AMB | Conexão e proteção ambiental · Abrigo ventilado, cabo, conectores e vedação | 0 | 1 | 2 | 2 | — | — | — | — | BLOCKED |
| P04-03 | Indicador opcional de presença de chuva · FC-37 ou equivalente | 0 | 0 | 0 | 0 | 7,50 | — | — | [Eletrogate](https://www.eletrogate.com/modulo-sensor-de-chuva) | ALTERNATIVE |
| V5-P04-ALT | Sonda de nível contínuo alternativa · Sensym STP 14 ou equivalente de faixa curta | 0 | 0 | 0 | 0 | — | — | — | [Sensym](https://sensym.com.br/wp-content/uploads/2026/01/cat_stp_14_rev1-1.pdf) | ALTERNATIVE |

## P05 — Compostagem

| ID | Item e modelo | A | B | C | D | R$ un. | R$ B | R$ C | Oferta | Status |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- |
| P05-01 | Sondas de temperatura · Sonda anunciada DS18B20, 90 cm | 0 | 2 | 4 | 4 | 11,03 | 22,06 | 44,12 | [Usinainfo](https://www.usinainfo.com.br/sensor-de-temperatura/sensor-de-temperatura-ds-18b20-a-prova-d-agua-2645.html) | CONDITIONAL |
| P05-02 | Pull-up 1-Wire · 4,7 kΩ 1/4 W candidato | 0 | 1 | 2 | 2 | 0,09 | 0,09 | 0,18 | [MakerHero](https://www.makerhero.com/produto/resistor-47k%CF%89-1-4w/) | CONDITIONAL |
| P05-03 | Conector polarizado das sondas, lado protegido · Par JST-SM de três vias 9311 | 0 | 1 | 2 | 2 | 7,44 | 7,44 | 14,88 | [Usinainfo](https://www.usinainfo.com.br/conector-jst/kit-cabo-conector-jst-sm-3-pinos-macho-femea-passo-254mm-9311.html) | CONDITIONAL |
| V5-P05-CH | Ramificação, cabo e proteção das sondas · Chicote 1-Wire em trecho curto e proteção de passagem | 0 | 1 | 2 | 2 | — | — | — | — | BLOCKED |
| V5-P05-TH | Sensor ambiental comparativo · DHT11 módulo com cabos | 0 | 1 | 2 | 2 | 10,36 | 10,36 | 20,72 | [Eletrogate](https://www.eletrogate.com/modulo-sensor-de-umidade-e-temperatura-dht11-cabos) | CONDITIONAL |

## Prototipagem

| ID | Item e modelo | A | B | C | D | R$ un. | R$ B | R$ C | Oferta | Status |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- |
| A01 | Protoboard de validação compartilhada · MB-102 830 pontos ou equivalente | 1 | 1 | 0 | 0 | — | — | — | [Eletrogate](https://www.eletrogate.com/protoboard-830-pontos-com-base-metalica) | CONDITIONAL |

## Kit didático compartilhado

| ID | Item e modelo | A | B | C | D | R$ un. | R$ B | R$ C | Oferta | Status |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- |
| V5-BANC-KIT | Kit compartilhado de aula e prototipagem · Ultrassom didático, toque, buzzer e jumpers | 0 | 0 | 0 | 1 | — | — | — | — | BLOCKED |

## Reservas

| ID | Item e modelo | A | B | C | D | R$ un. | R$ B | R$ C | Oferta | Status |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- |
| R01 | Placa reserva · DevKitC-1 ESP32-S3 N16R8 | 0 | 0 | 0 | 1 | 94,30 | — | — | [Curto Circuito](https://curtocircuito.com.br/placa-devkitc-1-esp32-s3-n16r8.html) | CONDITIONAL |
| R07 | Fonte reserva · Mean Well GST18A05-P1J | 0 | 0 | 0 | 1 | 124,65 | — | — | [Mean Well Brasil/LRI](https://www.meanwellbrasil.com.br/fontes-acdc/adaptadores/fonte-industrial-de-mesa-acdc-de-5v-3a-15w-com-plug-de-2-1mm-nivel-vi) | CONDITIONAL |
| V5-RP03 | Sonda P03 reserva · JSN-SR04T OEM | 0 | 0 | 0 | 1 | 54,90 | — | — | [Smart Kits](https://www.smartkits.com.br/sensor-ultrassonico-jsn-sr04t) | CONDITIONAL |
| V5-RP05 | Sonda P05 reserva · DS18B20 anunciada 90 cm | 0 | 0 | 0 | 1 | 11,03 | — | — | [Usinainfo](https://www.usinainfo.com.br/sensor-de-temperatura/sensor-de-temperatura-ds-18b20-a-prova-d-agua-2645.html) | CONDITIONAL |

## Consumíveis

| ID | Item e modelo | A | B | C | D | R$ un. | R$ B | R$ C | Oferta | Status |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- |
| C02 | Consumíveis de soldagem · Solda e fluxo qualificados | 0 | 0 | 0 | 1 | — | — | — | — | CONDITIONAL |

## Ferramentas e proteção de bancada

| ID | Item e modelo | A | B | C | D | R$ un. | R$ B | R$ C | Oferta | Status |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- |
| F01 | Multímetro · Hikari HM-1002B | 0 | 0 | 0 | 1 | 85,50 | — | — | [Sanar Eletrônica](https://sanareletroeletronica.com.br/produto/multimetro-hm-1002b) | CONDITIONAL |
| F02 | Estação de solda · Hikari HK-936A, tensão conforme escola | 0 | 0 | 0 | 1 | 115,58 | — | — | [Sanar Eletrônica](https://sanareletroeletronica.com.br/produto/estacao-de-solda-analogica-hk-936a-hikari) | CONDITIONAL |
| F03 | Fonte de bancada · Minipa MPS-3005B CC/CV | 0 | 0 | 0 | 1 | 927,14 | — | — | [Sanar Eletrônica](https://sanareletroeletronica.com.br/produto/fonte-alimentacao-dc-regulada-minipa-mps-3005b-30v-5a) | CONDITIONAL |
| F04 | Ferramentas manuais · Decape, corte e crimpagem conforme conector | 0 | 0 | 0 | 1 | — | — | — | — | CONDITIONAL |
| F05 | EPI e proteção de bancada · Seleção pelo procedimento e ambiente | 0 | 0 | 0 | 1 | — | — | — | — | CONDITIONAL |

A [rastreabilidade V4 × V5](COMPARATIVO_BOM_V4_V5.md) cobre os registros históricos. O [parecer de alternativas](ALTERNATIVAS_COMPONENTES_V5.md) e as [pendências](PENDENCIAS_SELECAO_V5.md) registram limites e provas necessárias.
