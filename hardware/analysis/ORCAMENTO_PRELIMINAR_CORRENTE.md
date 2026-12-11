# Orçamento preliminar de corrente

**CONFIRMADO EM DATASHEET** — Espressif reporta pico de TX Wi‑Fi de 340 mA em um modo e condição específicos do SoC. A diretriz de projeto recomenda alimentação de 3,3 V com capacidade de pelo menos 500 mA para a referência SoC. Esses números não são consumo da DevKit completa nem capacidade da sua saída 3,3 V. A fonte 5 V/3 A e a 12 V/2 A são referências de capacidade da V4. [Fontes T01, T03, T04 e L01](../../docs/references/FONTES_TECNICAS_HARDWARE.md)

**ESTIMADO — arquitetura C a 5 V.** Unidades em mA na entrada de 5 V, com referência preliminar conservadora de regulador linear para contribuição dos consumidores a 3,3 V. Rádio em repouso leve/atividade e excursão são hipóteses de projeto. Consumidores de 3,3 V abaixo são subconjuntos deste total, não se somam a ele. Pico é cenário simultâneo de projeto, sem valor de corrente de curto, amostra ou garantia.

| Parcela | Típico estimado | Ativo simultâneo estimado | Envelope de pico estimado |
| --- | ---: | ---: | ---: |
| ESP32, placa, bridge e rádio | 110 | 260 | 500 |
| TFT e backlight | 35 | 60 | 100 |
| SD e interface | 20 | 100 | 200 |
| RTC e interface local | 20 | 45 | 80 |
| Margem para lógica auxiliar e perdas | 15 | 35 | 60 |
| **Base 5 V** | **200** | **500** | **940** |
| Acréscimo P01, solo e acionamento | 15 | 80 | 120 |
| Acréscimo P02, sensores | 5 | 15 | 25 |
| Acréscimo P03, cinco sondas, sinalização e interface | 120 | 300 | 450 |
| Acréscimo P04, sensores de campo e interface | 10 | 35 | 55 |
| Acréscimo P05, sondas e sensor comparativo | 5 | 12 | 20 |

| Perfil | 5 V típico / ativo / pico (mA) | 5 V pico + 25% (A) | Parcela 3,3 V estimada típico / ativo / pico (mA) | Ramo 12 V |
| --- | ---: | ---: | ---: | --- |
| P01 | 215 / 580 / 1.060 | 1,33 | 165 / 415 / 785 | ~0,85 A comercial em regime, só como referência. Partida, regime do lote e potência a medir. Fonte rotulada 2 A. |
| P02 | 205 / 515 / 965 | 1,21 | 165 / 420 / 795 | — |
| P03 | 320 / 800 / 1.390 | 1,74 | 180 / 465 / 870 | — |
| P04 | 210 / 535 / 995 | 1,25 | 170 / 440 / 825 | — |
| P05 | 205 / 512 / 960 | 1,20 | 165 / 417 / 790 | — |

A base de 3,3 V de **160 / 405 / 770 mA** é uma alocação preliminar das parcelas acima, com extrapolação conservadora para ESP32, TFT, SD e lógica. Os acréscimos de 3,3 V de P01–P05 são, respectivamente, 5/10/15, 5/15/25, 20/60/100, 10/35/55 e 5/12/20 mA. Para P03, o saldo permanece no 5 V dos ramais. Se mudar a topologia, recalcular por domínio. A margem de 25% é reserva de comparação, não critério automático para selecionar fusível nem garantia de que os picos foram limitados.

O esquema oficial da DevKitC-1 v1.1 usa SGM2212-3.3 em U2, classificado em 800 mA sob condições da ficha. O envelope de 870 mA do P03 supera essa classificação se todo o domínio de 3,3 V depender de U2. Mesmo abaixo de 800 mA, o limite térmico pode ser determinante. [Fontes T03 e T33](../../docs/references/FONTES_TECNICAS_HARDWARE.md)

**PENDENTES DE MEDIÇÃO** — Perfis reais, energização, TX, cartão durante escrita, brilho máximo, acionamento e desligamento de bobina, cinco ramais do P03, falta em um ramal, queda, ripple, brownout, temperatura da caixa e recuperação. Medir pico e regime no 5 V, 3,3 V e ramo 12 V P01. Validar capacidade dos conectores, interruptor, fiação e proteção independentemente da margem da fonte. [Alimentação e proteção](ANALISE_ALIMENTACAO_PROTECAO.md)
