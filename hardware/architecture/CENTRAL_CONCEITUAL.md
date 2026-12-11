# Central conceitual

**CONCEITUAL — NÃO HOMOLOGADA.** A arquitetura híbrida aprovada em conceito padroniza as dez centrais e conecta os periféricos conforme o perfil P01 a P05. O mesmo conceito suporta diferentes aberturas e chicotes.

## Arquitetura

```mermaid
flowchart LR
    S["Fonte externa 5 V / 3 A"] --> P["P4 de painel"]
    P --> X["Proteção e interruptor DC"]
    X --> D["Distribuição em paralelo"]
    subgraph K["Gabinete Steck de tampa transparente"]
        D --> E["Expansão ESP32-S3 com ESP32 removível"]
        E --> U["ST7735, microSD, RTC, botões e indicadores"]
        E --> C["Interfaces e eventual placa auxiliar"]
        C --> G["Conectores internos e prensa-cabos / tampões"]
    end
    G --> F["Ramais P01 a P05"]
```

## Distribuição

```mermaid
flowchart TB
    J["P4 de painel"] --> Q["Proteção e seccionamento, ordem pendente"]
    Q --> B["+5 V e GND, dois nós separados"]
    B --> E["5 V da expansão e DevKit"]
    B --> P["Periféricos 5 V compatíveis"]
    B --> R["Regulador 3,3 V se necessário"]
    R --> C["Periféricos 3,3 V"]
    W["Fonte externa 12 V P01"] --> V["Ramo da válvula, separado"]
```

Utilizar GND comum onde a interface for não isolada segundo a arquitetura elétrica. Alimentação de 5 V no terminal apropriado da DevKit efetiva. GPIOs operam com níveis lógicos da variante confirmada. A alimentação simultânea USB e fonte fica bloqueada até validar o caminho de energia.

| Perfil | I²C candidato | Endereço de referência | Verificação |
| --- | --- | --- | --- |
| Comum | DS3231 | 0x68 | Pull-ups, eventual EEPROM no módulo e bateria. |
| P02 | AHT20 | 0x38 | Módulo e pull-ups em nível compatível com 3,3 V. Medir sala no exterior da caixa. |
| P02 | BH1750 | 0x23 ou 0x5C | Strap e pull-ups no módulo. |
| P03 | PCA9685 | 0x40 típico, 0x70 All Call se habilitado | Jumper de endereços, alimentação e isolamento do ramo. |
| P04 | BME280 | 0x76 ou 0x77 | ID do chip e strap do módulo. |

Medir pull-ups efetivos em paralelo, capacitância, forma de onda e extensão. Longos ramais podem exigir adaptação distribuída após análise. AHT20 RoboBuilders R$ 47,38 Pix é a referência orçada. Adafruit 4566 com STEMMA QT e módulo combinado Toni AHT20/BMP280 a R$ 21,85 Pix oferecem outras construções. A segunda inclui pressão fora do requisito P02. SHT30 permanece contingência fora do subtotal. Preservar BH1750 e ausência de áudio. [AHT20 RoboBuilders](https://www.robobuilders.com.br/sensor-temperatura-umidade-digital-aht20-alta-precisao-i2c) · [Adafruit 4566](https://www.adafruit.com/product/4566) · [Toni](https://tonieletronica.com/modulo-sensor-aht20-bmp280-temperatura-umidade-pressao-i2c/)

A ficha Aosong AHT20 A0 informa 2,0 a 5,5 V no CI, com 3,3 V recomendado e endereço de 7 bits 0x38. Conferir tensão, pull-ups e erro de medição no módulo efetivo. [Ficha Aosong, seções 2 e 5](https://www.aosong.com/userfiles/files/media/AHT20%20%E8%8B%B1%E6%96%87%E7%89%88%E8%AF%B4%E6%98%8E%E4%B9%A6%20A0%2020201222.pdf)

[SVG editável](CENTRAL_CONCEITUAL.svg) · [Alimentação](../analysis/COMPARATIVO_FONTES.md) · [Gabarito](../analysis/GABARITO_DIMENSIONAL_PRELIMINAR.md)
