# Central comum

## Comparação de arquiteturas

Todas as opções mantêm placa, alimentação protegida, conectores, TFT, SDHC, RTC e comando físico seguro, para preservar as premissas de planejamento e armazenamento. Têm em comum dez centrais, cinco perfis, manutenção pelo responsável e acesso estudantil a parâmetros autorizados. Contagem abaixo considera sete módulos ou funções distribuíveis (M02–M07, exceto M08, mais M10) com uma ocorrência por unidade e custos do cenário B sem os microfones históricos. Os custos são comparações parciais antes de conectores ou substitutos ainda sem preço.

| Aspecto | A · Completa | B · Mínima | C · Híbrida |
| --- | --- | --- | --- |
| Distribuição | 70 ocorrências dos sete módulos nas dez bases. | Zero desses módulos na base. Dez ocorrências necessárias nos periféricos da comparação econômica. | Zero permanentemente dos sete na base. Dez ocorrências nos perfis, conservando sinalização RGB, três LEDs e botões da base. |
| GPIO e consumo | Base de referência com até 27 sinais e 865 mA reservados na origem. No P03 a estimativa original pode alcançar 52 GPIOs. | Base reduzida a 12 sinais com um LED de falha. Menor carga local, mais interfaces mecânicas e elétricas de periferia. | 14 sinais comuns, incluindo RGB, botões e TFT/SD. LED de estados externos ao RGB pode usar solução compartilhada ou acrescentar até três saídas se discretos. Limites por perfil no orçamento separado. |
| Montagem e manutenção | Placa povoada e mais pontos de falha permanentes. Trocas interferem em funções da central. | Menos peças na caixa e mais conectores externos. Teste e identificação de cada periférico tornam-se essenciais. | Base repetível e periféricos substituíveis, com divisão clara de ensaios e manutenção. |
| Flexibilidade pedagógica | Todos os módulos disponíveis imediatamente, inclusive os sem uso obrigatório. | Periféricos por atividade e kits didáticos de bancada. Menos recursos disponíveis sem acessórios. | Sinalização local comum e kits reaproveitáveis. Uso específico de sensores preservado. |
| Custo histórico comparável | R$ 5.276,42 + quatro linhas sem preço. | R$ 4.983,62 + quatro linhas sem preço, redução adicional de RGB e 20 LEDs discretos. | R$ 4.992,02 + quatro linhas sem preço. |
| P03 | Excesso de saídas diretas e baixa margem. | Exige arquitetura de ramais e captura como as demais. | Cabeamento padronizável e menos competição por GPIO. |

**Recomendação `PROPOSED`** — Arquitetura C. Manter dez bases com ESP32-S3 candidato, proteção e distribuição, TFT/SD integrado, RTC, interface local e conectores que evitem inversões. Os três LEDs históricos só cabem sem ajuste se houver reserva. Comparar indicar estados no TFT/RGB ou usar uma solução compartilhada, com um indicador de falha local independente conforme os ensaios. Usar módulos de solo e acionamento no P01, temperatura/UR e iluminância no P02, instrumentação cabeada no P03, LDR comparativo e instrumentação meteorológica no P04, e DHT11 comparativo e duas sondas no P05. Reter ultrassom didático, toque e buzzer como candidatos fora da instalação universal. A quantidade de kits didáticos depende do requisito pedagógico do gestor. Firmware modular e aplicativo compartilhado são candidatos condicionados a capacidades por perfil, isolamento de configuração, limites aplicados pelo firmware, testes de falha e funcionamento offline. [Custos históricos](../bom/ANALISE_ECONOMICA_PRELIMINAR.md) · [Fontes L01–L02 e T01–T04](../../docs/references/FONTES_TECNICAS_HARDWARE.md)

## SoC, módulo e placa

O SoC ESP32-S3 reúne Wi-Fi 2,4 GHz, BLE, USB nativo, ADC, PWM/LEDC, UART, SPI e I²C. O módulo WROOM-1/1U N16R8 incorpora 16 MB Flash e 8 MB PSRAM octal. A placa oficial DevKitC-1 v1.1 acrescenta regulador, conectores USB, bridge UART, LEDs e cabeçalhos. São candidatos a DevKitC-1-N16R8 (antena PCB) e DevKitC-1U-N16R8 (antena externa). A DevKit comercial histórica precisa de marcação, revisão, esquema, dimensões, lote, regulador e ensaio térmico. A placa oficial mede 62,74 × 25,40 mm. Confirmar ocupação das fileiras da protoboard e espaço para soquetes, USB e antena na fenolite. [Fontes T01–T04](../../docs/references/FONTES_TECNICAS_HARDWARE.md)

