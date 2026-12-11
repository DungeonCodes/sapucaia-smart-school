# BOM V4 consolidada

O [CSV](BOM_V4_CONSOLIDADA.csv) é a fonte estruturada. Esta visão reproduz seus 73 registros e os valores históricos em reais do cenário B. As colunas por central, por equipe, reserva e piloto não se somam ao total. A coluna “base V4” preserva a quantidade do JSON na unidade do bloco original. A coluna “piloto V4” reproduz somente o campo explícito do JSON. Consulte a [proveniência](references/BOM_V4_PROVENANCE.md) para interpretar os blocos e escopos.

**—** indica campo vazio no CSV. Preço **0,00** na linha M08 é valor registrado para uma função integrada. Quantidade por central e por equipe só aparece onde o escopo da fonte o permite. As linhas opcionais registram sua quantidade total sem rateio presumido.

## A. Central inteligente comum

| ID | Componente | Modelo | Bloco V4 | Base V4 | Por central | Por equipe | Total B | Reserva | Piloto V4 | Unidade | Tensão | Corrente | R$ unit. | R$ total | Recuperação | Observações |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- | ---: | ---: | --- | --- |
| A06 | Resistor 330 Ω 1/4 W 5% | Resistor filme de carbono 330R 1/4 W | A | 6 | 6 | — | 60 | — | — | unidade da linha | — | — | 0,09 | 5,40 | RECUPERADO | Dimensionar corrente pela tensão, queda direta do LED e capacidade do driver. |
| A07 | Resistor de 1 kΩ | Resistor filme de carbono 1k 1/4 W | A | 5 | 5 | — | 50 | — | — | unidade da linha | — | — | 0,09 | 4,50 | RECUPERADO | Usos candidatos: divisor ECHO com A22 e acionamento de transistores. |
| A08 | Resistor 4,7 kΩ 1/4 W 5% | Resistor filme de carbono 4k7 1/4 W | A | 2 | 2 | — | 20 | — | — | unidade da linha | — | — | 0,09 | 1,80 | RECUPERADO | Reserva caso algum lote do módulo DHT11 venha com pull-up fraco ou sensor avulso seja utilizado. |
| A09 | Resistor 10 kΩ 1/4 W 5% | Resistor filme de carbono 10k 1/4 W | A | 4 | 4 | — | 40 | — | — | unidade da linha | — | — | 0,09 | 3,60 | RECUPERADO | Garante estado desligado seguro (pull-down) na base/gate de atuadores durante o boot do ESP32. |
| G-RTC | RTC DS3231 com bateria | A2 Robotics 68L3Q5SXN · DS3231 | A | 1 | 1 | — | 10 | — | — | unidade da linha | 3,3–5 V (anunciados) | — | 22,99 | 229,90 | CONSOLIDADO | CR2032 primária exige circuito sem recarga ativa. A bateria mantém o relógio. |
| G-SD | Cartão microSDHC 8 GB com adaptador SD | SanDisk SDSDQM-008G-B35A | A | 1 | 1 | — | 10 | — | — | unidade da linha | — | — | 35,00 | 350,00 | CONSOLIDADO | Usar adaptador somente se a versão do slot aceitar SD de tamanho convencional. D-002 · Cartão SDHC com adaptador; leitor integrado em M15. |
| M01 | ESP32-S3 DevKit N16R8 | ESP32-S3 DevKit N16R8 | A | 1 | 1 | — | 10 | — | — | unidade da linha | 3,3 V (domínio lógico) | — | 94,30 | 943,00 | CONSOLIDADO | Priorizar USB-C e esquema disponível. Conferir recursos de memória, pinos reservados e alimentação. |
| M02 | Módulo azul DHT11 de temperatura e umidade | DHT11 módulo azul de temperatura e umidade | A | 1 | 1 | — | 10 | — | — | unidade da linha | 3,3–5,5 V | — | 7,12 | 71,20 | RECUPERADO | Preço Pix. Confirmar alimentação, pull-up e erro de medição do módulo físico. |
| M03 | Sensor de distância ultrassônico | HC-SR04 ou HC-SR04P | A | 1 | 1 | — | 10 | — | — | unidade da linha | 5 V na versão HC-SR04; alternativa HC-SR04P 3,3 V | — | 9,31 | 93,10 | RECUPERADO | Condicionar ECHO no exemplar de 5 V. Validar alimentação e níveis no HC-SR04P. |
| M04 | Sensor de luminosidade (fotoresistor LDR) | LDR 5 mm GL5528 (operando em divisor resistivo 3,3 V com resistor 10 kΩ de A09) | A | 1 | 1 | — | 10 | — | — | unidade da linha | 3,3 V (divisor) | — | 0,47 | 4,70 | RECUPERADO | Fornece índice percentual relativo (0-100%), não iluminância absoluta em lux. Excelente valor didático para ensino de divisor de tensão e ADC. |
| M05 | Sensor de umidade do solo capacitivo | Sensor de Umidade do Solo Capacitivo Anticorrosivo v1.2 / v2.0 (TL555C) | A | 1 | 1 | — | 10 | — | — | unidade da linha | 3,3–5,5 V | ~5 mA | 6,79 | 67,90 | RECUPERADO | Exige calibração individual de 2 pontos (ar seco / água) no firmware/app e vedação das bordas da PCB. Nunca exibir percentual como umidade volumétrica absoluta sem calibração. |
| M06 | Módulo relé eletromecânico 1 canal para cargas SELV de baixa tensão | Módulo Relé 5 V 1 Canal com Optoacoplador (acionado via driver NPN BC337 de A13) | A | 1 | 1 | — | 10 | — | — | unidade da linha | 5 V DC (bobina) | ~70–75 mA (bobina) | 5,50 | 55,00 | RECUPERADO | ESTRITAMENTE PROIBIDO conectar rede elétrica 127 V / 220 V AC nos projetos estudantis. Uso restrito a cargas DC de baixa tensão (SELV). |
| M07 | Sensor de toque capacitivo | Mini Sensor de Toque Capacitivo TTP223B | A | 1 | 1 | — | 10 | — | — | unidade da linha | 2,0–5,5 V | <10 µA (repouso) | 2,28 | 22,80 | RECUPERADO | Aferir sensibilidade e espessura da parede de montagem da caixa transparente. |
| M08 | Comunicação Bluetooth integrada ao ESP32 | Rádio Bluetooth Low Energy integrado ao ESP32-S3 | A | 1 | 1 | — | 10 | — | — | função integrada | — | — | 0,00 | 0,00 | CONSOLIDADO | Função integrada a M01; nenhum módulo adquirido. Função integrada a M01; sem peça adicional. |
| M09 | LED RGB 5 mm cátodo comum | LED RGB 5 mm 4 terminais cátodo comum alto brilho | A | 1 | 1 | — | 10 | — | — | unidade da linha | — | — | 0,56 | 5,60 | RECUPERADO | Sugestão técnica sujeita à aprovação de Rafael. Consome 3 GPIOs PWM caso as 3 cores sejam independentes. |
| M10 | Buzzer ativo 3 V | Buzzer ativo auto-oscilante 3 V 12 mm | A | 1 | 1 | — | 10 | — | — | unidade da linha | 3 V | <25 mA | 2,37 | 23,70 | RECUPERADO | Buzzer ativo simplifica o firmware não bloqueante; se desejado ensino de frequências PWM, um buzzer passivo custa valor equivalente. |
| M11 | LED indicador de estado de 5 mm | LEDs difusos 5 mm (1 verde = energia/OK, 1 amarelo = BLE, 1 vermelho = falha/safe-mode) | A | 3 | 3 | — | 30 | — | — | unidade da linha | — | — | 0,14 | 4,20 | RECUPERADO | O LED de energia pode ser ligado direto ao barramento 3,3 V/5 V com resistor, poupando 1 GPIO. |
| M12 | Botões físicos tácteis de segurança, pareamento e recuperação | Chave táctil push-button 6x6x5 mm 4 terminais (2 un. por central) | A | 2 | 2 | — | 20 | — | — | unidade da linha | — | — | 0,20 | 4,00 | RECUPERADO | Usa pull-up interno do ESP32 (INPUT_PULLUP) + debounce não bloqueante no firmware. |
| M15 | TFT ST7735 colorido 1,8 pol. com leitor SD integrado | Smart Kits SK3870 · ST7735 128 × 160 | A | 1 | 1 | — | 10 | — | — | unidade da linha | 3,3 V (lógica a verificar) | — | 49,90 | 499,00 | DIVERGENTE | Orçado pelo preço direto de R$ 49,90. Outra captura exibiu R$ 34,93. Medir níveis do slot, liberação do MISO e corrente do backlight. D-002 · Leitor integrado; módulo separado mencionado no handoff. D-007 · R$ 49,90 na V4; R$ 34,93 em outra captura do mesmo display, sem uso no total. |

