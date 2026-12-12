# Orçamento elétrico V2

**Estimativas de dimensionamento, com medições pendentes.** A ESP32-S3 tem TX de até 340 mA em modo específico citado pela Espressif, enquanto a DevKit tem cargas, regulador e condições térmicas próprias. Dado documentado do CI está indicado na evidência. As demais correntes são alocações de projeto, com estados típico, ativo simultâneo e envelope de pico. Corrente de partida de cada SKU permanece em branco no CSV porque exige anotar magnitude e duração no piloto. O valor anunciado de 0,85 A é comparativo para a válvula de 12 V. [Espressif ESP32-S3 datasheet](https://www.espressif.com/sites/default/files/documentation/esp32-s3_datasheet_en.pdf) · [Fontes anteriores](../../docs/references/FONTES_TECNICAS_HARDWARE.md) · [CSV canônico UTF-8](ORCAMENTO_ELETRICO_V2.csv)

| ID | Perfil | Carga | Domínio | V | Típ./ativo/pico (mA) | Partida | W típ./pico | Evidência | Confiança |
|---|---|---|---|---:|---|---|---|---|---|
| C01 | COMUM | DevKit ESP32-S3 e bridge | 5V_DEVKIT | 5 | 110 / 260 / 500 | A medir | 0,550 / 2,500 | Espressif SoC TX 340 mA (modo específico); placa completa estimada | MEDIUM |
| C02 | COMUM | TFT e backlight | 3V3_PERIF | 3,3 | 35 / 60 / 100 | A medir | 0,116 / 0,330 | ST7735 CI e envelope de módulo SK3870 | LOW |
| C03 | COMUM | Cartão microSD e interface | 3V3_PERIF | 3,3 | 20 / 100 / 200 | A medir | 0,066 / 0,660 | Faixa de projeto; cartão/lote e escrita | LOW |
| C04 | COMUM | RTC e módulo DS3231 | 3V3_PERIF | 3,3 | 1 / 3 / 5 | A medir | 0,003 / 0,017 | DS3231 CI; módulo e EEPROM pendentes | MEDIUM |
| C05 | COMUM | Indicadores locais e botões | 3V3_PERIF | 3,3 | 5 / 17 / 35 | A medir | 0,017 / 0,116 | Envelope de LED/RGB/falha e circuitos auxiliares | LOW |
| C06 | COMUM | Lógica e adaptação auxiliar | 3V3_PERIF | 3,3 | 4 / 10 / 20 | A medir | 0,013 / 0,066 | Alocação documental para tradução e sinais | LOW |
| C07 | COMUM | Proteção, controle e alocação auxiliar 5 V | 5V_DIRETO | 5 | 15 / 35 / 60 | A medir | 0,075 / 0,300 | Reserva de consumo auxiliar; perdas de conversão tratadas no modelo | LOW |
| P01-01 | P01 | Sensor capacitivo e condicionamento | 3V3_PERIF | 3,3 | 5 / 10 / 15 | A medir | 0,017 / 0,050 | Envelope; SEN0193 comparativo, não SKU da REV1 | LOW |
| P01-02 | P01 | Interface fail-off e reserva de acionamento 5 V | 5V_DIRETO | 5 | 10 / 70 / 105 | A medir | 0,050 / 0,525 | Estimativa conservadora inclui opção com interface ativa | LOW |
| P01-03 | P01 | Válvula NF SKU 4572 | 12V_ISOLADO | 12 | 850 / — / — | A medir | 10,200 / — | 0,85 A comercial; confirmar lote, regime e partida | LOW |
| P01-04 | P01 | Driver e supressão, lado potência | 12V_ISOLADO | 12 | — / — / — | A medir | — / — | Quiescente e energia dependem da solução e da bobina | PENDENTE |
| P02-01 | P02 | AHT20 e módulo | 3V3_PERIF | 3,3 | 2 / 5 / 8 | A medir | 0,007 / 0,026 | Aosong CI; folga de placa e pull-ups | LOW |
| P02-02 | P02 | BH1750 e interface de cabeamento | 3V3_PERIF | 3,3 | 3 / 10 / 17 | A medir | 0,010 / 0,056 | ROHM CI; folga compartilhada de adaptação | LOW |
| P03-01 | P03 | Cinco módulos ultrassônicos | 5V_DIRETO | 5 | 70 / 150 / 230 | A medir | 0,350 / 1,150 | Orçamento agregado; revisão e consumo simultâneo pendentes | LOW |
| P03-02 | P03 | Cinco indicadores RGB e estágio 5 V | 5V_DIRETO | 5 | 30 / 90 / 120 | A medir | 0,150 / 0,600 | 3 cores × 8 mA × 5, controle alocado separadamente | LOW |
| P03-03 | P03 | PCA9685, mux, drivers lógicos e níveis | 3V3_PERIF | 3,3 | 20 / 60 / 100 | A medir | 0,066 / 0,330 | NXP PCA9685, envelope da eletrônica somada | LOW |
| P04-01 | P04 | BME280 e adaptador | 3V3_PERIF | 3,3 | 3 / 8 / 12 | A medir | 0,010 / 0,040 | Bosch CI; placa e cabos pendentes | LOW |
| P04-02 | P04 | T1592, chave e condicionamento | 3V3_PERIF | 3,3 | 6 / 25 / 39 | A medir | 0,020 / 0,129 | Hipótese 3,3 V; verificar SKU, duty e migração 5 V | LOW |
| P04-03 | P04 | LDR, divisor e ADC | 3V3_PERIF | 3,3 | 1 / 2 / 4 | A medir | 0,003 / 0,013 | Envelope de projeto a calibrar | LOW |
| P05-01 | P05 | Duas DS18B20 e pull-up 1-Wire | 3V3_PERIF | 3,3 | 3 / 7 / 12 | A medir | 0,010 / 0,040 | Analog Devices CI; sondas e extensão pendentes | MEDIUM |
| P05-02 | P05 | Sensor ambiente DHT11 e módulo | 3V3_PERIF | 3,3 | 2 / 5 / 8 | A medir | 0,007 / 0,026 | A confirmar módulos e tensão em lote | LOW |

## Consolidação por central

I(entrada) = I(5 V DevKit e direto) + 3,3 × I(periférico 3,3 V) ÷ [V(entrada do buck) × η]. Cargas 3,3 V do SoC estão incluídas no envelope de entrada da própria DevKit. Modelo usa η = 80% e 5,00 V nominais. A coluna de estresse usa 4,60 V no buck e a mesma hipótese de eficiência. Se a faixa admissível de qualquer carga de 5 V exigir tensão maior, o limite de toda a arquitetura sobe e a perda de percurso deve ser reduzida. O ramo 12 V é externo e contabilizado à parte.

| Perfil | 3,3 V periférico típico/ativo/pico (mA) | 5 V entrada típico/ativo/pico (A) | Pico a 4,60 V (A) | Pico de estresse +25% (A) | Margem sobre 3 A após reserva (A) |
|---|---|---|---:|---:|---:|
| COMUM | 65 / 190 / 360 | 0,179 / 0,452 / 0,857 | 0,883 | 1,104 | 1,896 |
| P01 | 70 / 200 / 375 | 0,193 / 0,530 / 0,974 | 1,001 | 1,252 | 1,748 |
| P02 | 70 / 205 / 385 | 0,183 / 0,464 / 0,878 | 0,905 | 1,132 | 1,868 |
| P03 | 85 / 250 / 460 | 0,295 / 0,741 / 1,290 | 1,323 | 1,653 | 1,347 |
| P04 | 75 / 225 / 415 | 0,187 / 0,481 / 0,902 | 0,932 | 1,165 | 1,835 |
| P05 | 70 / 202 / 380 | 0,183 / 0,462 / 0,874 | 0,901 | 1,126 | 1,874 |

Em P03, potência nominal estimada da entrada no pico = 5 × 1,290 ≈ 6,45 W; pico do barramento periférico = 3,3 × 0,46 ≈ 1,52 W e perdas do buck em η = 80% ≈ 0,38 W. A queda linear estimada no regulador da DevKit para uma hipótese de 0,45 A em U2 é (5−3,3) × 0,45 ≈ 0,77 W; medir antes de julgar temperatura. A eFuse de 28 mΩ em 1,29 A dissipa cerca de 47 mW em condução e a situação de falha é mais crítica. Chave/jack/condutores com classe alvo ≥3 A DC e verificação separada de temperatura e queda. O ramo P01 permanece em 12 V, com aproximadamente 10,2 W para a válvula em regime se 0,85 A for confirmado. Margem nesse ramo fica condicionada ao driver, regime e partida.

O pico histórico de 1,39 A continua como um ponto de ensaio. A matriz V2 troca as alocações e torna explícita a conversão. Ensaiar estágio de partida e degraus sob carga a pelo menos o envelope calculado e o ponto histórico, sem ultrapassar a capacidade de qualquer componente na configuração de teste. [Plano](PLANO_QUALIFICACAO_BANCADA.md) · [Cabos](DIMENSIONAMENTO_CABOS.md)
