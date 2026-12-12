# BOM mecânica candidata · GATE-003

**Proposta de dimensionamento, preços consultados em 11/12/2026.** Quantidades por perfil estão identificadas. Valores Pix quando indicado, sem frete. Traço corresponde a preço BRL indisponível. Cada fornecedor define embalagem, SKU e disponibilidade. O [CSV canônico](BOM_MECANICA_CANDIDATA.csv) utiliza UTF-8 e ponto e vírgula.

| ID | Componente | Modelo · função | Central | 10 centrais | Reserva | Preço unit. BRL | Fornecedor | Status |
|---|---|---|---:|---:|---:|---:|---|---|
| MC01 | Base removível | Steck S000055 · Bandeja do conjunto | 1 | 10 | 0 | 47,69 | [Dimensional](https://www.dimensional.com.br/placa-montagem-p-caixa-234x174mm-s000055-steck/p) | CONDICIONAL |
| MC02 | Base isolante local/impressa | S02, chapa ou PETG · Alternativa à base original | 1 | 10 | 0 | — | [Oficina interna](../mechanical/BASE_INTERNA_REMOVIVEL.md) | ALTERNATIVA |
| MC03 | Moldura de display | S01 elevável · Fixar PCB e alinhar imagem | 1 | 10 | 1 | — | [Oficina interna](../mechanical/FIXACAO_DISPLAY.md) | CONDICIONAL |
| MC04 | Suporte original WAGO | 221-505 · Prender WAGO na base | 2 | 20 | 2 | — | [Newark](https://www.newark.com/pt-BR/wago/221-505/mounting-carrier-white-5cond-tb/dp/49AC7143) | CONDICIONAL |
| MC05 | Suporte alternativo WAGO | 221-500 ou S07 · Parafuso, DIN 35 ou berço ensaiado | 2 | 20 | 2 | — | [WAGO ou oficina](https://www.wago.com/br/bornes-e-conectores-de-instalacao/base-de-montagem/p/221-500) | ALTERNATIVA |
| MC06 | Espaçador nylon M3 | 941004, 6 mm F/F · 12 posições TFT/expansão/auxiliar de referência | 12 | 120 | 12 | 0,80 | [4hobby](https://www.4hobby.com.br/produto/espacador-plastico-nylon-isolante-6mm-m3-femeafemea.html) | CONDICIONAL |
| MC07 | Parafuso nylon M3 | M3×5 mm · Dois por espaçador MC06 | 24 | 240 | 24 | 0,60 | [4hobby](https://www.4hobby.com.br/produto/parafuso-plastico-nylon-isolante-m3x5mm.html) | CONDICIONAL |
| MC08 | Arruela de nylon M3 | 05814, Ø8 × 1 mm · Afastamento em face de PCB quando aplicável | 12 | 120 | 12 | 0,891 | [Usinainfo](https://www.usinainfo.com.br/arruela-plastica/arruela-plastica-em-nylon-m3-x-8mm-x-1mm-kit-com-10-unidades-2558.html) | CONDICIONAL |
| MC09 | Fixação M2/M2,5 | Espaçador isolante, dois parafusos e arruela · RTC e buck: quatro posições por central | 4 | 40 | 4 | — | [A cotar](../mechanical/FIXACAO_PLACAS.md) | CONDICIONAL |
| MC10 | Fixação do PCA9685 | Espaçador isolante e parafusos/S05 · Quatro posições por central P03 | 4 | 8 | 1 | — | [A cotar ou oficina](../mechanical/FIXACAO_PLACAS.md) | CONDICIONAL |
| MC11 | Fixadores bandeja + WAGO | Parafusos, arruelas e porcas por amostra · Até quatro posições de bandeja e dois suportes | 6 | 60 | 6 | — | [A cotar](../mechanical/FIXACAO_WAGO.md) | CONDICIONAL |
| MC12 | Porca de nylon M3 | RB One 0230086 · Contingência em união passante | 0 | 0 | 0 | 1,848 | [Lister](https://www.lister.com.br/modelismo/porcas/porca-de-nylon) | ALTERNATIVA |
| MC13 | Inserto roscado latão | 3ZK M3 · Rosca em peça impressa, se qualificada | 0 | 0 | 0 | 0,5605 | [3ZK](https://3zk.com.br/produto/insertos-de-rosca-m3-kit-100/) | ALTERNATIVA |
| MC14 | Abraçadeira nylon | ANY2310, 2,5×100 mm · Organizar chicotes | 6 | 60 | 6 | 0,043 | [Unicaserv](https://www.unicaserv.com.br/infra-estrutura/abracadeiras/abracadeira-de-nylon-2-5mm-x-100mm-preta-cento) | CONDICIONAL |
| MC15 | Base aparafusável/guia | MB3 151-28359 ou S08 · Fixar e aliviar chicotes | 4 | 40 | 4 | — | [HellermannTyton ou oficina](https://www.hellermanntyton.com/pt/produtos/bases-para-abracadeiras/mb3/151-28359) | CONDICIONAL |
| MC16 | Suportes impressos restantes | S03–S06, S09 e S10 · Suportar módulos e ambiente P02 | por perfil | por perfil | — | — | [Oficina interna](../mechanical/CATALOGO_SUPORTES_CANDIDATOS.md) | CONDICIONAL |
| MC17 | Filamento PETG | 3D Fila PETG XT Preto 1,75 mm · Material de fabricação | a medir | a medir | — | 89,90 | [3D Fila](https://3dfila.com.br/produto/filamento-petg-preto/?attribute_pa_quantidade=1kg) | CONDICIONAL |
| MC18 | Material de base isolante | Chapa técnica usinada · Contingência para base removível | 1 | 10 | 0 | — | [A cotar](../mechanical/BASE_INTERNA_REMOVIVEL.md) | ALTERNATIVA |
| MC19 | Isolamento e identificação | Termo-retrátil/etiquetas/presilhas · Proteção e manutenção | 1 | 10 | 1 | — | [A cotar](../analysis/DIMENSIONAMENTO_CABOS.md) | CONDICIONAL |
| MC20 | Vedação de entradas | Metaltex CH + tampões por perfil · Prensa-cabos e fechamento | 2–5 | 30 | 3 | 2,60 | [Eletrolico](https://www.eletrolico.com.br/prensa-cabos-e-tampoes/prensa-cabo-m12x1-5-3-6-5mm-cz) | JA_REV1 |

## Custo e embalagem

- **Parcial por central** — 47,69 base + 12 × 0,80 espaçadores + 24 × 0,60 parafusos + 12 × 0,891 arruelas + 6 × 0,043 abraçadeiras = **R$ 82,64 rateados**. Considera um cenário provisório de 12 pontos M3. Caixa, placa auxiliar eletrônica e vedação já constam na REV1.
- **Parcial para dez** — **R$ 826,40 rateados**, ou **R$ 828,12** para as embalagens mínimas desses itens. Com as reservas preliminares orçadas para nylon, arruelas e abraçadeiras, o desembolso conhecido seria **R$ 869,94**. No piloto isolado, **R$ 93,81** pelas embalagens, antes de frete.
- **WAGO** — Dois suportes por central. Preço anunciado em dólares, sob encomenda: **US$ 3,46** para dois ou **US$ 30,60** para vinte na faixa ≥10. Mantido à parte do subtotal em reais, com câmbio, tributos e frete por levantar.
- **Impressão** — Custo de filamento = massa fatiada em g ÷ 1.000 × R$ 89,90/kg. Incluir suportes de impressão, perdas/rejeições, tempo de máquina e montagem, energia medida (kWh × tarifa), fixadores e insertos quando aplicáveis. Não imputar valor a massa ou tempo antes de modelo e fatiamento.
- **Impacto REV1** — R$ 5.150,10 conhecidos em C + R$ 826,40 rateados = **R$ 5.976,50** parciais. A soma exclui os itens sem preço, acessórios importados, serviços, frete e alternativas. V5-FIX, A23 e C04 têm funções já reservadas, com escopo agora detalhado; consolidar uma vez na executiva. Prensa-cabos, displays, gabinete e bornes com valor existente permanecem na soma original.

Rastreie o preço unitário de referência à condição da oferta e revise a disponibilidade antes de planejar a compra. Catálogo de suportes e controle da folga dependem de medição do piloto. [Matriz mecânica](../mechanical/MATRIZ_FIXACAO_MECANICA.md)
