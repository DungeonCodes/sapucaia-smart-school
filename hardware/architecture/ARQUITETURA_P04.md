# P04 · Estação meteorológica

**PROPOSTO — GATE-003.** Envelopes documentais com validação no piloto.

BME280 a 3,3 V, endereço 0x76/0x77, conferir ID do chip e pull-ups. Colocar em proteção ventilada e sombreada com caminho afastado de fontes de calor e respingos. Monitorar temperatura, umidade e pressão. Condicionar o LDR em divisor/ADC a 3,3 V; selecionar resistência após faixa e calibrar medida relativa. [Ficha Bosch](https://www.bosch-sensortec.com/media/boschsensortec/downloads/datasheets/bst-bme280-ds002.pdf)

T1592 é o sensor de nível. Verificar versão e tensão real do módulo, saída analógica, capilaridade, qualidade da água e corrosão. Candidato a energização intermitente por chave quando tensão, corrente e tempo de estabilização forem conhecidos, com ADC protegido/filtrado e trilha de retorno separada. Ensaio vazio/cheio e intermediários, curva monotônica, repetibilidade, calibração 0–100%, saturação e estado de falha distinto. Prever alimentação de 5 V com adaptação de saída se a versão de 3,3 V for inviável; recalcular a corrente. Três passagens-base, validar cabo do BME280 e o T1592 em umidade. [Auditoria P04](../analysis/ANALISE_P04.md) · [Requisitos](../../docs/requirements/REQ_P04_ESTACAO_METEOROLOGICA.md)
