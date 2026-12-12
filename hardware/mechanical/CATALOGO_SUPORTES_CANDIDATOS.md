# Catálogo de suportes candidatos

**PROPOSTO — GATE-003.** Conceitual, sem escala e pendente de medições físicas.

| ID | Peça | Parâmetros a levantar | Material | Fixação | Quantidade piloto/frota ou hipótese |
|---|---|---|---|---|---|
| S01 | Moldura TFT | PCB, área visível, furos, altura, abertura SD | PETG ou ASA | Elevação na base | 1/10 |
| S02 | Base removível | XY útil, torres, profundidade, rigidez | PETG condicional ou chapa isolante | Torres verificadas | 1/10 em alternativa à Steck |
| S03 | Suporte da expansão | PCB, furos, conectores e altura total | PETG ou nylon comercial | Base e espaçadores | 1/10 se dispensar espaçadores comerciais |
| S04 | Berço RTC | PCB, bateria, encaixe e folgas | PETG | Base, retenção periférica | 1/10 |
| S05 | Berço PCA9685 | PCB, furos, conectores, altura | PETG ou ASA | Base, parafusos | 1 por P03 / 2 |
| S06 | Suporte regulador | PCB, furos M2, zona térmica | PETG ou ASA | Base com espaçadores; considerar chapa | 1/10 no cenário padronizado |
| S07 | Berço WAGO | Corpo, alavancas, acesso, tração | PETG/ASA qualificado | Parafuso na base | 2/20 alternativa ao 221-505 |
| S08 | Guias de cabos | Capa, raio de curva, distância e fixação | PETG | Base, presilhas removíveis | 4/40 hipótese |
| S09 | Abrigo P02 | PCB, área óptica, ventilação, cabo | PETG interno, ASA se UV justificar | Berço ventilado e alívio | 1 por P02 / 2 |
| S10 | Suportes por perfil | PCB/sonda, espaço, vedação e tração | Conforme temperatura e uso | Base auxiliar ou abrigo | Até definir circuito e instalação |

Revisão de todos os itens A, estado **PENDENTE DE MEDIÇÃO**, tolerâncias dimensionais por ajuste e corpo de prova. Registrar origem de cada parâmetro como documental, medição física, estimativa ou desconhecida; valores estimados permanecem fora da liberação de fabricação. Dependências comuns: lote, ficha, material, fixadores, volume de abertura e impressão. Confirmar desvios de furo/encaixe em cupom e definir tolerância a partir dessas medições. As quantidades por módulo e perfil não incluem duplicação de suporte impresso quando a fixação comercial for escolhida.

OpenSCAD candidato para peças com furos e cotas parametrizadas, FreeCAD candidato para gabarito e verificação de interferências e conjunto. Registrar no futuro a ferramenta, versão, unidade mm, origem, eixos, revisão da peça, fonte de cada dimensão, tolerâncias, SKU, material, orientação e revisão da ficha do piloto. Usar STEP/arquivo editável e exportar STL apenas após medição e aprovação do desenho. [Modelagem](models/README.md)
