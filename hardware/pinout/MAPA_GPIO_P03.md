# Mapa P03 · revisão A

**CONDICIONAL à revisão v1.1 da DevKit oficial.** 22 GPIO alocados, 2 sem atribuição dentro dos 24 candidatos. Fonte: [mapa master](MAPA_GPIO_MASTER.md). As ligações por terminal estão na [tabela executiva](../wiring/LIGACOES_MASTER.md).

| GPIO | Header | Sinal | Perfil/uso | Direção | Lógica | Inicial | Pull | Periférico | Restrição |
|---:|---|---|---|---|---|---|---|---|---|
| 1 | J3.4 | ECHO_RMT_N | P03 | IN | 3,3 V DEV | alto; captura bloqueada pela sequência | PU 47 kΩ DEV | RMT RX / U34 | recebe pulso invertido |
| 2 | J3.5 | RGB_ARM_HEARTBEAT | P03 | OUT | 3,3 V DEV | baixo, OE desabilitado | PD 47 kΩ | GPIO / U36 e Q36 | pulso só com I²C válido |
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
| 21 | J3.18 | TRIG_CMD | P03 | OUT | 3,3 V DEV | baixo | PD 4,7 kΩ | GPIO ou RMT TX | saída 5 V só após decodificação habilitada |
| 39 | J3.9 | SEL_A0 | P03 | OUT | 3,3 V DEV | baixo | PD 47 kΩ | GPIO / U31 | desabilitar JTAG externo |
| 40 | J3.8 | SEL_A1 | P03 | OUT | 3,3 V DEV | baixo | PD 47 kΩ | GPIO / U31 | desabilitar JTAG externo |
| 41 | J3.7 | SEL_A2 | P03 | OUT | 3,3 V DEV | baixo | PD 47 kΩ | GPIO / U31 | desabilitar JTAG externo |
| 42 | J3.6 | SELECT_ARM | P03 | OUT | 3,3 V DEV | baixo, seleção desabilitada | PD 47 kΩ | GPIO / Q31 | segundo intertravamento: TRIG baixo no boot |
