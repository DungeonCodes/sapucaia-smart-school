# Verificação dos esquemas

## Critérios documentais

| Área | Método | Evidência física pendente |
|---|---|---|
| GPIO e cabeçalhos | Enumerar 36 expostos, conferir IDs do contrato contra CSV e verificar exclusões, reserva e perfis sem colisão. | Chaveamento, continuação pino a pino e placa da vez. |
| Alimentação | Conferir GND de distribuição, G12 isolado, 3V3_DEV versus 3V3_PER, 5 V sem via de GPIO e ausência de alimentação USB simultânea. | Percurso de queda, proteção, retorno e partida. |
| SPI/I²C | Conferir dois CS distintos, buffer SD e endereços úteis dos módulos de cada perfil. | MISO em alta impedância, compatibilidade de módulo SK3870, níveis, pull-ups, tempo e carga dos segmentos. |
| P01 | Confirmar comando por opto, descarga de gate, supressão orientada e desligamento S11. | Acionamento, falha D–S, supressão e tempo de fechamento. Conector 12 V exclusivo obrigatório. |
| P03 | Verificar 5×8 vias, duas metades por via no master, 15 canais PWM únicos, dez retornos identificados por tipo, proteção, boots e timeout. | Osciloscópio em Trigger/Echo/OE, seleção sem colisão, erro temporal, LEDs e proteção por ramo. |
| P04/P05 | ADC1 em dois nós e I²C do BME. DQ único e DHT independente em P05. | Curvas reais, ROM, nível distante e estado ao remover cabo. |
| Mecânica | Quantidades, suportes, amostra e decisões de corte enumeradas. | Cotas, compatibilidade de processos, fixação, vedação e térmica. |
| REV1 | Linhas rastreadas na proposta sem substituir versões. | Seleção de componentes do piloto na BOM executiva. |

**PENDENTE DE BANCADA** para limites de corrente, falha e compatibilidade. **BLOCKED** para conexões quando faltarem seleção comercial, evidência dimensional ou referência de pinagem do módulo. O formato intermediário permite revisão documental e vetorial e não executa ERC. KiCad não foi encontrado nas localizações pesquisadas. Os desenhos serão transpostos a CAD quando disponível. O plano de qualificação do GATE-003 continua aplicável, estendido pelas condições das folhas GATE-004. [Plano de bancada](PLANO_QUALIFICACAO_BANCADA.md) · [Índice de esquemas](../schematics/README.md)
