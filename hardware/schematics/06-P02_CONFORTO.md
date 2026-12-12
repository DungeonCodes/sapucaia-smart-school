# 06 · P02 · Conforto ambiental

**GATE-004 · revisão A · CONDICIONAL.** Esquema intermediário por redes e terminais. Operações marcadas BLOCKED na tabela exigem solução antes de executar. [SVG editável](06-P02_CONFORTO.svg) · [Ligações por fio](../wiring/LIGACOES_MASTER.md)

| X21 | Nó SB21 | AHT20 | BH1750 |
|---:|---|---|---|
| 1 | 3V3_PER | VCC | VCC |
| 2 | GND | GND | GND |
| 3 | SDA | SDA | SDA |
| 4 | SCL | SCL | SCL |

Alocar 25 mA de alimentação no cenário de perfil. Fixar AHT20 em capuz ventilado, com proteção contra toque e afastado de calor; janela óptica do BH1750 livre, sem efeito de sombra da grade. O BH1750 entra em 0x23 com ADDR baixo, 0x5C como variante registrada, AHT20 permanece 0x38. Rearmar barramento somente quando estiver ocioso. Endereços e pull-ups de ambos os módulos precisam de inspeção. Adotar cabo de quatro vias em 0,22–0,34 mm² inicialmente até 0,50 m após medição, C inicial alvo ≤200 pF no segmento PER, C real por ficha e osciloscópio. No pior trecho demonstrar subida ≤1 µs, VOL compatível com U05 e alimentação mínima. Um prensa-cabo para o conjunto combinado se a capa couber na faixa documentada. Dois ramais I²C podem permanecer conforme resultado. Escopo permanece sem áudio.
