# BOM V5 REV1

**CANDIDATA — REVISÃO 1 · APROVADA EM CONCEITO · PENDENTE DE ENGENHARIA ELÉTRICA**

O [CSV UTF-8 com delimitador ponto e vírgula](BOM_V5_REV1.csv) é a fonte estruturada. O preço unitário é por unidade da linha, inclusive por par no bloco de distribuição. Valores em reais e sem frete. Quantidades A/B/C/D correspondem aos [cenários](CENARIOS_AQUISICAO_V5_REV1.md). Traço indica preço ou subtotal indisponível, ou quantidade nula para o subtotal. Os IDs da [candidata](BOM_V5_CANDIDATA.csv) foram preservados. Consulte a [trilha de cotações](COTACOES_V5_REV1.csv) e o [histórico](CHANGELOG_BOM_V5_REV1.md).

## CENTRAL

| ID | Componente | Modelo | A | B | C | D | Unitário | B conhecido | C conhecido | Fornecedor | Status | Cotação |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- |
| M01 | Placa ESP32-S3 N16R8 | DevKitC-1 N16R8, lote a confirmar | 1 | 1 | 10 | 10 | 94,30 | 94,30 | 943,00 | [Curto Circuito](https://curtocircuito.com.br/placa-devkitc-1-esp32-s3-n16r8.html) | CONDITIONAL | espC |
| M15 | Display 1,8 pol. com leitor integrado | SK3870 ST7735 128×160 | 1 | 1 | 10 | 10 | 49,90 | 49,90 | 499,00 | [Smart Kits](https://www.smartkits.com.br/display-lcd-tft-1-8-128x160-driver-st7735) | CONDITIONAL | tft |
| G-RTC | RTC com suporte de bateria | DS3231 A2 Robotics | 1 | 1 | 10 | 10 | 22,99 | 22,99 | 229,90 | [A2 Robotics](https://www.a2robotics.com.br/modulo-relogio-ds3231-c-bateria) | CONDITIONAL | rtc |
| G-SD | Armazenamento microSDHC | SanDisk SDSDQM-008G-B35A 8 GB | 1 | 1 | 10 | 10 | 35,00 | 35,00 | 350,00 | [Atera](https://www.atera.com.br/produto/sdsdqm-008g/Memory%2BCard%2Bmicro%2BSDHC%2B8GB%2BSandisk%2BSDSDQM-008G-B35A) | CONDITIONAL | sd |
| M09 | LED RGB local | Difuso cátodo comum 5 mm | 1 | 1 | 10 | 10 | 1,20 | 1,20 | 12,00 | [Smart Kits](https://www.smartkits.com.br/led-rgb-difuso-5mm-catodo-comum) | CANDIDATE | rgb |
| M11 | LED independente de falha | Difuso vermelho 5 mm | 1 | 1 | 10 | 10 | 0,20 | 0,20 | 2,00 | [Smart Kits](https://www.smartkits.com.br/led-difuso-5mm-vermelho) | CANDIDATE | led |
| M12 | Botões de parada/recuperação | Táctil 6×6×5 mm | 2 | 2 | 20 | 20 | 0,38 | 0,76 | 7,60 | [MakerHero](https://www.makerhero.com/produto/chave-tactil-push-button-6-x-6-x-5-mm/) | CONDITIONAL | bt |
| A06 | Resistores dos indicadores da base | 330 Ω 1/4 W candidato | 4 | 4 | 40 | 40 | 0,09 | 0,36 | 3,60 | [MakerHero](https://www.makerhero.com/produto/resistor-330%CF%89-1-4w/) | CANDIDATE | res |
| A08 | Pull-up auxiliar para interfaces | 4,7 kΩ 1/4 W candidato | 2 | 2 | 20 | 20 | 0,09 | 0,18 | 1,80 | [MakerHero](https://www.makerhero.com/produto/resistor-47k%CF%89-1-4w/) | CONDITIONAL | res2 |
| A10 | Desacoplamento local | 100 nF 50 V candidato | 3 | 3 | 30 | 30 | 0,18 | 0,54 | 5,40 | [MakerHero](https://www.makerhero.com/produto/capacitor-ceramico-100nf-50v/) | CANDIDATE | cap |
| A11 | Reserva local | 100 µF 25 V candidato | 2 | 2 | 20 | 20 | 0,28 | 0,56 | 5,60 | [Eletrogate](https://www.eletrogate.com/capacitor-eletrolitico-100uf-x-25v) | CONDITIONAL | cap2 |
| A15 | Fonte principal fechada | Fonte 5 V/3 A P4 | 1 | 1 | 10 | 10 | 52,46 | 52,46 | 524,60 | [Usinainfo](https://www.usinainfo.com.br/fonte-chaveada-usb-e-p4/fonte-de-alimentacao-5vdc-3a-plug-p4-55x21mm-3509.html) | CONDITIONAL | REV1-f3509 |
| V5-CA | Cabo de entrada CA da fonte | Cabo IEC C13 com terra para entrada C14, se necessário | 0 | 0 | 0 | 0 | — | — | — | — | ALTERNATIVE | — |
| V5-PROT | Proteção coordenada da base | TPS25947 ou arranjo dimensionado com fusível | 1 | 1 | 10 | 10 | — | — | — | [Texas Instruments](https://www.ti.com/product/TPS25947) | BLOCKED | guard |
| A18 | Seccionamento da entrada DC | V1D1S00B-00000-000 | 1 | 1 | 10 | 10 | — | — | — | [DigiKey Brasil](https://www.digikey.com.br/en/products/detail/carling-technologies/V1D1S00B-00000-000/3025052) | BLOCKED | REV1-swv |
| A16 | Entrada DC da central | L721A | 1 | 1 | 10 | 10 | — | — | — | [Mouser Brasil](https://br.mouser.com/pt/ProductDetail/Switchcraft/L721A?qs=sGAEpiMZZMv1TUPJeFpwbmu%2FXuoJuYIeUcAcYZZuKrwnm6O8tzX1DA%3D%3D) | BLOCKED | REV1-p4l |
| A14 | Bornes internos | KRE 3 vias | 0 | 0 | 0 | 0 | 2,28 | — | — | [MakerHero](https://www.makerhero.com/produto/conector-borne-kre-3-vias/) | ALTERNATIVE | borne |
| A21 | Gabinete de tampa transparente | Steck 234×174×90 mm ref. 1399780 | 1 | 1 | 10 | 10 | 63,68 | 63,68 | 636,80 | [Telhanorte](https://www.telhanorte.com.br/caixa-de-passagem-cega-23-4x17-5cm-14-transparente-steck-1399780/p) | CONDITIONAL | boxSt |
| A02 | Placa auxiliar de proteção ou drivers | Fenolite 7×9 cm para orçamento | 1 | 1 | 10 | 10 | 3,70 | 3,70 | 37,00 | [Eletrogate](https://www.eletrogate.com/placa-fenolite-perfurada-7-cm-9-cm) | CONDITIONAL | pcb |
| V5-FIX | Fixação e isolamento internos | Suportes, espaçadores e retenção | 1 | 1 | 10 | 10 | — | — | — | — | CONDITIONAL | — |
| A23 | Chicote interno e isolamento | Condutores, terminais, termo-retrátil e fixações | 1 | 1 | 10 | 10 | — | — | — | — | CONDITIONAL | — |
| V5-IF | Interface externa polarizada da base | Conexão elétrica de painel ou conexão interna polarizada | 1 | 1 | 10 | 10 | — | — | — | — | BLOCKED | — |
| V5-REG | Regulador dedicado 3,3 V | Pololu D24V22F3 2857 como candidato | 1 | 1 | 2 | 2 | — | — | — | [Pololu](https://www.pololu.com/product/2857) | CONDITIONAL | reg |
| C04 | Identificação da central | Etiqueta durável e mapa de bornes | 1 | 1 | 10 | 10 | — | — | — | — | CONDITIONAL | — |
| A17 | Cabo de dados USB | USB-C dados 1 m | 1 | 1 | 2 | 2 | 11,30 | 11,30 | 22,60 | [Bit Maker](https://www.bitmaker.com.br/cabo-usb-tipo-c-reforcado-dados-e-carregamento-1-metro) | CANDIDATE | usb |
| A15-ALT | Fonte principal alternativa | GST18A05-P1J | 0 | 0 | 0 | 0 | 124,65 | — | — | [Mean Well Brasil/LRI](https://www.meanwellbrasil.com.br/fontes-acdc/adaptadores/fonte-industrial-de-mesa-acdc-de-5v-3a-15w-com-plug-de-2-1mm-nivel-vi) | ALTERNATIVE | REV1-fmw |
| V5-ESP-EXP | Placa de expansão ESP32-S3 | Expansão com bornes ESP32-S3 44 pinos | 1 | 1 | 10 | 10 | 29,90 | 29,90 | 299,00 | [Smart Kits](https://www.smartkits.com.br/placa-de-expansao-com-bornes-para-esp32-s3-44-pinos) | CONDITIONAL | REV1-exp2 |
| V5-POWER-DIST | Bloco de distribuição 5 V/GND | 221-415 cinco vias de um potencial | 1 | 1 | 10 | 10 | 11,34 | 11,34 | 113,40 | [Astheck](https://loja.astheck.com.br/wago/conector-wago-5-vias-221-415-4mm-unidade?limit=100) | CONDITIONAL | REV1-dist |
| V5-CABLE-GLAND | Prensa-cabos das centrais | CH-M12-6.5-C | 0 | 5 | 30 | 30 | 2,60 | 13,00 | 78,00 | [Eletrolico](https://www.eletrolico.com.br/prensa-cabos-e-tampoes/prensa-cabo-m12x1-5-3-6-5mm-cz) | CONDITIONAL | REV1-g12 |
| V5-CABLE-GLAND-R | Reserva de prensa-cabos das centrais | CH-M12-6.5-C | 0 | 0 | 0 | 3 | 2,60 | — | — | [Eletrolico](https://www.eletrolico.com.br/prensa-cabos-e-tampoes/prensa-cabo-m12x1-5-3-6-5mm-cz) | CONDITIONAL | REV1-g12 |
| V5-CABLE-PLUG | Tampão de posições ociosas | EVSG 12/16/20 LG + vedação | 0 | 0 | 0 | 0 | — | — | — | [WISKA Brasil](https://www.wiska.com.br/en/30/pov/52/evsg-metric.html) | ALTERNATIVE | REV1-tamW |
| V5-P4-BANC | Adaptador P4 para uso exclusivo de bancada | P4 com borne | 0 | 0 | 0 | 0 | 3,70 | — | — | [RoboCore](https://www.robocore.net/conector/conector-adaptador-p4-femea-borne) | ALTERNATIVE | jack |

## P01

| ID | Componente | Modelo | A | B | C | D | Unitário | B conhecido | C conhecido | Fornecedor | Status | Cotação |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- |
| M05 | Sensor capacitivo de solo | Módulo capacitivo Curto Circuito | 0 | 1 | 2 | 2 | 7,90 | 7,90 | 15,80 | [Curto Circuito](https://curtocircuito.com.br/sensor-de-umidade-do-solo-capacitivo.html) | CONDITIONAL | soil2 |
| P01-01 | Válvula NF 12 V | Usinainfo 4572 90° 3/4 pol. | 0 | 1 | 2 | 2 | 56,74 | 56,74 | 113,48 | [Usinainfo](https://www.usinainfo.com.br/valvulas-solenoides/valvula-solenoide-para-agua-12v-90-nf-34-x-34-4572.html) | CONDITIONAL | val |
| P01-02 | Fonte fechada da válvula | Unitel 07235 12 V / 2 A P4 | 0 | 1 | 2 | 2 | 38,39 | 38,39 | 76,78 | [Usinainfo](https://www.usinainfo.com.br/fonte-chaveada-usb-e-p4/fonte-de-alimentacao-chaveada-12vdc-2a-plug-p4-55x21mm-3921.html) | CONDITIONAL | f12 |
| V5-P01-DRV | Driver de válvula | IRLML6344 ou driver protegido documentado | 0 | 1 | 2 | 2 | — | — | — | [TME Brasil](https://www.tme.com/br/pt/details/irlml6344trpbf/transistores-com-canal-n-smd/infineon-technologies/) | BLOCKED | irl |
| P01-03 | Supressor da bobina | 1N4007 como referência de preço | 0 | 1 | 2 | 2 | 0,20 | 0,20 | 0,40 | [Smart Kits](https://www.smartkits.com.br/diodo-retificador-1n4007) | CONDITIONAL | diode |
| V5-P01-CON | Conectores e cabo da válvula | Conjunto polarizado para ramo 12 V | 0 | 1 | 2 | 2 | — | — | — | — | BLOCKED | — |

## P02

| ID | Componente | Modelo | A | B | C | D | Unitário | B conhecido | C conhecido | Fornecedor | Status | Cotação |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- |
| V5-P02-TH | Temperatura e umidade | AHT20 I²C | 0 | 1 | 2 | 2 | 47,38 | 47,38 | 94,76 | [RoboBuilders](https://www.robobuilders.com.br/sensor-temperatura-umidade-digital-aht20-alta-precisao-i2c) | CONDITIONAL | REV1-ahtB |
| P02-02 | Iluminância em lux | BH1750FVI Lux | 0 | 1 | 2 | 2 | 12,25 | 12,25 | 24,50 | [MakerHero](https://www.makerhero.com/produto/sensor-de-luz-bh1750fvi-lux/) | CANDIDATE | bh |
| V5-P02-LIG | Interligação dos sensores de sala | Aquisição I²C em trecho curto com conector | 0 | 1 | 2 | 2 | — | — | — | — | CONDITIONAL | — |
| V5-P02-ALT | Sensor de temperatura e umidade, contingência | DHT11 módulo com cabos | 0 | 0 | 0 | 0 | 10,36 | — | — | [Eletrogate](https://www.eletrogate.com/modulo-sensor-de-umidade-e-temperatura-dht11-cabos) | ALTERNATIVE | dht |
| V5-P02-SHT-ALT | Temperatura e umidade — alternativa | SHT30 MW-SHT30-I2C IP44 | 0 | 0 | 0 | 0 | 85,41 | — | — | [Smart Kits](https://www.smartkits.com.br/sensor-de-temperatura-e-umidade-sht30-ip44) | ALTERNATIVE | sht |

## P03

| ID | Componente | Modelo | A | B | C | D | Unitário | B conhecido | C conhecido | Fornecedor | Status | Cotação |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- |
| P03-01 | Sonda ultrassônica para lixeira | JSN-SR04T OEM, revisão pendente | 0 | 5 | 10 | 10 | 54,90 | 274,50 | 549,00 | [Smart Kits](https://www.smartkits.com.br/sensor-ultrassonico-jsn-sr04t) | CONDITIONAL | jsn |
| P03-02 | Proteção e condicionamento por ramal | Limitação, proteção, níveis e placa do ponto | 0 | 5 | 10 | 10 | — | — | — | [DigiKey Brasil](https://www.digikey.com.br/pt/products/detail/texas-instruments/SN74LVC2T45DCTR/639457) | BLOCKED | shift |
| P03-03 | Conector polarizado de sinais por ramal | JST-SM 4 vias candidato em área protegida | 0 | 5 | 10 | 10 | 9,89 | 49,45 | 98,90 | [Eletroparts](https://www.eletropartscomponentes.com.br/produto/conector-jst-sm-4-vias-macho-femea/) | CONDITIONAL | sm4 |
| V5-P03-RGBC | Conector do RGB por ramal | Quatro vias com chaveamento distinto do sinal | 0 | 5 | 10 | 10 | — | — | — | — | BLOCKED | — |
| P03-04 | Cabeamento dos pontos | Chicote combinado de 8 vias preliminares ou dois cabos de 4 vias | 0 | 5 | 10 | 10 | — | — | — | [Smart Projects Brasil](https://www.smartprojectsbrasil.com.br/cabo-manga-06-x-24-awg-com-blindagem-metro) | BLOCKED | cable |
| P03-05 | Indicador RGB individual | RGB difuso cátodo comum 5 mm | 0 | 5 | 10 | 10 | 1,20 | 6,00 | 12,00 | [Smart Kits](https://www.smartkits.com.br/led-rgb-difuso-5mm-catodo-comum) | CONDITIONAL | rgb |
| P03-06 | Resistores dos RGB P03 | 330 Ω 1/4 W candidato | 0 | 15 | 30 | 30 | 0,09 | 1,35 | 2,70 | [MakerHero](https://www.makerhero.com/produto/resistor-330%CF%89-1-4w/) | CONDITIONAL | res |
| V5-P03-PWM | Expansão PWM central | PCA9685 16 canais | 0 | 1 | 2 | 2 | 53,19 | 53,19 | 106,38 | [Eletroparts](https://www.eletropartscomponentes.com.br/produto/modulo-driver-servo-pwm16-canais-pca9685/?v=3f53433e0145) | CONDITIONAL | REV1-pwm2d |
| V5-P03-SEL | Seleção de canal Echo | 74HC4051 DIP para avaliação | 0 | 1 | 2 | 2 | 3,50 | 3,50 | 7,00 | [Evatron](https://evatron.com.br/produto/74hc4051-dip/) | CONDITIONAL | mux |
| V5-P03-DRV | Driver dos 15 canais e disparo/seleção | Estágio de saídas de LED e roteamento de Trigger | 0 | 1 | 2 | 2 | — | — | — | — | BLOCKED | — |
| V5-P03-PASS | Prensa-cabos dos abrigos periféricos P03 | PG7 candidato | 0 | 10 | 20 | 20 | 3,27 | 32,70 | 65,40 | [Proesi](https://www.proesi.com.br/prensa-cabo-pg7-preto) | CONDITIONAL | sert |
| V5-P03-ABR | Proteção ambiental da placa do kit | Abrigo e vedação por lixeira | 0 | 5 | 10 | 10 | — | — | — | — | BLOCKED | — |
| V5-P03-ALT | Ultrassônico alternativo | JSN-SR04M-2 Usinainfo 4704 | 0 | 0 | 0 | 0 | 98,17 | — | — | [Usinainfo](https://www.usinainfo.com.br/sensor-ultrassonico/sensor-ultrassonico-jsn-sr04m-2-a-prova-d-agua-modulo-para-arduino-4704.html) | ALTERNATIVE | aj |

## P04

| ID | Componente | Modelo | A | B | C | D | Unitário | B conhecido | C conhecido | Fornecedor | Status | Cotação |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- |
| P04-01 | Temperatura, UR e pressão | BME280 3,3 V Circuito Fácil | 0 | 1 | 2 | 2 | 58,50 | 58,50 | 117,00 | [Circuito Fácil](https://www.circuitofacil.com.br/produto/sensor-temperatura-umidade-e-pressao-bme280/) | CONDITIONAL | bme2 |
| P04-02 | Nível de água 0–100% | T1592 SSR0025 como referência de piloto | 0 | 1 | 2 | 2 | 6,90 | 6,90 | 13,80 | [Curto Circuito](https://curtocircuito.com.br/sensor-de-nivel-de-agua.html) | CONDITIONAL | nivel |
| M04 | Luminosidade relativa | LDR 5 mm, GL5528 ou equivalente verificado | 0 | 1 | 2 | 2 | 0,50 | 0,50 | 1,00 | [Smart Kits](https://www.smartkits.com.br/sensor-de-luminosidade-ldr-5mm) | CONDITIONAL | ldr |
| A09 | Resistor divisor do LDR | 10 kΩ a confirmar após calibração | 0 | 1 | 2 | 2 | — | — | — | — | CONDITIONAL | — |
| V5-P04-AMB | Conexão e proteção ambiental | Abrigo ventilado, cabo, conectores e vedação | 0 | 1 | 2 | 2 | — | — | — | — | BLOCKED | — |
| P04-03 | Indicador opcional de presença de chuva | FC-37 ou equivalente | 0 | 0 | 0 | 0 | 7,50 | — | — | [Eletrogate](https://www.eletrogate.com/modulo-sensor-de-chuva) | ALTERNATIVE | fc |
| V5-P04-ALT | Sonda de nível contínuo alternativa | Sensym STP 14 ou equivalente de faixa curta | 0 | 0 | 0 | 0 | — | — | — | [Sensym](https://sensym.com.br/wp-content/uploads/2026/01/cat_stp_14_rev1-1.pdf) | ALTERNATIVE | hydro |

## P05

| ID | Componente | Modelo | A | B | C | D | Unitário | B conhecido | C conhecido | Fornecedor | Status | Cotação |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- |
| P05-01 | Sondas de temperatura | Sonda anunciada DS18B20, 90 cm | 0 | 2 | 4 | 4 | 11,03 | 22,06 | 44,12 | [Usinainfo](https://www.usinainfo.com.br/sensor-de-temperatura/sensor-de-temperatura-ds-18b20-a-prova-d-agua-2645.html) | CONDITIONAL | ds |
| P05-02 | Pull-up 1-Wire | 4,7 kΩ 1/4 W candidato | 0 | 1 | 2 | 2 | 0,09 | 0,09 | 0,18 | [MakerHero](https://www.makerhero.com/produto/resistor-47k%CF%89-1-4w/) | CONDITIONAL | res2 |
| P05-03 | Conector polarizado das sondas, lado protegido | Par JST-SM de três vias 9311 | 0 | 1 | 2 | 2 | 7,44 | 7,44 | 14,88 | [Usinainfo](https://www.usinainfo.com.br/conector-jst/kit-cabo-conector-jst-sm-3-pinos-macho-femea-passo-254mm-9311.html) | CONDITIONAL | sm3 |
| V5-P05-CH | Ramificação, cabo e proteção das sondas | Chicote 1-Wire em trecho curto e proteção de passagem | 0 | 1 | 2 | 2 | — | — | — | — | BLOCKED | — |
| V5-P05-TH | Sensor ambiental comparativo | DHT11 módulo com cabos | 0 | 1 | 2 | 2 | 10,36 | 10,36 | 20,72 | [Eletrogate](https://www.eletrogate.com/modulo-sensor-de-umidade-e-temperatura-dht11-cabos) | CONDITIONAL | dht |

## PILOTO

| ID | Componente | Modelo | A | B | C | D | Unitário | B conhecido | C conhecido | Fornecedor | Status | Cotação |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- |
| A01 | Protoboard de validação compartilhada | MB-102 830 pontos ou equivalente | 1 | 1 | 0 | 0 | — | — | — | [Eletrogate](https://www.eletrogate.com/protoboard-830-pontos-com-base-metalica) | CONDITIONAL | proto |

## DIDATICO

| ID | Componente | Modelo | A | B | C | D | Unitário | B conhecido | C conhecido | Fornecedor | Status | Cotação |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- |
| V5-BANC-KIT | Kit compartilhado de aula e prototipagem | Ultrassom didático, toque, buzzer e jumpers | 0 | 0 | 0 | 1 | — | — | — | — | BLOCKED | — |

## RESERVA

| ID | Componente | Modelo | A | B | C | D | Unitário | B conhecido | C conhecido | Fornecedor | Status | Cotação |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- |
| R01 | Placa reserva | DevKitC-1 ESP32-S3 N16R8 | 0 | 0 | 0 | 1 | 94,30 | — | — | [Curto Circuito](https://curtocircuito.com.br/placa-devkitc-1-esp32-s3-n16r8.html) | CONDITIONAL | espC |
| R07 | Fonte reserva | Fonte 5 V/3 A P4 | 0 | 0 | 0 | 1 | 52,46 | — | — | [Usinainfo](https://www.usinainfo.com.br/fonte-chaveada-usb-e-p4/fonte-de-alimentacao-5vdc-3a-plug-p4-55x21mm-3509.html) | CONDITIONAL | REV1-f3509 |
| V5-RP03 | Sonda P03 reserva | JSN-SR04T OEM | 0 | 0 | 0 | 1 | 54,90 | — | — | [Smart Kits](https://www.smartkits.com.br/sensor-ultrassonico-jsn-sr04t) | CONDITIONAL | jsn |
| V5-RP05 | Sonda P05 reserva | DS18B20 anunciada 90 cm | 0 | 0 | 0 | 1 | 11,03 | — | — | [Usinainfo](https://www.usinainfo.com.br/sensor-de-temperatura/sensor-de-temperatura-ds-18b20-a-prova-d-agua-2645.html) | CONDITIONAL | ds |

## CONSUMO

| ID | Componente | Modelo | A | B | C | D | Unitário | B conhecido | C conhecido | Fornecedor | Status | Cotação |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- |
| C02 | Consumíveis de soldagem | Solda e fluxo qualificados | 0 | 0 | 0 | 1 | — | — | — | — | CONDITIONAL | — |

## FERR

| ID | Componente | Modelo | A | B | C | D | Unitário | B conhecido | C conhecido | Fornecedor | Status | Cotação |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- |
| F01 | Multímetro | Hikari HM-1002B | 0 | 0 | 0 | 1 | 85,50 | — | — | [Sanar Eletrônica](https://sanareletroeletronica.com.br/produto/multimetro-hm-1002b) | CONDITIONAL | meter2 |
| F02 | Estação de solda | Hikari HK-936A, tensão conforme escola | 0 | 0 | 0 | 1 | 115,58 | — | — | [Sanar Eletrônica](https://sanareletroeletronica.com.br/produto/estacao-de-solda-analogica-hk-936a-hikari) | CONDITIONAL | iron |
| F03 | Fonte de bancada | Minipa MPS-3005B CC/CV | 0 | 0 | 0 | 1 | 927,14 | — | — | [Sanar Eletrônica](https://sanareletroeletronica.com.br/produto/fonte-alimentacao-dc-regulada-minipa-mps-3005b-30v-5a) | CONDITIONAL | bench |
| F04 | Ferramentas manuais | Decape, corte e crimpagem conforme conector | 0 | 0 | 0 | 1 | — | — | — | — | CONDITIONAL | — |
| F05 | EPI e proteção de bancada | Seleção pelo procedimento e ambiente | 0 | 0 | 0 | 1 | — | — | — | — | CONDITIONAL | — |
