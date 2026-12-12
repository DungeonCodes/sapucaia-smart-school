# 08 · P03 · Cinco lixeiras cabeadas

**CONCEITUAL · NÃO HOMOLOGADO · PENDENTE DE MEDIÇÕES FÍSICAS.** Um ramo de cada vez na captura. O PWM tem 15 canais ativos e um de reserva.

```mermaid
flowchart LR
    N0["ESP32 e RMT RX"]
    N1["Seletor Trigger/Echo"]
    N2["Proteções por ramal"]
    N3["Cinco ultrassônicos"]
    N4["PCA9685 + OE"]
    N5["Drivers RGB"]
    N6["Cinco RGB independentes"]
    N0 --> N1
    N1 --> N2
    N2 --> N3
    N3 --> N1
    N1 --> N0
    N0 --> N4
    N4 --> N5
    N5 --> N6
```

[SVG editável](08-P03_LIXEIRAS.svg)
