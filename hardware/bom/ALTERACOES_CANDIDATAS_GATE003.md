# Alterações candidatas do GATE-003

A BOM V5 REV1 permanece referencial. As alterações abaixo são propostas para a executiva no GATE-004A, sem mudar as linhas originais.

| Função REV1 | Proposta da engenharia | Dependência |
|---|---|---|
| A15 / A15-ALT | Manter 3509 e Mean Well como alternativa qualificada; confirmar fonte 12 V do P01 separada. | Ensaios A1/A2/A6. |
| V5-PROT / A16 / A18 | Manter funções. Especificar fusível de respaldo, interruptor DC, eFuse, corte reverso e jack adequado ao plugue/ambiente. | Envelope, curvas e furação. |
| V5-POWER-DIST | Manter dois 221-415. Acrescentar dois suportes 221-505 e posição de distribuição por ramo. | Montagem ou alternativa S07. |
| V5-REG | Revisar 2 da REV1 para 10 se a regulação periférica padronizada for aprovada. | Ensaio D24V22F3, custo e disponibilidade. |
| V5-FIX, A23, C04 | Detalhar base, espaçadores, fixadores, chicotes e identificação pela BOM mecânica. | Equivalências por matriz, sem somar opções de mesma função. |
| A02 | Manter reserva de placa auxiliar; estudar duas menores, 7×9 ou 9×15 após esquema. | Layout, potência e gabarito. |
| V5-P03-SEL/DRV/RGBC, P03-04 | Seleção síncrona, captura no ESP32, OE e 8 vias por lixeira como alternativa-base. | Condicionamento, geometria, duração e falhas. |
| V5-CABLE-GLAND, V5-P03-PASS | Manter 30 ativos de central na hipótese combinada, 3 de reserva e abrigos P03 em escopo próprio. | Capa, comprimento, recorte e ensaio. |

[BOM mecânica candidata](BOM_MECANICA_CANDIDATA.md) · [Cenários REV1](CENARIOS_AQUISICAO_V5_REV1.md)
