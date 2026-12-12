# Lista de materiais da CENTRAL

- [CSV canônico](BOM_V4_CONSOLIDADA.csv).
- [Representação Markdown](BOM_V4_CONSOLIDADA.md).
- [BOM V4 original](references/BOM_V4_ORIGINAL.md).
- [Proveniência e hashes](references/BOM_V4_PROVENANCE.md).

O CSV usa UTF-8 e delimitador ponto e vírgula. Preços em reais usam vírgula decimal, conforme a fonte. As colunas em centavos preservam o valor bruto do JSON. Campos vazios indicam valores não registrados ou não aplicáveis. Os valores de cada linha referem-se ao cenário B e excluem frete. `quantidade_base_original` usa a unidade do bloco de origem. `quantidade_piloto_original` é o campo do JSON e pode estar vazio mesmo quando outro cenário deriva uma quantidade.

| Status de recuperação | Uso |
| --- | --- |
| RECUPERADO | Linha preservada com quantidade e valor históricos. |
| CONSOLIDADO | Linha complementada com referências, notas ou preço vinculado a outro ID. |
| DIVERGENTE | Linha com diferença de especificação, escopo, interpretação ou preço histórico registrada no relatório. |
| INCOMPLETO | Linha cujo preço original ainda estava a cotar. |

As categorias da consolidação agrupam por finalidade. O bloco A de origem reúne a central comum e suas peças de alimentação, proteção e montagem. Periféricos ficam com seus perfis, mesmo quando são proteção ou montagem. Sobressalentes e ferramentas continuam em escopos separados. Veja [critérios e limitações](../../outputs/GATE-002A/RELATORIO_RECUPERACAO.md).

## Revisão 1

- [BOM V5 REV1 CSV](BOM_V5_REV1.csv) e [Markdown](BOM_V5_REV1.md).
- [Alterações em relação à candidata](CHANGELOG_BOM_V5_REV1.md).
- [Cotações REV1](COTACOES_V5_REV1.csv) e [cenários A a D](CENARIOS_AQUISICAO_V5_REV1.md).
- [V5 candidata preservada](BOM_V5_CANDIDATA.md).

## GATE-003

- [BOM mecânica candidata](BOM_MECANICA_CANDIDATA.md) e [CSV](BOM_MECANICA_CANDIDATA.csv).
- [Alterações candidatas para a executiva](ALTERACOES_CANDIDATAS_GATE003.md).
