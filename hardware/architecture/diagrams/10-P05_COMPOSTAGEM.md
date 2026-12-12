# 10 · P05 · Compostagem

**CONCEITUAL · NÃO HOMOLOGADO · PENDENTE DE MEDIÇÕES FÍSICAS.** Alimentação de três fios e identificação de sonda independente.

```mermaid
flowchart LR
    N0["ESP32"]
    N1["1-Wire com pull-up"]
    N2["DS18B20 A"]
    N3["DS18B20 B"]
    N4["DHT11 ambiente"]
    N5["Chicote selado"]
    N0 --> N1
    N1 --> N2
    N1 --> N3
    N0 --> N4
    N2 --> N5
    N3 --> N5
```

[SVG editável](10-P05_COMPOSTAGEM.svg)
