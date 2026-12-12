# 06 · P01 · Irrigação

**CONCEITUAL · NÃO HOMOLOGADO · PENDENTE DE MEDIÇÕES FÍSICAS.** Com o 5 V ausente o comando fail-off retira a habilitação do 12 V.

```mermaid
flowchart LR
    N0["Sensor de solo"]
    N1["ADC condicionado"]
    N2["ESP32 5 V"]
    N3["Comando fail-off"]
    N4["Driver + supressão"]
    N5["Válvula NF 12 V"]
    N6["Fonte 12 V externa"]
    N0 --> N1
    N1 --> N2
    N2 --> N3
    N3 --> N4
    N4 --> N5
    N6 --> N4
```

[SVG editável](06-P01_IRRIGACAO.svg)
