# Orçamento GPIO V2

Referência DevKitC-1 v1.1 N16R8 com 36 GPIO expostos. Reserva: memória octal GPIO35–37 (3), strapping GPIO0/3/45/46 (4), USB nativo GPIO19/20 (2), bridge UART GPIO43/44 (2), RGB da placa GPIO38 (1). Restam **24 candidatos**, meta de no máximo **22** alocados. A placa real e o módulo determinam funções, pinos expostos, ADC, disponibilidade de captura, pinos de boot e uso de clock/periféricos. Lista de restrições, sem pinagem de projeto. [Espressif DevKitC-1 v1.1](https://documentation.espressif.com/esp-dev-kits/en/latest/esp32s3/esp32-s3-devkitc-1/user_guide_v1.1.html) · [Diretrizes Espressif](https://docs.espressif.com/projects/esp-hardware-design-guidelines/en/latest/esp32s3/schematic-checklist.html)

| Perfil | Base + funções | Uso | Folga bruta | Folga após reserva de 2 |
|---|---|---:|---:|---:|
| Comum | SPI compartilhado 7, I²C 2, RGB 3, falha 1, botões 2 | 15 | 9 | 7 |
| P01 | Base + ADC solo 1 e comando fail-off 1. Habilitação física derivada do circuito, sem GPIO separado | 17 | 7 | 5 |
| P02 | Base, AHT20 e BH1750 no I²C comum | 15 | 9 | 7 |
| P03 | Base + Trigger, Echo, 3 seletores, habilitação de seleção e OE do PCA9685 | 22 | 2 | 0 |
| P04 | Base + 2 ADC, T1592 e LDR, e uma chave de excitação do T1592. BME280 no I²C | 18 | 6 | 4 |
| P05 | Base + 1-Wire e DHT11 | 17 | 7 | 5 |

P03 A direto usa 26 com OE e PCA9685, acima de 24. Se a placa real reduzir margem, migrar seletor estático para lógica auxiliar ou escolha de arquitetura diferencial, preservando captura temporal por hardware e habilitação segura. Backlight fixo no orçamento. Controle dedicado de brilho, segundo SPI, feedback P01, potenciômetros, interrupção RTC e funções adicionais precisam de nova contagem. No P03 nenhuma nova função direta cabe dentro da reserva de dois. Para avançar, conferir ADC considerando Wi-Fi e utilizar canal e atenuação calibráveis, periférico RMT RX disponível e integridade das duas UART/USB da variante. [Barramentos](../architecture/BARRAMENTOS.md)
