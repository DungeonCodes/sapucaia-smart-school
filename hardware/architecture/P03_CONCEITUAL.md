# P03 · Cinco lixeiras cabeadas

**CONCEITUAL — NÃO HOMOLOGADO.** Um módulo PCA9685 por equipe, só no P03. O Eletroparts de R$ 53,19 é referência comercial condicional. VCC lógico alinhado ao barramento de 3,3 V, endereço típico 0x40. Confirmar pull-ups, tipo de saída, corrente por canal e total, dissipação, carga no retorno comum e necessidade de drivers. Uma resistência de limitação por cor de acordo com RGB, corrente de projeto e alimentação. Cátodo comum depende de capacidade de fornecer corrente no arranjo e da polaridade configurada. Separar alimentação dos LEDs da lógica conforme arquitetura, confirmar o propósito e a capacidade do borne de servos. Definir estado escuro seguro na partida e falha, inclusive controle OE, conforme validação. [Ficha NXP PCA9685](https://www.nxp.com/docs/en/data-sheet/PCA9685.pdf) · [Oferta Eletroparts](https://www.eletropartscomponentes.com.br/produto/modulo-driver-servo-pwm16-canais-pca9685/?v=3f53433e0145)

| Lixeira | Canais RGB |
| --- | --- |
| 1 | 0, 1, 2 |
| 2 | 3, 4, 5 |
| 3 | 6, 7, 8 |
| 4 | 9, 10, 11 |
| 5 | 12, 13, 14 |
| Reserva | 15 |

```mermaid
flowchart LR
    E["ESP32 removível"]
    E -->|I²C| P["PCA9685 16 canais"]
    P --> C["Resistores ou drivers conforme corrente"]
    C --> A["RGB 1 a 5, 15 canais"]
    X["5 ultrassônicos cabeados"] --> Y["Nível, seleção e captura temporal de Echo"]
    Y --> E
```

A captura de Echo tem trilha independente do PCA9685. Avaliar aquisição sequencial, janelas de medição, reflexos, zona morta, conversão de nível, interferência, comprimento, proteção por ramal e queda de tensão. Ensaiar o chicote único com PWM e ultrassom simultâneos e comparar com cabos segregados. LED endereçável é contingência. Medir geometria real das lixeiras e manter cabos e conectores originais das sondas. [Matriz de cabos](../analysis/MATRIZ_CABOS_PRENSA_CABOS.md)