## B. P01 — Irrigação

| ID | Componente | Modelo | Bloco V4 | Base V4 | Por central | Por equipe | Total B | Reserva | Piloto V4 | Unidade | Tensão | Corrente | R$ unit. | R$ total | Recuperação | Observações |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- | ---: | ---: | --- | --- |
| P01-01 | Válvula solenoide de água NF | 12 V DC, 90°, 3/4 × 3/4 | B | 1 | — | 1 | 2 | — | — | unidade da linha | 12 V DC | — | 51,59 | 103,18 | DIVERGENTE | D-003 · 12 V é a tensão da válvula NF; 2 A é capacidade da fonte P01-02. Corrente da válvula pendente. |
| P01-02 | Fonte de irrigação fechada 12 V DC / 2 A | Unitel 07235 · 12 V DC / 2 A P4 | B | 1 | — | 1 | 2 | — | — | unidade da linha | 12 V DC | 2 A | 38,39 | 76,78 | CONSOLIDADO | Manter ramo de 12 V separado da alimentação do ESP32. D-003 · 2 A é a capacidade nominal da fonte, condicionada à confirmação da carga. |
| P01-03 | Diodo de supressão da bobina | 1N4007 candidato | B | 1 | — | 1 | 2 | — | — | unidade da linha | 12 V (ramo da válvula) | — | 0,20 | 0,40 | CONSOLIDADO | Preço de referência de A12. |

