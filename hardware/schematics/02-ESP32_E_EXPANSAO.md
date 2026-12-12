# 02 · ESP32 e expansão

**GATE-004 · revisão A · CONDICIONAL.** Esquema intermediário por redes e terminais. Operações marcadas BLOCKED na tabela exigem solução antes de executar. [SVG editável](02-ESP32_E_EXPANSAO.svg) · [Ligações por fio](../wiring/LIGACOES_MASTER.md)

| Ref. | Terminais e montagem | Regra |
|---|---|---|
| U01 | ESP32-S3-DevKitC-1 v1.1, J1.21 5 V, J1.22 GND e J1.1 3V3_DEV | J1.1 sai da DevKit para TB02. Passar somente as cargas DEV aprovadas. |
| EX01 | Smart Kits TA-ESP32-S3 44 vias com bornes | Continuidade terminal a terminal, sem inferir número pela posição das fileiras. |
| USB01 | USB nativo ou bridge conforme porta original | Desconectar P4 e 12 V e retirar ou isolar eletricamente a DevKit da base. |
| TP01…04 | 5V_DEV, 3V3_DEV, 3V3_PER e GND | Pontos separados; medir sequência, queda, transientes e retorno. |

Os pontos não listados na [folha de GPIO master](../pinout/MAPA_GPIO_MASTER.md) para um perfil ficam sem ligação de projeto. J1.3 EN/RST e GPIO0 de serviço continuam no circuito original. A v1.1 oficial tem RGB em GPIO38 e preserva GPIO48. Confirmar regulador **SGM2212-3.3** da referência pelo esquemático e no lote. O orçamento de 5 V prevê até 0,500 A para a placa antes do deslocamento de cargas pequenas. Transferir até **55 mA** de periféricos de ADC/1-Wire/DHT para 3V3_DEV nos perfis correspondentes mantém o piloto candidato, sujeito à margem térmica do LDO e sem somar a mesma carga duas vezes. Diferença máxima de consumo à entrada no modelo anterior: 55 mA × (1 − 3,3/(4,60×0,80)) ≈ 5,7 mA. P03 mantém as cargas originais em PER salvo consumos dos buffers DEV. Repetir o orçamento após selecionar buffers e SKUs.

Anotar cabos 5 V e GND curtos, isolados e retidos. Não alimentar os ramais por bornes de 3,3 V da expansão além do ramo DEV qualificado. [Espressif v1.1](https://docs.espressif.com/projects/esp-dev-kits/en/latest/esp32s3/esp32-s3-devkitc-1/user_guide_v1.1.html) · [Esquema oficial](https://dl.espressif.com/dl/schematics/SCH_ESP32-S3-DevKitC-1_V1.1_20220413.pdf)
