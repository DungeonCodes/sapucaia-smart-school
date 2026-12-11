# Orçamento preliminar de GPIO

Referência calculada para **DevKitC-1 v1.1 N16R8 oficial**. Os dois cabeçalhos expõem 36 sinais GPIO distintos. Reservar GPIO35–37 para memória octal, GPIO0/3/45/46 por strapping, GPIO19/20 para USB nativo, GPIO43/44 para bridge UART e GPIO38 para RGB da placa v1.1. Produz **24 GPIO candidatos** para planejamento. Reservar mais dois como folga de projeto é a meta preliminar, portanto capacidade alvo de **22**. A pinagem definitiva depende de placa e revisão, funções de entrada/saída, ADC/atenuação, interferência RF, pull-ups, nível de boot, conectores e concorrência entre periféricos. O ADC deve ser calibrado e praticável com a faixa real de entrada. PWM/LEDC e captura temporal têm recursos distintos do mero número de pinos. [Fontes T01–T04](../../docs/references/FONTES_TECNICAS_HARDWARE.md)

C: base de **14 sinais** = SPI TFT/SD 7 (SCK, MOSI, MISO, dois CS, DC e reset), I²C 2, RGB 3 e dois botões. Backlight fixo no orçamento. Indicadores adicionais são excluídos até a escolha de interface e podem acrescentar até três GPIO se implementados diretamente. Separar SD em outro SPI pode acrescentar até três sinais, dependendo das linhas efetivamente compartilhadas e da solução. TFT com SDO ou slot que não libera MISO, interrupções e amplificadores podem adicionar demanda.

| Perfil | Acréscimo à base | Usados | Folga de 24 | Leitura |
| --- | --- | ---: | ---: | --- |
| P01 | ADC do solo 1 e comando do driver 1 | 16 | 8 | Realimentação do atuador ou habilitação física pode adicionar sinais. |
| P02 | BH1750 + candidato de temperatura/UR no I²C | 14 | 10 | 15 se usar DHT11 dedicado. Exclui áudio. |
| P03 direto | Cinco Trigger/Echo 10 e cinco RGB 15 | 39 | −15 | Inviável na referência. Medição sequencial sozinha preserva os dez sinais diretos. |
| P03 com PWM local | Cinco Trigger/Echo 10 e PWM de LED no I²C comum | 24 | 0 | Sem a folga mínima. Sinal de habilitação adicional pode exceder o orçamento. |
| P03 com seleção cabeada de canal e PWM | Trigger 1, Echo 1, seleção 3 e habilitação 1 | 20 | 4 | Proposta condicionada a captura real por hardware e isolamento do ramal. |
| P04 | ADC do nível 1 e BME280 no I²C | 15 | 9 | 16 com FC-37, mais 1 se LDR comparativo usar entrada própria. |
| P05 | Barramento 1-Wire 1 | 15 | 9 | 16 com DHT11 comparativo. |

Uma solução diferencial cabeada com eletrônica local para pulso pode usar UART e direção (três GPIO adicionais na central), mais recurso de eventual habilitação. Exige alimentação, manutenção e latência verificadas em cada ramal. Um expansor I²C genérico é candidato para seleção estática, indicadores e botões. O Echo requer caminho com resolução temporal, seleção estável e atraso mensurado. O orçamento não define pinos externos e não aloca PWM por canal. [P03](ANALISE_P03.md) · [Fontes T18–T21](../../docs/references/FONTES_TECNICAS_HARDWARE.md)
