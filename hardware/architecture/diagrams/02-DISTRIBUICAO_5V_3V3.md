# 02 · Distribuição 5 V e 3,3 V

**CONCEITUAL · NÃO HOMOLOGADO · PENDENTE DE MEDIÇÕES FÍSICAS.** Os dois reguladores de 3,3 V têm saídas independentes.

```mermaid
flowchart LR
    N0["WAGO +5 V"]
    N1["DevKit 5 V"]
    N2["Periféricos 5 V protegidos"]
    N3["Buck periférico"]
    N4["3,3 V periférico"]
    N5["WAGO GND comum"]
    N0 --> N1
    N0 --> N2
    N0 --> N3
    N3 --> N4
    N1 --> N5
    N2 --> N5
    N4 --> N5
```

[SVG editável](02-DISTRIBUICAO_5V_3V3.svg)
