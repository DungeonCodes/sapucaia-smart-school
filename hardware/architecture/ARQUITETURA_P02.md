# P02 · Conforto ambiental

**PROPOSTO — GATE-003.** Envelopes documentais com validação no piloto.

AHT20 em 0x38 e BH1750 em 0x23 ou 0x5C compartilham I²C a 3,3 V. Propor conjunto sensorial único externo com cabo de quatro vias: 3,3 V, GND, SCL, SDA. A separação com dois cabos permanece o orçamento-base de passagens até validar conjunto, subida, interferência e posição. Pull-ups em 3,3 V com resistência equivalente medida e extensão diferencial apenas se ensaio justificar. [Barramentos](BARRAMENTOS.md)

Suporte impresso S09 com circulação de ar pelo AHT20, proteção contra toque, alívio de tração e distanciamento de calor da central e do próprio LED da placa. Reservar janela de visão do BH1750 sem sombras ou reflexos dominantes e comparar lux com etalon. Dependendo da posição, o compromisso térmico/luminoso favorece separar os módulos. Evitar caixa fechada para o AHT20 e manter o perfil sem captação de áudio. Qualificar comparação com ambiente de referência, queda de alimentação, remoção e comportamento de cabo interrompido. [AHT20 fabricante](https://www.aosong.com/userfiles/files/media/AHT20%20%E8%8B%B1%E6%96%87%E7%89%88%E8%AF%B4%E6%98%8E%E4%B9%A6%20A0%2020201222.pdf) · [Requisitos](../../docs/requirements/REQ_P02_CONFORTO_AMBIENTAL.md)