## TFT e armazenamento

O esquema da DevKitC-1 v1.1 identifica U2 como **SGM2212-3.3XKC3G/TR**, um LDO com classificação de **800 mA** em condições de ficha. Essa corrente inclui a carga da própria placa e depende da dissipação. A alocação de pico P03 de 870 mA excederia a classificação se todo o domínio passasse por esse componente. Não transferir essa identificação a outras placas. [Fontes T03 e T33](../../docs/references/FONTES_TECNICAS_HARDWARE.md)

O SK3870 é a referência comercial para ST7735 1,8″, 128 × 160. Confirmar controladora, tensão do módulo e da lógica, consumo do backlight, offsets e orientação, tipo e pinagem física do slot (SD ou microSD), regulador, buffers e resistores. A V4 registra leitor integrado com microSDHC e adaptador. A ficha do CI não valida a placa comercial. Comparar a biblioteca de display já disponível para a família e o driver SPI/SD da plataforma selecionada. [Fontes T05–T07, T32 e C01](../../docs/references/FONTES_TECNICAS_HARDWARE.md)

Compartilhar SPI é candidato se houver CS independente para cada periférico, ambos inativos no boot, modo e frequência por transação, linhas e pull-ups compatíveis e alta impedância do caminho MISO com cartão desmarcado. Inicializar SD em SPI antes de transações de outros dispositivos, conforme o guia Espressif. Confirmar forma de onda, disputa/MISO, leitura e escrita enquanto o TFT atualiza, inclusive com SD ausente. Usar frequência conservadora na inicialização e aumentar dentro dos limites documentados do lote, após ensaio. Se houver buffer permanentemente ativo, avaliar módulo capaz de liberar MISO ou barramento separado no orçamento de GPIO. Um leitor separado é contingência após comprovação da falha do integrado. [Fontes T05–T07](../../docs/references/FONTES_TECNICAS_HARDWARE.md)

Estimativa a 100 bytes por linha CSV, por central, 30 dias por mês e 365 dias por ano, sem sistema de arquivos, picos, cópias ou retenções extras.

| Intervalo | MB/dia | MB/mês | MB/ano |
| --- | ---: | ---: | ---: |
| 60 s, uma linha consolidada | 0,144 | 4,320 | 52,560 |
| 10 s, uma linha consolidada | 0,864 | 25,920 | 315,360 |
| 1 s, uma linha consolidada | 8,640 | 259,200 | 3.153,600 |
| 1 s, cinco linhas separadas | 43,200 | 1.296,000 | 15.768,000 |

Flash interna serve a configuração e pequenos eventos limitados, com estratégia de desgaste e sem confundir os 16 MB com espaço livre. SD retém séries offline e pode ser substituído, mas gravações e metadados sofrem em corte. O aplicativo facilita exportação e análise, condicionado à disponibilidade e à conexão. A solução híbrida de ADR-021 permanece a referência, com Flash para configuração, SD para histórico e app para exportação. **8 GB** tem folga em regimes agregados do exemplo e pode ser insuficiente para cinco linhas por segundo; dimensionar retenção real, margem, descarte e qualidade do cartão. Testar cortes em escrita, fila, sincronização, recuperação e extração segura. [REQ-CORE-010](../../docs/requirements/REQ_CENTRAL_COMUM.md#req-core-010)

## RTC e bateria

O DS3231 genuíno opera com VCC de 2,3–5,5 V, I²C 0x68 e especificação de ±2 ppm a 0–40 °C, cerca de 0,17 s/dia sob essa condição, com alimentação de backup. A ficha distingue consumo de VCC, retenção por VBAT, conversão e condições. O consumo total do módulo com LED, eventual EEPROM e pull-ups permanece pendente. Preferir lógica e pull-ups em 3,3 V após conferência. Identificar química e caminho de corrente do suporte. CR2032 primária só com circuito sem recarga ativa e compartimento controlado pelo responsável. Validar níveis, corrente em backup, perda/retorno da alimentação, relógio inválido e ajuste autorizado. O app ou rede pode sincronizar quando disponível. O RTC sustenta continuidade temporal durante reinícios offline, por isso permanece candidato de base. [Fontes T08–T09 e C02](../../docs/references/FONTES_TECNICAS_HARDWARE.md)

Como referência do CI, a ficha traz máximos de **110 µA em standby** e **575 µA em conversão térmica** com VCC de 3,63 V, I²C inativo e saídas no estado especificado. Com VBAT de 3,63 V em modo de manutenção de tempo, lista **0,84 µA típicos e 3 µA máximos**. [Fonte T08](../../docs/references/FONTES_TECNICAS_HARDWARE.md)
