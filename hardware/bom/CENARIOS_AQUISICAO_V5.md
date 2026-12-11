# Cenários de aquisição da BOM V5 candidata

**Consulta comercial em 11/12/2026.** Valores em reais sem frete, tributos adicionais ou descontos por volume garantidos. Entram os preços observados das linhas selecionadas para o respectivo cenário, inclusive itens condicionais em coluna própria. Linhas bloqueadas sem preço, preços por metro sem comprimento e alternativas não entram. As quantidades de oferta não são garantia de disponibilidade.

| Escopo | CANDIDATE com preço | CONDITIONAL com preço | Subtotal conhecido | Linhas sem preço aplicável | Dessas, bloqueadas |
| --- | ---: | ---: | ---: | ---: | ---: |
| Central comum | 13,60 | 406,26 | 419,86 | 8 | 3 |
| A · Central piloto | 13,60 | 406,26 | 419,86 | 9 | 3 |
| B · Piloto completo | 25,85 | 1.121,44 | 1.147,29 | 20 | 12 |
| C · Dez centrais e periféricos | 70,10 | 5.492,96 | 5.563,06 | 19 | 12 |
| Reservas adicionais | 0,00 | 284,88 | 284,88 | 0 | 0 |
| Ferramentas se faltarem | 0,00 | 1.128,22 | 1.128,22 | 2 | 0 |
| Consumíveis e kit didático | 0,00 | 0,00 | — | 2 | 1 |
| D · Sem ferramentas | 70,10 | 5.777,84 | 5.847,94 | 21 | 13 |
| D · Com ferramentas | 70,10 | 6.906,06 | 6.976,16 | 23 | 13 |

A alocação preliminar de cabo de dados e de um regulador de ensaio está incluída na central comum. A adiciona à lista 1 protoboard sem valor confirmado, partilhável com a escola. B monta um conjunto de cada perfil em uma central, com uso sequencial na bancada e cinco lixeiras P03. C usa dez centrais e duas expansões por perfil, com dez kits P03 completos e dois cabos USB compartilhados na proposta. D acrescenta quatro reservas, consumíveis e kit de aula, mais o bloco de instrumentos quando o inventário indicar falta. EPIs e ferramentas sem oferta consolidada continuam em aberto. A produção C não soma uma décima primeira central por causa do piloto. Se o piloto for reutilizável, abater as peças efetivamente reaproveitáveis do pedido incremental. Para perfis diferentes pode haver apenas um conjunto reutilizável por perfil. Registrar a movimentação por ID e lote durante homologação.

## Piloto B por perfil

| Perfil, um conjunto | Subtotal conhecido | Linhas sem preço |
| --- | ---: | ---: |
| P01 | 103,23 | 2 |
| P02 | 97,66 | 1 |
| P03 | 420,69 | 5 |
| P04 | 65,90 | 2 |
| P05 | 39,95 | 1 |

## P03 — um kit e uma equipe com cinco lixeiras

| Item | Uma lixeira | Cinco lixeiras | Preço unitário conhecido | Condição |
| --- | ---: | ---: | ---: | --- |
| P03-01 ultrassônico | 1 | 5 | 54,90 | Variante, geometria e compra do lote |
| P03-02 proteção e níveis | 1 | 5 | — | Bloqueado por topologia e modo |
| P03-03 conexão do sensor | 1 par | 5 pares | 9,89 | Candidato para parte protegida |
| V5-P03-RGBC conexão do RGB | 1 par distinto | 5 pares distintos | — | Polarização/retorno e capacidades pendentes |
| P03-04 chicote | 1 ramal | 5 ramais | 11,21/m apenas referência | Medir cabo do sensor e do RGB. Não multiplicar por ramal |
| P03-05 RGB individual | 1 | 5 | 1,20 | Conferir driver e brilho |
| P03-06 resistores | 3 | 15 | 0,09 | Confirmar corrente/cor |
| V5-P03-PASS prensas | 2 | 10 | 3,27 | Diâmetro e gabarito |
| V5-P03-ABR abrigo | 1 | 5 | — | Definir proteção ambiental |
| V5-P03-PWM módulo PCA9685 | Compartilhado | 1 | 53,19 | Estágio de potência por saída a validar |
| V5-P03-SEL seletor | Compartilhado | 1 | 3,50 | Variante e teste temporal |
| V5-P03-DRV driver e Trigger | Compartilhado | 1 | — | Dimensionar estágios e roteamento |

Conhecido por lixeira **R$ 72,80**, sem ratear a interface compartilhada. Conhecido para cinco **R$ 364,00** nos ramais + **R$ 56,69** de eletrônica central, ou **R$ 420,69**. A central comum está em outra rubrica. C inclui dois conjuntos. A reserva de uma sonda em D fica fora das dez lixeiras.

[CSV canônico](BOM_V5_CANDIDATA.csv) · [Comparativo V4 × V5](COMPARATIVO_BOM_V4_V5.md)
