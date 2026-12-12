# 22 · Organização dos chicotes

**CONCEITUAL · NÃO HOMOLOGADO · PENDENTE DE MEDIÇÕES FÍSICAS.** Separar retornos e passagem P01 de 12 V. Deixar folga para manutenção.

```mermaid
flowchart LR
    N0["Base"]
    N1["Rota potência"]
    N2["Rota sinais/ADC"]
    N3["Rota Echo e PWM"]
    N4["Presilhas e etiquetas"]
    N5["Alívio e saídas"]
    N0 --> N1
    N0 --> N2
    N0 --> N3
    N1 --> N4
    N2 --> N4
    N3 --> N4
    N4 --> N5
```

[SVG editável](22-ORGANIZACAO_CHICOTES.svg)