## C. P02 — Conforto ambiental

| ID | Componente | Modelo | Bloco V4 | Base V4 | Por central | Por equipe | Total B | Reserva | Piloto V4 | Unidade | Tensão | Corrente | R$ unit. | R$ total | Recuperação | Observações |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- | ---: | ---: | --- | --- |
| P02-01 | Microfone MEMS digital | INMP441 | C | 1 | — | 1 | 2 | — | — | unidade da linha | 3,3 V (lógica) | — | 35,90 | 71,80 | DIVERGENTE | D-001 · Microfone histórico incompatível com a proibição vigente de captação de áudio no P02 (ADR-005). |
| P02-02 | Sensor de iluminância | BH1750FVI | C | 1 | — | 1 | 2 | — | — | unidade da linha | 3,3 V (domínio dos pull-ups) | — | 12,90 | 25,80 | RECUPERADO | — |

## D. P03 — Resíduos

| ID | Componente | Modelo | Bloco V4 | Base V4 | Por central | Por equipe | Total B | Reserva | Piloto V4 | Unidade | Tensão | Corrente | R$ unit. | R$ total | Recuperação | Observações |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- | ---: | ---: | --- | --- |
| P03-01 | Ultrassônico com sonda impermeável | JSN-SR04T ou AJ-SR04M. Referência comercial JSN-SR04T OEM. | D | 1 | — | 5 | 10 | — | — | unidade da linha | — | — | 54,90 | 549,00 | DIVERGENTE | Preço cheio da página. A sonda é a parte protegida em condição a confirmar. A placa exige proteção própria. D-005 · JSN-SR04T ou AJ-SR04M; preço de JSN-SR04T OEM. Variante, alimentação e níveis do exemplar pendentes. |
| P03-02 | Proteção elétrica e adequação de nível | Conjunto por lixeira | D | 1 | — | 5 | 10 | — | — | conjunto | 3,3 V (entrada a compatibilizar) | — | — | — | INCOMPLETO | — |
| P03-03 | Conector elétrico | Conector por lixeira | D | 1 | — | 5 | 10 | — | — | unidade da linha | — | — | — | — | INCOMPLETO | — |
| P03-04 | Cabeamento elétrico | Conjunto por lixeira | D | 1 | — | 5 | 10 | — | — | conjunto | — | — | — | — | INCOMPLETO | — |
| P03-05 | LED RGB adicional | RGB cátodo comum candidato | D | 1 | — | 5 | 10 | — | — | unidade da linha | — | — | 0,56 | 5,60 | CONSOLIDADO | Preço de referência de M09. |
| P03-06 | Resistor do LED RGB adicional | 330 Ω candidato | D | 3 | — | 15 | 30 | — | — | unidade da linha | — | — | 0,09 | 2,70 | CONSOLIDADO | Preço de referência de A06. |

