# Alimentação USB e manutenção

**PROPOSTO — GATE-003.** Engenharia documental. Revisão A. A qualificação física é etapa posterior.

O guia Espressif DevKitC-1 v1.1 descreve alternativas mutuamente exclusivas de alimentação por USB, pino 5 V ou pino 3,3 V. O esquema da referência contém caminhos de alimentação USB e o regulador U2. Inspecionar a revisão real, as duas portas, VBUS, linha de 5 V da expansão e alimentação de retorno. Mesmo com o interruptor desligado, o USB pode realimentar periféricos pela DevKit, expansão ou sinais.

1. Retirar o cabo P4 e desenergizar o ramo P01 de 12 V.
2. Com ambas as fontes removidas, isolar eletricamente a DevKit da base por desconexão removível ou retirar a DevKit individualmente da expansão para USB. O modo isolado evita que o host assuma as cargas da central.
3. Ligar um único USB de dados conhecido, selecionar bridge UART ou porta nativa conforme a placa e a necessidade de manutenção e supervisionar corrente e VBUS. Usar extensão de bancada ou acesso direto com a tampa aberta após verificar a folga e a retenção.
4. Desconectar USB por completo antes de reconectar a placa, os ramais e a fonte externa. Verificar a posição do ESP e o estado desenergizado dos atuadores antes de religar.

Reservar acesso por abertura da tampa, sem furo USB na primeira montagem. Para depurar com periféricos energizados, exigir comutação/isolamento de energia e análise dos sinais, ou depurador apropriado e caminho de VBUS demonstrado. Um cabo anunciado como “só dados” precisa ser verificado e pode alterar detecção de USB. Testes de continuidade e tensão residual por porta, corrente reversa e cabeamento fazem parte do piloto. [Guia v1.1](https://documentation.espressif.com/esp-dev-kits/en/latest/esp32s3/esp32-s3-devkitc-1/user_guide_v1.1.html) · [Esquema Espressif](https://dl.espressif.com/dl/schematics/SCH_ESP32-S3-DevKitC-1_V1.1_20220413.pdf)
