# Mapa GPIO master · revisão A

**CONDICIONAL ao ESP32-S3-DevKitC-1 v1.1 oficial, módulo ESP32-S3-WROOM-1-N16R8.** Numeração física J1/J3 da Espressif. O nome do borne da expansão só pode substituir o terminal da referência após ensaio de continuidade e orientação. O mapa inclui todas as posições numeradas de GPIO0 a GPIO48, inclusive números ausentes e GPIO fora dos headers. Perfil significa aplicação exclusiva de uma central; o núcleo comum permanece igual. [Guia Espressif · Header Block](https://docs.espressif.com/projects/esp-dev-kits/en/latest/esp32s3/esp32-s3-devkitc-1/user_guide_v1.1.html) · [CSV UTF-8](MAPA_GPIO_MASTER.csv) · [Contrato](HARDWARE_CONTRACT.json)

| GPIO | Header | Sinal | Perfil/uso | Direção | Lógica | Inicial | Pull | Periférico | Restrição |
|---:|---|---|---|---|---|---|---|---|---|
| 0 | J3.14 | STRAP_BOOT | MANUTENCAO | sem ligação nova | conforme DevKit | original da placa | sem adição | BOOT, circuito original | preservar |
| 1 | J3.4 | SOLO_ADC | P01 | IN | 3,3 V DEV | entrada passiva | PD via divisor | ADC1_CH0 | ≤3,0 V no nó |
| 1 | J3.4 | ECHO_RMT_N | P03 | IN | 3,3 V DEV | alto; captura bloqueada pela sequência | PU 47 kΩ DEV | RMT RX / U34 | recebe pulso invertido |
| 1 | J3.4 | NIVEL_ADC | P04 | IN | 3,3 V DEV | entrada passiva | PD via divisor | ADC1_CH0 | faixa e curva por amostra |
| 1 | J3.4 | ONEWIRE_DQ | P05 | IO_OD | 3,3 V DEV | alto, barramento ocioso | PU 4,7 kΩ DEV | 1-Wire temporizado futuro | duas sondas, mesma rede |
| 2 | J3.5 | RGB_ARM_HEARTBEAT | P03 | OUT | 3,3 V DEV | baixo, OE desabilitado | PD 47 kΩ | GPIO / U36 e Q36 | pulso só com I²C válido |
| 2 | J3.5 | LDR_ADC | P04 | IN | 3,3 V DEV | entrada passiva | 10 kΩ no divisor | ADC1_CH1 | sensibilidade a calibrar |
| 2 | J3.5 | DHT11_DATA | P05 | IO_OD | 3,3 V DEV | alto | PU 10 kΩ DEV | GPIO temporizado | sem pull-up para 5 V |
| 3 | J1.13 | STRAP_JTAG | RESERVADO | sem ligação nova | conforme DevKit | original da placa | sem adição | strapping de origem JTAG | preservar |
| 4 | J1.4 | LED_LOCAL_R | COMUM | OUT | 3,3 V DEV | apagado | PD 47 kΩ | LEDC / 680 Ω | LED cátodo comum |
| 5 | J1.5 | LED_LOCAL_G | COMUM | OUT | 3,3 V DEV | apagado | PD 47 kΩ | LEDC / 390 Ω | LED cátodo comum |
| 6 | J1.6 | LED_LOCAL_B | COMUM | OUT | 3,3 V DEV | apagado | PD 47 kΩ | LEDC / 390 Ω | LED cátodo comum |
| 7 | J1.7 | LED_FALHA | COMUM | OUT | 3,3 V DEV | apagado | PD 47 kΩ | GPIO / 680 Ω | indicação local |
| 8 | J1.12 | TFT_RST_N | COMUM | OUT | 3,3 V DEV | baixo, reset | PD 47 kΩ | GPIO / U03 | 3V3_PER via buffer |
| 9 | J1.15 | TFT_DC | COMUM | OUT | 3,3 V DEV | baixo | PD 47 kΩ | GPIO / U03 | 3V3_PER via buffer |
| 10 | J1.16 | TFT_CS_N | COMUM | OUT | 3,3 V DEV | alto, inativo | PU 10 kΩ | SPI2 / U03 | CS exclusivo TFT |
| 11 | J1.17 | SPI_MOSI | COMUM | OUT | 3,3 V DEV | baixo | PD 47 kΩ | SPI2 / U03 | comum TFT/SD |
| 12 | J1.18 | SPI_SCK | COMUM | OUT | 3,3 V DEV | baixo, modo 0 de partida | PD 47 kΩ | SPI2 / U03 | comum TFT/SD |
| 13 | J1.19 | SPI_MISO | COMUM | IN | 3,3 V DEV | baixo se ocioso | PD 47 kΩ no lado DEV | SPI2 / U04 | SD selecionado, TFT SDO aberto |
| 14 | J1.20 | SD_CS_N | COMUM | OUT | 3,3 V DEV | alto, inativo | PU 10 kΩ | SPI2 / U03 | CS exclusivo microSD |
| 15 | J1.8 | BTN_A_N | COMUM | IN | 3,3 V DEV | alto | PU 10 kΩ | GPIO | botão para GND |
| 16 | J1.9 | BTN_B_N | COMUM | IN | 3,3 V DEV | alto | PU 10 kΩ | GPIO | botão para GND |
| 17 | J1.10 | I2C_SDA | COMUM | IO_OD | 3,3 V DEV | alto | PU 4,7 kΩ DEV | I²C0 / U05 | segmentos DEV/PER |
| 18 | J1.11 | I2C_SCL | COMUM | IO_OD | 3,3 V DEV | alto | PU 4,7 kΩ DEV | I²C0 / U05 | 100 kHz inicial |
| 19 | J3.20 | USB_DM | MANUTENCAO | sem ligação nova | conforme DevKit | original da placa | sem adição | USB nativo D− | preservar |
| 20 | J3.19 | USB_DP | MANUTENCAO | sem ligação nova | conforme DevKit | original da placa | sem adição | USB nativo D+ | preservar |
| 21 | J3.18 | VALVULA_CMD | P01 | OUT | 3,3 V DEV | baixo, válvula desenergizada | PD 47 kΩ | GPIO / Q11 e U11 | opto separa 12 V |
| 21 | J3.18 | TRIG_CMD | P03 | OUT | 3,3 V DEV | baixo | PD 4,7 kΩ | GPIO ou RMT TX | saída 5 V só após decodificação habilitada |
| 21 | J3.18 | NIVEL_EN | P04 | OUT | 3,3 V DEV | baixo, alimentação desligada | PD 47 kΩ | GPIO / U41 | chave de carga |
| 22 | — | FORA_HEADERS_22 | INDISPONIVEL | — | — | — | — | numeração ausente no SoC | sem alocação |
| 23 | — | FORA_HEADERS_23 | INDISPONIVEL | — | — | — | — | numeração ausente no SoC | sem alocação |
| 24 | — | FORA_HEADERS_24 | INDISPONIVEL | — | — | — | — | numeração ausente no SoC | sem alocação |
| 25 | — | FORA_HEADERS_25 | INDISPONIVEL | — | — | — | — | numeração ausente no SoC | sem alocação |
| 26 | — | FORA_HEADERS_26 | INDISPONIVEL | — | — | — | — | fora dos headers / domínio SPI0/1 conforme módulo | sem alocação |
| 27 | — | FORA_HEADERS_27 | INDISPONIVEL | — | — | — | — | fora dos headers / domínio SPI0/1 conforme módulo | sem alocação |
| 28 | — | FORA_HEADERS_28 | INDISPONIVEL | — | — | — | — | fora dos headers / domínio SPI0/1 conforme módulo | sem alocação |
| 29 | — | FORA_HEADERS_29 | INDISPONIVEL | — | — | — | — | fora dos headers / domínio SPI0/1 conforme módulo | sem alocação |
| 30 | — | FORA_HEADERS_30 | INDISPONIVEL | — | — | — | — | fora dos headers / domínio SPI0/1 conforme módulo | sem alocação |
| 31 | — | FORA_HEADERS_31 | INDISPONIVEL | — | — | — | — | fora dos headers / domínio SPI0/1 conforme módulo | sem alocação |
| 32 | — | FORA_HEADERS_32 | INDISPONIVEL | — | — | — | — | fora dos headers / domínio SPI0/1 conforme módulo | sem alocação |
| 33 | — | FORA_HEADERS_33 | INDISPONIVEL | — | — | — | — | fora dos headers / domínio SPI0/1 conforme módulo | sem alocação |
| 34 | — | FORA_HEADERS_34 | INDISPONIVEL | — | — | — | — | fora dos headers / domínio SPI0/1 conforme módulo | sem alocação |
| 35 | J3.13 | OCTAL_IO6 | INDISPONIVEL | sem ligação nova | conforme DevKit | original da placa | sem adição | memória octal N16R8 | preservar |
| 36 | J3.12 | OCTAL_IO7 | INDISPONIVEL | sem ligação nova | conforme DevKit | original da placa | sem adição | memória octal N16R8 | preservar |
| 37 | J3.11 | OCTAL_DQS | INDISPONIVEL | sem ligação nova | conforme DevKit | original da placa | sem adição | memória octal N16R8 | preservar |
| 38 | J3.10 | RGB_DEVKIT | RESERVADO | sem ligação nova | conforme DevKit | original da placa | sem adição | LED da placa v1.1, v1.0 usa GPIO48 | preservar |
| 39 | J3.9 | SEL_A0 | P03 | OUT | 3,3 V DEV | baixo | PD 47 kΩ | GPIO / U31 | desabilitar JTAG externo |
| 40 | J3.8 | SEL_A1 | P03 | OUT | 3,3 V DEV | baixo | PD 47 kΩ | GPIO / U31 | desabilitar JTAG externo |
| 41 | J3.7 | SEL_A2 | P03 | OUT | 3,3 V DEV | baixo | PD 47 kΩ | GPIO / U31 | desabilitar JTAG externo |
| 42 | J3.6 | SELECT_ARM | P03 | OUT | 3,3 V DEV | baixo, seleção desabilitada | PD 47 kΩ | GPIO / Q31 | segundo intertravamento: TRIG baixo no boot |
| 43 | J3.2 | UART0_TX | MANUTENCAO | sem ligação nova | conforme DevKit | original da placa | sem adição | bridge USB/UART | preservar |
| 44 | J3.3 | UART0_RX | MANUTENCAO | sem ligação nova | conforme DevKit | original da placa | sem adição | bridge USB/UART | preservar |
| 45 | J3.15 | STRAP_VDD_SPI | RESERVADO | sem ligação nova | conforme DevKit | original da placa | sem adição | strapping de alimentação da memória | preservar |
| 46 | J1.14 | STRAP_BOOT_46 | RESERVADO | sem ligação nova | conforme DevKit | original da placa | sem adição | strapping; sem uso funcional | preservar |
| 47 | J3.17 | MARGEM_GPIO47 | DISPONIVEL | sem ligação nova | conforme DevKit | original da placa | sem adição | sem conexão de projeto; conferir revisão | preservar |
| 48 | J3.16 | MARGEM_GPIO48 | DISPONIVEL | sem ligação nova | conforme DevKit | original da placa | sem adição | sem conexão na v1.1; RGB da v1.0 | preservar |

36 GPIO expostos; excluir 12 usados pela memória, strapping, interfaces de serviço e RGB da DevKit. Restam 24 candidatos. **Comum 15, P01 17, P02 15, P03 22, P04 18, P05 17**. No P03, 47 e 48 ficam livres na v1.1. GPIO48 alimenta o RGB da revisão inicial e não pode ser contado como margem dessa placa. GPIO39–42 usam funções de JTAG externo na referência. Antes de unir a placa P03, comprovar JTAG externo inativo, TRIG em baixo e corte independente da sinalização durante boot, reset e perda da alimentação. [Validação de pinagem](../analysis/VALIDACAO_PINAGEM.md)