## E. P04 — Estação meteorológica

| ID | Componente | Modelo | Bloco V4 | Base V4 | Por central | Por equipe | Total B | Reserva | Piloto V4 | Unidade | Tensão | Corrente | R$ unit. | R$ total | Recuperação | Observações |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- | ---: | ---: | --- | --- |
| P04-01 | Sensor de temperatura, umidade e pressão | BME280 | E | 1 | — | 1 | 2 | — | — | unidade da linha | 3,3 V (pull-ups) | — | 80,00 | 160,00 | CONSOLIDADO | — |
| P04-02 | Sensor analógico de nível de água | T1592 | E | 1 | — | 1 | 2 | — | — | unidade da linha | 3–5 V (anunciados) | — | 6,90 | 13,80 | DIVERGENTE | D-006 · T1592 é o sensor de nível na V4, em uma única linha. |
| P04-03 | Sensor opcional de presença de chuva | FC-37 | G | 2 | — | — | 2 | — | — | unidade da linha | 3,3 V (pull-up a verificar) | — | 9,45 | 18,90 | RECUPERADO | — |

## F. P05 — Compostagem

| ID | Componente | Modelo | Bloco V4 | Base V4 | Por central | Por equipe | Total B | Reserva | Piloto V4 | Unidade | Tensão | Corrente | R$ unit. | R$ total | Recuperação | Observações |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- | ---: | ---: | --- | --- |
| P05-01 | Sonda encapsulada de temperatura | DS18B20 | F | 2 | — | 2 | 4 | — | — | unidade da linha | 3,3 V (barramento) | — | 11,03 | 44,12 | RECUPERADO | Cabo de 90 cm anunciado. Conferir CI, ROM e vedação na amostra. |
| P05-02 | Resistor de pull-up para barramento | 4,7 kΩ | F | 1 | — | 1 | 2 | — | — | unidade da linha | 3,3 V (barramento) | — | 0,09 | 0,18 | CONSOLIDADO | Preço de referência de A08. |
| P05-03 | Conector das sondas | Borne 3 vias candidato | F | 1 | — | 1 | 2 | — | — | unidade da linha | — | — | 2,28 | 4,56 | CONSOLIDADO | Preço de referência de A14. |

## G. Alimentação e proteção

