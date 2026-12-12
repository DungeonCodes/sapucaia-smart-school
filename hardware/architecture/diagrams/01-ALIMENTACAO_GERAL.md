# 01 · Alimentação geral

**CONCEITUAL · NÃO HOMOLOGADO · PENDENTE DE MEDIÇÕES FÍSICAS.** O 12 V P01 é externo e segue percurso separado.

```mermaid
flowchart LR
    N0["Fonte 5 V / 3 A"]
    N1["P4 de painel"]
    N2["Fusível de respaldo"]
    N3["Chave DC"]
    N4["eFuse reversa/latch"]
    N5["Nós 5 V e GND"]
    N0 --> N1
    N1 --> N2
    N2 --> N3
    N3 --> N4
    N4 --> N5
```

[SVG editável](01-ALIMENTACAO_GERAL.svg)
