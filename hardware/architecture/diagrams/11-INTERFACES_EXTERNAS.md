# 11 · Interfaces externas

**CONCEITUAL · NÃO HOMOLOGADO · PENDENTE DE MEDIÇÕES FÍSICAS.** Separação mecânica impede cruzar tensões. Caminhos funcionais sem pinout.

```mermaid
flowchart LR
    N0["Central"]
    N1["P4 5 V panel"]
    N2["Chave/controle"]
    N3["Conectores de sinais"]
    N4["Prensa-cabos inferiores"]
    N5["Ramo 12 V P01 à parte"]
    N0 --> N1
    N0 --> N2
    N0 --> N3
    N3 --> N4
    N0 -. "interface de comando fail-off" .-> N5
```

[SVG editável](11-INTERFACES_EXTERNAS.svg)