| ID | Componente | Modelo | Bloco V4 | Base V4 | Por central | Por equipe | Total B | Reserva | Piloto V4 | Unidade | Tensão | Corrente | R$ unit. | R$ total | Recuperação | Observações |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- | ---: | ---: | --- | --- |
| A10 | Capacitor cerâmico 100 nF 50 V | Capacitor cerâmico multicamada 100 nF (código 104) | A | 3 | 3 | — | 30 | — | — | unidade da linha | 50 V (capacitor) | — | 0,18 | 5,40 | RECUPERADO | Reduz ruído nas leituras analógicas do LDR e sensor de solo quando Wi-Fi/BLE transmite. |
| A11 | Capacitor eletrolítico 100 µF 25 V | Capacitor eletrolítico radial 100 uF x 25 V | A | 2 | 2 | — | 20 | — | — | unidade da linha | 25 V (capacitor) | — | 0,28 | 5,60 | RECUPERADO | Evita brownout (queda momentânea de tensão) no ESP32 ao atracar a bobina do relé. |
| A12 | Diodo retificador 1N4007 | Diodo 1N4007 1 A 1000 V | A | 2 | 2 | — | 20 | — | — | unidade da linha | 1.000 V (diodo) | 1 A (diodo) | 0,20 | 4,00 | RECUPERADO | Suprime picos de força contraeletromotriz em cargas DC indutivas de baixa tensão. |
| A13 | Transistor NPN BC337 | Transistor bipolar NPN BC337 (45 V, 800 mA) | A | 2 | 2 | — | 20 | — | — | unidade da linha | 45 V (transistor) | 800 mA (transistor) | 0,30 | 6,00 | RECUPERADO | Garante acionamento confiável de módulos relé 5 V ativo-baixo sem retorno de tensão para o pino 3,3 V. |
| A15 | Fonte de alimentação fechada 5 V DC / 3 A | Usinainfo 5 V DC / 3 A P4 5,5 × 2,1 mm | A | 1 | 1 | — | 10 | — | — | unidade da linha | 5 V DC | 3 A | 46,63 | 466,30 | RECUPERADO | Validar polaridade, tensão sob carga, curto, sobrecorrente e temperatura. |
| A18 | Interruptor geral mini chave gangorra KCD11 | Mini Chave Gangorra KCD11-101 2 terminais | A | 1 | 1 | — | 10 | — | — | unidade da linha | 5 V (linha a seccionar) | — | 1,26 | 12,60 | RECUPERADO | Permite desligar imediatamente a alimentação principal da central sem puxar a tomada. |
| A19 | Proteção de entrada contra sobrecorrente e inversão de polaridade | Fusível rearmável PPTC 1,1 A-1,5 A + Diodo Schottky 1N5819 (3 A / baixa queda) | A | 1 | 1 | — | 10 | — | — | conjunto | — | PPTC 1,1–1,5 A; 3 A atribuído ao 1N5819 na fonte | 2,50 | 25,00 | DIVERGENTE | PPTC e Schottky candidatos. Isolamento USB/VBUS depende da placa e de solução validada. D-010 · A REV2 de cotação contrapõe os 3 A atribuídos ao 1N5819 no JSON a 1 A de corrente retificada média na ficha que cita. Dimensionamento pendente. |
| A22 | Resistor de 1,5 kΩ para nível lógico | Resistor 1/4 W | A | 1 | 1 | — | 10 | — | — | unidade da linha | 5 V (ECHO a adequar) | — | 0,07 | 0,70 | RECUPERADO | Rateio de R$ 0,70 por pacote de 10; piloto requer pacote inteiro se não houver estoque. |
| M14A | Módulo driver MOSFET logic-level PWM para expansão DC | Módulo MOSFET AOD4184 / D4184A (15 A, compatível com gate 3,3 V) | G | 1 | — | — | 1 | — | — | unidade da linha | 5–12 V DC (saída); 3,3 V (gate) | 15 A (atribuição ao módulo na fonte) | 12,90 | 12,90 | RECUPERADO | Medir resistência de condução com gate disponível, corrente e dissipação. VGS(th) não comprova acionamento em 3,3 V. |
| M14B | Driver ponte H dupla de baixa tensão para expansão reversível | Módulo Ponte H Dupla DRV8833 (2,7-10,8 V, até 1,2-1,5 A contínuos por canal) | G | 1 | — | — | 1 | — | — | unidade da linha | 2,7–10,8 V (alimentação); 3,3 V (lógica) | 1,2–1,5 A contínuos/canal (modelo de referência) | 7,50 | 7,50 | RECUPERADO | Muito superior ao L298N em baixa tensão por usar MOSFETs internos sem queda de ~2 V. |
| M14C | Conversor de nível lógico bidirecional 4 canais 3,3 V <-> 5 V | Módulo conversor bidirecional BSS138 4 canais | G | 1 | — | — | 1 | — | — | unidade da linha | 3,3 ↔ 5 V | — | 4,90 | 4,90 | RECUPERADO | Mantém separação clara entre componentes obrigatórios e expansão. |

