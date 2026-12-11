# Relatório da BOM V5 candidata — GATE-002C

**Status — `PASS` documental em 11/12/2026.** Arquitetura C híbrida usada como cenário principal, com seleção `PROPOSED`.

- [BOM V5 CSV](../../hardware/bom/BOM_V5_CANDIDATA.csv) e [Markdown](../../hardware/bom/BOM_V5_CANDIDATA.md) com 72 linhas, incluindo quatro alternativas fora dos cenários.
- [Mapa V4 × V5](../../hardware/bom/COMPARATIVO_BOM_V4_V5.md) com os 73 IDs históricos, incluindo exclusões, substituições e realocações.
- [Cotações](../../hardware/bom/COTACOES_V5.csv), [alternativas](../../hardware/bom/ALTERNATIVAS_COMPONENTES_V5.md), [cenários](../../hardware/bom/CENARIOS_AQUISICAO_V5.md) e [pendências](../../hardware/bom/PENDENCIAS_SELECAO_V5.md).

| Escopo | Subtotal conhecido sem frete | Linhas sem preço |
| --- | ---: | ---: |
| Central comum | R$ 419,86 | 8 |
| A · Central piloto | R$ 419,86 | 9 |
| B · Piloto completo | R$ 1.147,29 | 20 |
| C · Dez centrais e periféricos | R$ 5.563,06 | 19 |
| Reservas adicionais | R$ 284,88 | 0 |
| Ferramentas se faltarem | R$ 1.128,22 | 2 |
| D · Sem ferramentas | R$ 5.847,94 | 21 |
| D · Com ferramentas | R$ 6.976,16 | 23 |

Os preços são subtotais parciais. Itens condicionais têm coluna própria na planilha de cenários. Ferramentas e estoques escolares dependem de inventário. A base reutilizável do piloto pode integrar o lote. B contempla cinco lixeiras. C contempla dez, em duas equipes.

A entrada substituta de A19, a chave DC e a interface externa seguem bloqueadas para escolha final. A placa candidata exige verificação do regulador, VBUS, margem térmica, slot e bateria RTC. P01 mantém ramo independente de 12 V sujeito à corrente e hidráulica reais. P03 permanece cabeado com indicação individual. O sensor P04 para nível 0–100% tem uma única linha de quantidade. P05 preserva duas sondas por equipe e aquisição limitada a eletrônicos. O INMP441 permanece apenas na rastreabilidade histórica V4.

## Aceite documental

- [x] BOM candidata consistente, com 73 IDs históricos rastreados e alterações justificadas.
- [x] Arquitetura híbrida, requisitos pedagógicos, áudio excluído e cinco lixeiras por equipe preservados.
- [x] Proteções, variantes, gabinetes, fontes comerciais e dependências físicas documentados.
- [x] Ofertas com data e links consultados. Indisponibilidade, preço variável e informações comerciais incompletas registrados, com valores insuficientes excluídos do orçamento.
- [x] Quatro cenários, itens sem preço, reserva, ferramentas e pendência de inventário identificados.
- [x] V4 conservada e repositório pedagógico preservado. Nenhuma compra, homologação física, implementação, commit ou push.
- [x] Evidências registradas no [RUN-005](../../docs/run_log.md#run-005--gate-002c).

**Próxima etapa autorizável** — GATE-002D, revisão pelo responsável técnico.
