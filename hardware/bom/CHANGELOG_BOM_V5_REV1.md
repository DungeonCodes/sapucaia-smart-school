# Alterações da BOM V5 REV1

Base preservada em [BOM V5 candidata](BOM_V5_CANDIDATA.csv). As 72 linhas anteriores foram mantidas como trilha, incluindo exclusões e alternativas sem quantidade de compra. Entraram 8 IDs. Registros de origem conservam o vínculo com a V4.

| ID | Modelo anterior | Modelo REV1 | C anterior → REV1 | D anterior → REV1 | Motivo ou validação |
| --- | --- | --- | --- | --- | --- |
| A15 | Mean Well GST18A05-P1J | Fonte 5 V/3 A P4 | 10 → 10 | 10 → 10 | Fonte econômica candidata. Alternativa Mean Well fora da soma. Sem corte do cabo. |
| V5-CA | IEC C7 conforme variante e tomada | IEC C7 conforme variante e tomada | 10 → 0 | 10 → 0 | Vinculado à Mean Well, se cabo IEC C7 não incluso. A fonte 3509 é de tomada com cabo DC integrado. |
| V5-PROT | TPS25947 ou arranjo dimensionado com fusível | TPS25947 ou arranjo dimensionado com fusível | 10 → 10 | 10 → 10 | A19 histórico não transposto |
| A18 | Chave com capacidade DC documentada | V1D1S00B-00000-000 | 10 → 10 | 10 → 10 | Seccionamento geral separado de M12. |
| A16 | P4 fêmea com borne | L721A | 10 → 10 | 10 → 10 | Adaptador de borne anterior fica como referência de bancada, sem adicionar ao cenário principal. |
| A14 | KRE 3 vias | KRE 3 vias | 30 → 0 | 30 → 0 | Bornes auxiliares separados, somente se a proteção/distribuição exigir. Não repetir bornes da expansão. |
| A02 | Fenolite 7×9 cm, candidata | Fenolite 7×9 cm para orçamento | 10 → 10 | 10 → 10 | Não substitui a placa de expansão; quantidade condicional para comparação. |
| V5-FIX | Suportes isolantes e par de headers/soquetes da DevKit | Suportes, espaçadores e retenção | 10 → 10 | 10 → 10 | Não repetir soquetes previstos na placa de expansão. Desenvolvimento mecânico futuro. |
| A23 | Terminais, fiação e termo-retrátil dimensionados | Condutores, terminais, termo-retrátil e fixações | 10 → 10 | 10 → 10 | Vermelho 5 V, preto GND; demais tensões/sinais etiquetados. Bitolas e metragens no GATE-003. |
| V5-IF | Conector de painel e alívio de tração por perfil | Conexão elétrica de painel ou conexão interna polarizada | 10 → 10 | 10 → 10 | Papel elétrico; exclui prensa-cabos, tampões e P4 da alimentação. |
| V5-P02-TH | SHT30 MW-SHT30-I2C com sonda IP44 | AHT20 I²C | 2 → 2 | 2 → 2 | Uma unidade por equipe. Sem captação de áudio. |
| V5-P03-PWM | PCA9685 16 canais 010-0113 | PCA9685 16 canais | 2 → 2 | 2 → 2 | 1 por equipe P03, total 2. Canais 0–14 RGB e canal 15 reserva. |
| V5-P03-PASS | PG7 candidato | PG7 candidato | 20 → 20 | 20 → 20 | Exatamente 2 por lixeira no orçamento de abrigos com duas interfaces, 10 no piloto completo e 20 em C. Não repetir nas entradas da central. Regime de cabo combinado pode reduzir para 1 por abrigo após gabarito. |
| R07 | Mean Well GST18A05-P1J | Fonte 5 V/3 A P4 | 0 → 0 | 1 → 1 | Uma reposição no cenário D, vinculada à fonte aprovada após o piloto. |
| A15-ALT | — | GST18A05-P1J | — → 0 | — → 0 | — |
| V5-P02-SHT-ALT | — | SHT30 MW-SHT30-I2C IP44 | — → 0 | — → 0 | — |
| V5-ESP-EXP | — | Expansão com bornes ESP32-S3 44 pinos | — → 10 | — → 10 | 1 por central. Bornes e conexões da expansão não são adicionais. |
| V5-POWER-DIST | — | 221-415 cinco vias de um potencial | — → 10 | — → 10 | 1 conjunto = 2 WAGO 221-415, 1 por potencial. Preço do par. |
| V5-CABLE-GLAND | — | CH-M12-6.5-C | — → 30 | — → 30 | Base específica por perfil e P03 combinado. Sem garantia de que o M12 sirva a todos os cabos. |
| V5-CABLE-GLAND-R | — | CH-M12-6.5-C | — → 0 | — → 3 | 10% de 30 entradas centrais, provisório. Distribuir pela família escolhida. |
| V5-CABLE-PLUG | — | EVSG 12/16/20 LG + vedação | — → 0 | — → 0 | Zero na furação específica. Vinte na hipótese universal 5 posições/central com P03 combinado. |
| V5-P4-BANC | — | P4 com borne | — → 0 | — → 0 | Preservado como alternativa sem custo novo nos cenários. |

O PG7 dos abrigos de lixeiras continua identificado como V5-P03-PASS. A REV1 acrescenta a família de entradas das centrais em V5-CABLE-GLAND e a reserva em V5-CABLE-GLAND-R. Os pontos pertencem a faces e equipamentos diferentes. A alternativa de tampa universal mantém V5-CABLE-PLUG fora do subtotal-base. P02 permanece livre de áudio e P05 conserva o escopo de aquisição de eletrônicos.

O cabo CA da alternativa GST18A05-P1J foi corrigido para IEC C13 com terra. Quantidade zero na configuração-base 3509. [Ficha Mean Well](https://www.meanwell.com/Upload/PDF/gst18a/gst18a-spec.pdf)