## H. Montagem e conectores

| ID | Componente | Modelo | Bloco V4 | Base V4 | Por central | Por equipe | Total B | Reserva | Piloto V4 | Unidade | Tensão | Corrente | R$ unit. | R$ total | Recuperação | Observações |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- | ---: | ---: | --- | --- |
| A01 | Protoboard 830 pontos | Protoboard MB-102 830 furos | A | 1 | 1 | — | 10 | — | — | unidade da linha | — | — | 9,05 | 90,50 | RECUPERADO | Complementa a placa perfurada soldada: a central fica protegida na placa-base e a equipe prototipa extensões na protoboard. |
| A02 | Placa de fenolite ilhada perfurada 5 × 7 cm | PCB universal de fenolite ilhada 5 × 7 cm | A | 1 | 1 | — | 10 | — | — | unidade da linha | — | — | 3,99 | 39,90 | RECUPERADO | Validar arranjo físico, dissipação e acesso a conectores. |
| A03 | Cabos jumper Macho-Macho 20 cm (pacote com 10 un.) | Jumper M-M 20 cm x10 | A | 2 | 2 | — | 20 | — | — | pacote de 10 cabos | — | — | 1,75 | 35,00 | CONSOLIDADO | Conexões em protoboard e bornes. Pacote de 10 cabos; 20 pacotes no cenário B. |
| A04 | Cabos jumper Macho-Fêmea 20 cm (pacote com 10 un.) | Jumper M-F 20 cm x10 | A | 2 | 2 | — | 20 | — | — | pacote de 10 cabos | — | — | 0,55 | 11,00 | CONSOLIDADO | Permite ligar sensores diretamente aos barramentos da placa-base ou à protoboard. Pacote de 10 cabos; 20 pacotes no cenário B. |
| A05 | Cabos jumper Fêmea-Fêmea 20 cm (pacote com 10 un.) | Jumper F-F 20 cm x10 | A | 2 | 2 | — | 20 | — | — | pacote de 10 cabos | — | — | 2,74 | 54,80 | CONSOLIDADO | Preço por pacote de dez. Comparar com pacotes maiores considerando frete e estoque. Pacote de 10 cabos; 20 pacotes no cenário B. |
| A14 | Conector Borne KRE 3 vias | Borne KF301-3P passo 5,08 mm para PCI | A | 3 | 3 | — | 30 | — | — | unidade da linha | — | — | 2,28 | 68,40 | RECUPERADO | Padroniza entradas/saídas externas sem exigir solda pelas equipes. |
| A16 | Conector adaptador Jack DC P4 fêmea com borne | Adaptador Jack P4 5,5x2,1 mm fêmea para borne a parafuso | A | 1 | 1 | — | 10 | — | — | unidade da linha | 5 V (ramo da fonte) | — | 3,70 | 37,00 | RECUPERADO | Identificar claramente polaridade (+ e -) na entrada da placa-base. |
| A17 | Cabo USB-A para USB-C 1 m com transmissão de dados | Cabo USB-A x USB-C 1 metro dados e carga | A | 1 | 1 | — | 10 | — | — | unidade da linha | — | — | 4,87 | 48,70 | RECUPERADO | Nunca usar cabos apenas-carga sem par D+/D-. |
| A21 | Caixa PVC com tampa transparente | Schuhmacher Multibox 185 × 155 × 85 mm (referência) | A | 1 | 1 | — | 10 | — | — | unidade da linha | — | — | 99,00 | 990,00 | DIVERGENTE | Preço da captura de Rafael, sem anúncio vinculado à captura. URL é a referência técnica do fabricante. D-004 · Referência Schuhmacher; handoff mencionava Patola. SKU pendente; R$ 99,00 de captura docente. |
| A23 | Fiação interna e isolamento da central | Conjunto elétrico | A | 1 | 1 | — | 10 | — | — | conjunto | — | — | — | — | INCOMPLETO | — |
| A20 | Conjunto de espaçadores e parafusos M3 em nylon | Kit espaçadores sextavados M3 nylon + parafusos/porcas M3 (~8 conjuntos por central) | G | 1 | — | — | 1 | — | — | kit | — | — | 9,50 | 9,50 | RECUPERADO | Fixação interna candidata para a caixa padrão. Medir antes de encomendar. |

