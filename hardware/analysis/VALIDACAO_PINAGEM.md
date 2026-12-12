# Validação da pinagem · revisão A

**Confirmado documentalmente**: referência oficial Espressif DevKitC-1 v1.1, com WROOM-1, combinação N16R8 de 16 MB flash e 8 MB PSRAM octal, 36 GPIO nos headers. O layout oficial v1.1 contém J1/J3 2×22 (passo de contatos 2,54 mm). A placa inicial usa GPIO48 para RGB e a v1.1 muda para GPIO38. A expansão TA-ESP32-S3 comercial anuncia 44 vias, 79 × 70 × 10 mm, fileiras de 23/25,5 mm, quatro pontos de fixação e não fornece comprovação de correspondência por lote. Obter desenho oficial de dimensões e medir largura entre fileiras, PCB e alturas antes do gabarito. [Espressif · Header Block](https://docs.espressif.com/projects/esp-dev-kits/en/latest/esp32s3/esp32-s3-devkitc-1/user_guide_v1.1.html) · [Smart Kits TA-ESP32-S3](https://www.smartkits.com.br/placa-de-expansao-com-bornes-para-esp32-s3-44-pinos)

**Condicional:** continuidade de cada borne à posição oficial com o ESP desenergizado e amostra identificada. Na mesma placa, conferir J1.21/J1.22, trilha de J1.1, interfaces USB, sentido de encaixe, regulador e endereço/estado da placa. O ESP de referência usa 5 V em J1.21 com fonte externa isolada das entradas USB. Core DEV é distinto do buck, inclusive após desligamento.

| Perfil | Usados | Candidatos | Margem |
|---|---:|---:|---:|
| Comum | 15 | 24 | 9 |
| P01 | 17 | 24 | 7 |
| P02 | 15 | 24 | 9 |
| P03 | 22 | 24 | 2 |
| P04 | 18 | 24 | 6 |
| P05 | 17 | 24 | 7 |

[Contrato](../pinout/HARDWARE_CONTRACT.json) e [mapa master](../pinout/MAPA_GPIO_MASTER.md) usam a mesma atribuição. GPIO35–37 da PSRAM, strapping 0/3/45/46, USB 19/20, UART 43/44 e RGB 38 não se sobrepõem aos sinais dos perfis. GPIO47/48 livres na v1.1. Adscrições ADC1 GPIO1/2 de P01/P04 e SDA/SCL, SPI e RMT obedecem às interfaces. Verificar JTAG externo inativo no P03 e manter margem para versão comercial alternativa.

**Pendente de bancada:** estados de boot sob transientes, P03 TRIG e OE, reinicialização, perda do buck, Echo limitado/convertido, resistência de pull-ups, MISO em alta impedância, estados USB e os limiares Analógicos. A ordem física de SK3870 ficou bloqueada até inspeção. Até confirmar, os mapas podem ser usados para planejamento e revisão.
