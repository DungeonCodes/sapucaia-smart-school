# Arquitetura mecânica da central

**PROPOSTO — GATE-003.** Conceitual, sem escala e pendente de medições físicas.

| Região | Estratégia proposta | Acesso e restrições |
|---|---|---|
| Tampa transparente | Visada do ST7735 em moldura S01 elevada da base. | Sem recorte retangular na solução prioritária. Testar reflexo, alinhamento e liberação da tampa e do cartão. |
| Fundo | Uma base removível ancorada aos pontos existentes verificados, módulos fixos e corredores de fiação em lados distintos. | Acessar bornes, USB, RTC, parafusos, extração do ESP32 e da bandeja. |
| Lateral | P4, interruptor e controles por porcas/clips aprovados para o painel. | Manter junta, proteção de terminais e espaço de ferramenta. |
| Face inferior | Passagens mecânicas por perfil, tampar aberturas ociosas. | Retenção externa/interna, espaço de contraporcas, curvatura, separação de potência e sensíveis. |

No conjunto, estabelecer volume livre acima do ESP32, USB e bornes. Manter área da antena afastada de metal, base condutora, chicotes e módulos segundo a placa e orientação do fabricante. Proteções e regulador ficam em zona com folga e possibilidade de medir temperatura. Proceder com a tampa fechada em ensaio térmico e inspecionar condensação e ventilação interna. Conduzir cabos para longe da junta e evitar caminhos que levem água para dentro. Porosidade da impressão e furos podem alterar a proteção; a avaliação IP é do gabinete montado. [Gabarito V2](GABARITO_DIMENSIONAL_V2.md) · [Vista explodida](diagrams/15-VISTA_EXPLODIDA.svg) · [Proteção ambiental 002D](../analysis/ANALISE_PROTECAO_AMBIENTAL.md)