## I. Materiais de bancada

| ID | Componente | Modelo | Bloco V4 | Base V4 | Por central | Por equipe | Total B | Reserva | Piloto V4 | Unidade | Tensão | Corrente | R$ unit. | R$ total | Recuperação | Observações |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- | ---: | ---: | --- | --- |
| C02 | Insumos de soldagem de bancada | Solda e fluxo | I | 1 | — | — | 1 | — | 1 | conjunto | — | — | 55,00 | 55,00 | RECUPERADO | Envelope estimado herdado; reorçar após auditoria do estoque. |
| C03 | Verniz acrílico / resina epóxi para vedação dos sensores capacitivos de solo | Isolante acrílico conformacional / epóxi bicomponente | I | 1 | — | — | 1 | — | 1 | conjunto | — | — | 28,00 | 28,00 | RECUPERADO | Aumenta significativamente a vida útil do M05 em aulas práticas. |
| C04 | Etiquetas duráveis de identificação das centrais (ID BLE, PIN e mapa de bornes) | Etiqueta vinil adesiva 5x5 cm | I | 10 | — | — | 10 | — | 1 | unidade da linha | — | — | 0,31 | 3,10 | DIVERGENTE | Fundamental para governança em sala com 5 centrais ligadas simultaneamente. D-009 · O JSON cita CENTRAL-01 a CENTRAL-12 e o protocolo cita SAP-C01 a SAP-C10. Confirmar padrão. |
| F01 | Multímetro digital de bancada/portátil | Multímetro digital True-RMS / categoria básica com tensão DC, corrente, resistência e continuidade | I | 2 | — | — | 2 | — | 1 | unidade da linha | — | — | 110,00 | 220,00 | RECUPERADO | Se o laboratório já possuir multímetros operacionais, custo incremental = R$ 0,00. |
| F02 | Estação ou ferro de solda com suporte e limpeza | Ferro/estação de solda 40-60 W com controle de temperatura e suporte | I | 2 | — | — | 2 | — | 1 | unidade da linha | — | — | 140,00 | 280,00 | RECUPERADO | Uso docente/técnico na pré-montagem e manutenção supervisionada. |
| F03 | Fonte de alimentação de bancada ajustável com limitação de corrente | Fonte DC regulável 0-30 V / 0-5 A com proteção CC/CV | I | 1 | — | — | 1 | — | 1 | unidade da linha | 0–30 V DC | 0–5 A | 240,00 | 240,00 | RECUPERADO | Evita queima de componentes durante a primeira energização da central piloto. |
| F04 | Kit de ferramentas manuais de bancada | Alicate de corte rente, desencapador de fios e jogo de chaves de fenda/Phillips para bornes KRE | I | 2 | — | — | 2 | — | 1 | kit | — | — | 85,00 | 170,00 | RECUPERADO | Chaves de precisão de 2,5-3,0 mm são indispensáveis para os parafusos dos bornes KRE. |
| F05 | Conjunto de EPIs e proteção de bancada | Óculos de proteção para soldagem/corte de terminais e manta antiestática/isolante | I | 1 | — | — | 1 | — | 1 | conjunto | — | — | 70,00 | 70,00 | RECUPERADO | Alinhado às exigências do Plano do Espaço Maker Sapucaia. |

