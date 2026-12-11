# Análise econômica preliminar

Valores históricos do cenário B da V4, em reais, sem frete. Central comum R$ 4.290,30, incluindo A23 a cotar. Obrigatórios A–F **R$ 5.348,22 + quatro linhas a cotar**. G opcional soma R$ 53,70. Reposição e bancada somam separadamente R$ 381,65 e R$ 1.066,10. As projeções abaixo não incluem preços atuais, ferramentas não comprovadas no estoque, custos de mão de obra, novas interfaces ou materiais substitutos. [V4 e preços históricos](BOM_V4_CONSOLIDADA.csv)

## Dez maiores impactos históricos

Agrupamento sem sobreposição em que a bancada fica separada da lista de componentes do produto. A bancada como grupo de orçamento representa R$ 1.066,10 e a reserva como grupo R$ 381,65.

| Posição | ID e item de produto | Cálculo | R$ |
| ---: | --- | --- | ---: |
| 1 | A21 Caixa | 10 × 99,00 | 990,00 |
| 2 | M01 ESP32-S3 | 10 × 94,30 | 943,00 |
| 3 | P03-01 Ultrassônico impermeável | 10 × 54,90 | 549,00 |
| 4 | M15 TFT com leitor | 10 × 49,90 | 499,00 |
| 5 | A15 Fonte 5 V | 10 × 46,63 | 466,30 |
| 6 | G-SD microSDHC 8 GB | 10 × 35,00 | 350,00 |
| 7 | G-RTC RTC com bateria | 10 × 22,99 | 229,90 |
| 8 | P04-01 BME280 | 2 × 80,00 | 160,00 |
| 9 | P01-01 Válvula NF | 2 × 51,59 | 103,18 |
| 10 | M03 Ultrassônico didático | 10 × 9,31 | 93,10 |
| | **Total dos dez** | | **4.383,48** |

## Arquiteturas e diferenças rastreáveis

A mantém a distribuição completa, excluindo dois INMP441 por decisão vigente **2 × R$ 35,90 = R$ 71,80**. O subtotal comparável de A fica em **R$ 5.276,42**. Para C, os sete grupos abaixo totalizam R$ 338,40 na V4. O cenário retém quatro DHT11 para comparação, dois LDR, dois sensores de solo e dois relés como referência histórica de custo. Kits de aula podem demandar itens adicionais. Em B, assume-se apenas um indicador discreto de falha entre os indicadores dedicados, com TFT e parada física preservados.

| Grupo | V4, qtd. e valor | C, qtd. e valor | Redução histórica bruta A → C |
| --- | --- | --- | ---: |
| M02 DHT11 | 10 × 7,12 = 71,20 | 4 × 7,12 = 28,48 | 42,72 |
| M03 ultrassônico didático | 10 × 9,31 = 93,10 | 0 instalado = 0,00 | 93,10 |
| M04 LDR | 10 × 0,47 = 4,70 | 2 × 0,47 = 0,94 | 3,76 |
| M05 solo | 10 × 6,79 = 67,90 | 2 × 6,79 = 13,58 | 54,32 |
| M06 relé | 10 × 5,50 = 55,00 | 2 × 5,50 = 11,00 | 44,00 |
| M07 toque | 10 × 2,28 = 22,80 | 0 instalado = 0,00 | 22,80 |
| M10 buzzer | 10 × 2,37 = 23,70 | 0 instalado = 0,00 | 23,70 |
| **Total** | **338,40** | **54,00** | **284,40** |

- **C híbrida** — 5.276,42 − 284,40 = **R$ 4.992,02**. Frente à V4, redução bruta de **R$ 356,20** somando o áudio. Quatro linhas a cotar permanecem.
- **B mínima** — C menos 10 × R$ 0,56 (M09 RGB) e 20 × R$ 0,14 (parte de M11) = **R$ 4.983,62**, com quatro linhas a cotar. Reduz R$ 8,40 sobre C e exige avaliar perda da indicação local padronizada.
- **Bancada** — A01 e A03–A05 somam R$ 191,30 na V4. São candidatos a reaproveitar na bancada. Um eventual abatimento exige estoque e implica custo de chicotes fixos. F01–F05 somam R$ 980,00 históricos. Consumíveis C02–C04 somam R$ 86,10. Nenhum abatimento foi computado.

A23 e P03-02 a P03-04 continuam sem preço, incluindo proteção, conectores e cabo do P03. Alternativas para M15, caixa, fonte, A19 e sensores requerem auditoria de SKU e cotação em GATE próprio. Para padronizar sem duplicar compras, manter SKU e conector por família de perfil, separar módulo P03 do ultrassom de aula e confirmar peças reaproveitáveis em inventário. **As diferenças calculadas são brutas e condicionais.** [Comparativo de arquitetura](../analysis/ANALISE_CENTRAL_COMUM.md)
