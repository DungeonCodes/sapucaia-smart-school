# 09 · P04 · Estação meteorológica

**CONCEITUAL · NÃO HOMOLOGADO · PENDENTE DE MEDIÇÕES FÍSICAS.** T1592 fornece nível calibrado de 0 a 100%.

```mermaid
flowchart LR
    N0["ESP32"]
    N1["I²C BME280"]
    N2["ADC T1592"]
    N3["Chave de excitação"]
    N4["ADC de LDR"]
    N5["Abrigo ventilado"]
    N0 --> N1
    N0 --> N2
    N0 --> N3
    N3 --> N2
    N0 --> N4
    N1 --> N5
```

[SVG editável](09-P04_METEOROLOGICA.svg)