## J. Reservas

| ID | Componente | Modelo | Bloco V4 | Base V4 | Por central | Por equipe | Total B | Reserva | Piloto V4 | Unidade | Tensão | Corrente | R$ unit. | R$ total | Recuperação | Observações |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- | ---: | ---: | --- | --- |
| R01 | Microcontrolador ESP32-S3 DevKitC-1 N16R8 sobressalente | ESP32-S3 DevKitC-1 N16R8 | H | 2 | — | — | 2 | 2 | — | unidade da linha | — | — | 94,30 | 188,60 | CONSOLIDADO | Reserva em peças avulsas mantida como rubrica separada no cenário comparativo. Preço de referência de M01. |
| R02 | Sensor de umidade do solo capacitivo sobressalente | Sensor Capacitivo v1.2 / v2.0 | H | 4 | — | — | 4 | 4 | — | unidade da linha | — | — | 6,79 | 27,16 | CONSOLIDADO | Reserva de 40% sobre as 10 equipes por operar em contato com meio úmido. Preço de referência de M05. |
| R03 | Módulo sensor DHT11 sobressalente | Módulo DHT11 KY-015 3 pinos | H | 3 | — | — | 3 | 3 | — | unidade da linha | — | — | 7,12 | 21,36 | CONSOLIDADO | Troca imediata em aula sem interromper a equipe. Preço de referência de M02. |
| R04 | Sensor ultrassônico HC-SR04 sobressalente | HC-SR04 | H | 3 | — | — | 3 | 3 | — | unidade da linha | 5 V (domínio indicado) | — | 9,31 | 27,93 | CONSOLIDADO | Reposição do ultrassônico exclusivamente didático. Preço de referência de M03. |
| R05 | Módulo relé 5 V 1 canal sobressalente | Módulo Relé 5 V 1 Canal Opto | H | 3 | — | — | 3 | 3 | — | unidade da linha | 5 V | — | 5,50 | 16,50 | CONSOLIDADO | Baixo custo unitário e alta criticidade funcional. Preço de referência de M06. |
| R06 | Sensor de toque capacitivo TTP223B sobressalente | TTP223B | H | 3 | — | — | 3 | 3 | — | unidade da linha | — | — | 2,28 | 6,84 | CONSOLIDADO | Baixíssimo impacto financeiro. Preço de referência de M07. |
| R07 | Fonte 5 V DC / 3 A sobressalente | Fonte fechada 5 V DC / 3 A P4 | H | 2 | — | — | 2 | 2 | — | unidade da linha | 5 V DC | 3 A | 46,63 | 93,26 | CONSOLIDADO | Manter como estoque avulso separado da central de reserva do cenário C. Preço de referência de A15. |

## Outros escopos da fonte

O bloco J original lista materiais das equipes, sem registros de item nem quantidades e preços na fonte estruturada. Permanecem na seção “Bloco J · Materiais das equipes” da [BOM V4 preservada](references/BOM_V4_ORIGINAL.md#bloco-j--materiais-das-equipes). Nenhum compartilhamento da central comum é replicado nas linhas das equipes. As reservas e os opcionais preservam seus IDs e escopos originais.

O [relatório de recuperação](../../outputs/GATE-002A/RELATORIO_RECUPERACAO.md) reúne subtotais, divergências e lacunas.
