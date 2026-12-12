# Questões em aberto

As prioridades iniciais indicam a ordem sugerida para investigação com base no impacto técnico. Elas podem ser revistas pelo gestor. As dependências indicam insumos para responder às questões.

## Q-001

Recuperar a BOM V4 integral do projeto de origem.

- **Categoria** — BOM.
- **Motivação** — O handoff contém apenas uma relação parcial.
- **Impacto** — Estabelece a base de rastreabilidade da BOM V5.
- **Prioridade** — Alta.
- **Dependências** — Acesso autorizado a `plano_ti_pedagogico_2027`.
- **Status** — `CLOSED`.
- **Decisão relacionada** — A definir.
- **Histórico** — Aberta no GATE-001. Encerrada em 11/12/2026 no GATE-002A após recuperação do Markdown integral e vinculação à fonte JSON, com SHA-256 e commit registrados na [proveniência](../hardware/bom/references/BOM_V4_PROVENANCE.md).

## Q-002

Confirmar fabricante, modelo e variante da placa ESP32-S3 N16R8.

- **Categoria** — Hardware.
- **Motivação** — A designação de referência é insuficiente para identificar a placa.
- **Impacto** — Determina a documentação, as interfaces e a pinagem aplicáveis.
- **Prioridade** — Alta.
- **Dependências** — [Q-001](#q-001) e identificação da placa.
- **Status** — `OPEN`.
- **Decisão relacionada** — [ADR-009](decisions.md#adr-009).

## Q-003

Confirmar variante, interface e resolução do display ST7735.

- **Categoria** — Interface local.
- **Motivação** — O handoff informa a família de referência.
- **Impacto** — Afeta integração, montagem e interface local.
- **Prioridade** — Média.
- **Dependências** — [Q-001](#q-001) e documentação da variante.
- **Status** — `OPEN`.
- **Decisão relacionada** — A definir.

## Q-004

Confirmar características elétricas do módulo microSD.

- **Categoria** — Armazenamento.
- **Motivação** — Os níveis e a alimentação do módulo dependem da variante.
- **Impacto** — Afeta integração elétrica e confiabilidade do armazenamento.
- **Prioridade** — Alta.
- **Dependências** — [Q-001](#q-001) e documentação do módulo.
- **Status** — `OPEN`.
- **Decisão relacionada** — A definir.

## Q-005

Confirmar variante do módulo RTC DS3231 e compatibilidade da bateria.

- **Categoria** — Relógio.
- **Motivação** — O circuito do módulo e a bateria ainda carecem de identificação.
- **Impacto** — Afeta alimentação de reserva e segurança.
- **Prioridade** — Alta.
- **Dependências** — [Q-001](#q-001) e documentação do módulo e da bateria.
- **Status** — `OPEN`.
- **Decisão relacionada** — A definir.

## Q-006

Verificar se a fonte de 5 V / 3 A atende aos perfis de maior consumo.

- **Categoria** — Alimentação.
- **Motivação** — O orçamento de corrente por perfil está pendente.
- **Impacto** — Afeta estabilidade e dimensionamento da alimentação.
- **Prioridade** — Alta.
- **Dependências** — [Q-002](#q-002), [Q-007](#q-007), [Q-011](#q-011) e orçamento de consumo dos periféricos.
- **Status** — `OPEN`.
- **Decisão relacionada** — A definir.

## Q-007

Confirmar especificações da válvula P01.

- **Categoria** — P01.
- **Motivação** — 12 V / 2 A é uma referência pendente de confirmação.
- **Impacto** — Afeta acionamento, alimentação e proteção.
- **Prioridade** — Alta.
- **Dependências** — [Q-001](#q-001) e documentação da válvula.
- **Status** — `OPEN`.
- **Decisão relacionada** — A definir.

## Q-008

Definir os sensores de umidade do P01.

- **Categoria** — P01.
- **Motivação** — Tipo de sensor, faixa e calibração ainda estão em estudo.
- **Impacto** — Afeta a medição e as regras de irrigação.
- **Prioridade** — Alta.
- **Dependências** — Requisitos pedagógicos de P01 e condições de operação.
- **Status** — `OPEN`.
- **Decisão relacionada** — A definir.

## Q-009

Definir os sensores ambientais do P02.

- **Categoria** — P02.
- **Motivação** — Grandezas e precisão ainda precisam ser especificadas.
- **Impacto** — Afeta os indicadores e a BOM do projeto.
- **Prioridade** — Média.
- **Dependências** — Requisitos de P02 e restrição de captação de áudio.
- **Status** — `OPEN`.
- **Decisão relacionada** — [ADR-005](decisions.md#adr-005).

## Q-010

Confirmar variante do JSN-SR04T.

- **Categoria** — P03.
- **Motivação** — As características elétricas e de medição dependem da versão.
- **Impacto** — Afeta compatibilidade elétrica e adequação às lixeiras.
- **Prioridade** — Alta.
- **Dependências** — [Q-001](#q-001) e documentação da variante.
- **Status** — `OPEN`.
- **Decisão relacionada** — A definir.

## Q-011

Verificar a arquitetura para cinco sensores ultrassônicos cabeados por equipe.

- **Categoria** — P03.
- **Motivação** — É necessário avaliar cabos, interfaces e interferência entre medições.
- **Impacto** — Afeta escalabilidade, sequenciamento e confiabilidade.
- **Prioridade** — Alta.
- **Dependências** — [Q-002](#q-002), [Q-010](#q-010), [Q-018](#q-018) e dimensões das lixeiras.
- **Status** — `OPEN`.
- **Decisão relacionada** — [ADR-006](decisions.md#adr-006).

## Q-012

Identificar o T1592 e sua documentação técnica.

- **Categoria** — P04.
- **Motivação** — O identificador isolado é insuficiente para caracterizar o componente.
- **Impacto** — Afeta a revisão de materiais e a integração do P04.
- **Prioridade** — Alta.
- **Dependências** — [Q-001](#q-001) e evidência de fabricante ou fornecedor.
- **Status** — `OPEN`.
- **Decisão relacionada** — A definir.

## Q-013

Definir o método de medição do nível de água.

- **Categoria** — P04.
- **Motivação** — É necessário estabelecer método, calibração e tratamento de leituras inválidas.
- **Impacto** — Afeta a indicação de 0 a 100%.
- **Prioridade** — Alta.
- **Dependências** — Características do reservatório e requisitos de P04.
- **Status** — `OPEN`.
- **Decisão relacionada** — [ADR-007](decisions.md#adr-007).

## Q-014

Definir os sensores eletrônicos do P05.

- **Categoria** — P05.
- **Motivação** — As grandezas e condições de compostagem precisam ser especificadas.
- **Impacto** — Afeta a instrumentação, sua proteção e o custo.
- **Prioridade** — Média.
- **Dependências** — Requisitos de P05 e condições ambientais.
- **Status** — `OPEN`.
- **Decisão relacionada** — [ADR-008](decisions.md#adr-008).

## Q-015

Definir dimensões da caixa Patola.

- **Categoria** — Montagem.
- **Motivação** — A referência do handoff informa apenas o tipo de caixa.
- **Impacto** — Afeta montagem, acessibilidade e espaço interno.
- **Prioridade** — Média.
- **Dependências** — [Q-001](#q-001), [Q-016](#q-016) e dimensões dos módulos.
- **Status** — `OPEN`.
- **Decisão relacionada** — A definir.

## Q-016

Definir placa de montagem e conectores.

- **Categoria** — Montagem.
- **Motivação** — A placa de fenolite e os conectores carecem de confirmação.
- **Impacto** — Afeta manutenção, montagem e cabeamento.
- **Prioridade** — Média.
- **Dependências** — [Q-001](#q-001), [Q-002](#q-002), [Q-017](#q-017) e necessidades dos perfis.
- **Status** — `OPEN`.
- **Decisão relacionada** — A definir.

## Q-017

Definir arquitetura de alimentação e proteção elétrica.

- **Categoria** — Alimentação e proteção.
- **Motivação** — Os perfis podem demandar tensões, correntes e proteções distintas.
- **Impacto** — Afeta segurança e viabilidade elétrica.
- **Prioridade** — Alta.
- **Dependências** — [Q-006](#q-006), [Q-007](#q-007) e identificação das demais cargas.
- **Status** — `OPEN`.
- **Decisão relacionada** — A definir.

## Q-018

Verificar GPIOs disponíveis e necessários por projeto.

- **Categoria** — Pinagem.
- **Motivação** — O orçamento de pinos depende da placa, das interfaces e dos periféricos.
- **Impacto** — Afeta a viabilidade da arquitetura e a possível expansão.
- **Prioridade** — Alta.
- **Dependências** — [Q-002](#q-002), [Q-003](#q-003), [Q-004](#q-004), [Q-005](#q-005) e levantamento das interfaces.
- **Status** — `OPEN`.
- **Decisão relacionada** — A definir.

## Q-019

Definir framework e ambiente de firmware.

- **Categoria** — Firmware.
- **Motivação** — O projeto ainda precisa avaliar as opções candidatas.
- **Impacto** — Afeta compilação, manutenção e testes.
- **Prioridade** — Média.
- **Dependências** — [Q-002](#q-002) e critérios técnicos de seleção.
- **Status** — `OPEN`.
- **Decisão relacionada** — A definir.

## Q-020

Definir protocolo de comunicação.

- **Categoria** — Comunicação.
- **Motivação** — As opções têm requisitos distintos de infraestrutura, segurança e recursos.
- **Impacto** — Afeta interoperabilidade e operação simultânea.
- **Prioridade** — Alta.
- **Dependências** — [Q-022](#q-022), [Q-023](#q-023), [Q-025](#q-025) e cenários de uso.
- **Status** — `OPEN`.
- **Decisão relacionada** — A definir.

## Q-021

Definir arquitetura e tecnologia do aplicativo.

- **Categoria** — Aplicativo.
- **Motivação** — As plataformas e fluxos ainda precisam de validação.
- **Impacto** — Afeta distribuição, compatibilidade e manutenção.
- **Prioridade** — Média.
- **Dependências** — [Q-020](#q-020), [Q-022](#q-022), [Q-023](#q-023) e [Q-025](#q-025).
- **Status** — `OPEN`.
- **Decisão relacionada** — A definir.

## Q-022

Definir compatibilidade com Chromebooks.

- **Categoria** — Compatibilidade.
- **Motivação** — É preciso conhecer os recursos e restrições do ambiente escolar.
- **Impacto** — Afeta a plataforma do aplicativo e a conexão com as centrais.
- **Prioridade** — Alta.
- **Dependências** — Inventário e políticas de uso dos Chromebooks.
- **Status** — `OPEN`.
- **Decisão relacionada** — A definir.

## Q-023

Definir operação com e sem internet.

- **Categoria** — Operação.
- **Motivação** — Os cenários de conectividade escolar e offline ainda serão detalhados.
- **Impacto** — Afeta a autonomia, a comunicação e a experiência de uso.
- **Prioridade** — Alta.
- **Dependências** — Caracterização da infraestrutura e dos fluxos escolares.
- **Status** — `OPEN`.
- **Decisão relacionada** — [ADR-015](decisions.md#adr-015).

## Q-024

Definir persistência de configurações.

- **Categoria** — Firmware.
- **Motivação** — É preciso definir retenção, limites, recuperação e compatibilidade.
- **Impacto** — Afeta operação após falhas de energia e atualizações.
- **Prioridade** — Média.
- **Dependências** — Requisitos de configuração e [Q-019](#q-019).
- **Status** — `OPEN`.
- **Decisão relacionada** — A definir.

## Q-025

Definir acesso de estudantes, equipes e administrador.

- **Categoria** — Segurança.
- **Motivação** — O controle deve respeitar os parâmetros autorizados e a associação de equipes às centrais.
- **Impacto** — Afeta permissões, segurança e operação simultânea.
- **Prioridade** — Alta.
- **Dependências** — [Q-030](#q-030) e regras de uso do gestor.
- **Status** — `OPEN`.
- **Decisão relacionada** — [ADR-003](decisions.md#adr-003).

## Q-026

Definir política de registro de dados.

- **Categoria** — Dados.
- **Motivação** — Dados históricos dependem de viabilidade e regras de retenção.
- **Impacto** — Afeta armazenamento, privacidade e diagnóstico.
- **Prioridade** — Média.
- **Dependências** — Requisitos de monitoramento e regras institucionais de privacidade.
- **Status** — `OPEN`.
- **Decisão relacionada** — A definir.

## Q-027

Definir procedimento de atualização de firmware.

- **Categoria** — Firmware.
- **Motivação** — São necessários controles de versão e recuperação de falhas.
- **Impacto** — Afeta manutenção, segurança e compatibilidade.
- **Prioridade** — Média.
- **Dependências** — [Q-019](#q-019), [Q-024](#q-024) e requisitos de recuperação.
- **Status** — `OPEN`.
- **Decisão relacionada** — A definir.

## Q-028

Definir orçamento disponível.

- **Categoria** — Orçamento.
- **Motivação** — O limite financeiro depende do gestor.
- **Impacto** — Afeta a avaliação de alternativas e a escala de montagem.
- **Prioridade** — Alta.
- **Dependências** — Informação do gestor e dimensionamento inicial.
- **Status** — `OPEN`.
- **Decisão relacionada** — [ADR-004](decisions.md#adr-004).

## Q-029

Definir critérios de homologação física.

- **Categoria** — Homologação.
- **Motivação** — A aprovação exige critérios e evidências para cada perfil.
- **Impacto** — Afeta o aceite do piloto e das centrais finais.
- **Prioridade** — Alta.
- **Dependências** — Especificações, análise de riscos e condições de teste dos perfis.
- **Status** — `OPEN`.
- **Decisão relacionada** — [ADR-014](decisions.md#adr-014).

## Q-030

Confirmar a distribuição das dez centrais entre projetos e equipes.

- **Categoria** — Planejamento.
- **Motivação** — O total é conhecido e a distribuição depende do planejamento pedagógico.
- **Impacto** — Afeta quantidades por perfil e a BOM revisada.
- **Prioridade** — Alta.
- **Dependências** — Planejamento pedagógico e confirmação do gestor.
- **Status** — `OPEN`.
- **Decisão relacionada** — [ADR-004](decisions.md#adr-004).
- **Evidência em 11/12/2026** — O registro docente informa duas turmas, uma equipe por perfil em cada turma e uma central por equipe. A atribuição operacional segue pendente. [ADR-017](decisions.md#adr-017)

## Q-031

Documentar o escopo ambiental do P02 em conformidade com a decisão de excluir captação de áudio.

- **Categoria** — P02 e privacidade.
- **Motivação** — A V4 histórica registra INMP441 e processamento de áudio local. A instrução vigente impede captação.
- **Impacto** — Afeta a especificação, os parâmetros e a revisão futura da BOM.
- **Prioridade** — Alta, divergência D-001 `CRITICAL`.
- **Dependências** — [Q-009](#q-009) e revisão do requisito do perfil.
- **Status** — `OPEN`.
- **Decisão relacionada** — [ADR-005](decisions.md#adr-005).

## Q-032

Verificar a atribuição de corrente ao diodo da proteção A19 e documentar seu dimensionamento.

- **Categoria** — Alimentação e proteção.
- **Motivação** — A corrente atribuída ao 1N5819 na V4 diverge do valor citado pela revisão REV2 para corrente retificada média.
- **Impacto** — Afeta a avaliação da capacidade da proteção e sua coordenação com o PPTC.
- **Prioridade** — Alta, divergência D-010 `HIGH`.
- **Dependências** — [Q-006](#q-006), [Q-017](#q-017), identificação de variante e documentação de origem.
- **Status** — `OPEN`.
- **Decisão relacionada** — A definir.

## Q-033

Confirmar convenção de identificação das centrais e dos rótulos de bancada.

- **Categoria** — Identificação de equipamentos.
- **Motivação** — C04 e o protocolo usam prefixos e intervalos diferentes.
- **Impacto** — Afeta rastreabilidade e associação segura entre equipe e central.
- **Prioridade** — Baixa, divergência D-009 `LOW`.
- **Dependências** — [Q-025](#q-025), [Q-030](#q-030) e requisitos de identificação.
- **Status** — `OPEN`.
- **Decisão relacionada** — [ADR-017](decisions.md#adr-017).

## Evidências recuperadas com questões ainda abertas

| Questões | Evidência V4 e trabalho pendente |
| --- | --- |
| Q-002 a Q-006 | DevKit N16R8, ST7735 integrado, SDHC 8 GB, RTC com bateria e fonte 5 V / 3 A constam como referências. Rever variantes, leitores, bateria, capacidade e consumo real. |
| Q-007 a Q-009 | Válvula NF 12 V separada da fonte 12 V / 2 A, sensor de solo capacitivo e BH1750FVI no P02. Modelos/condições aplicáveis e critérios de validação dependem da auditoria. |
| Q-010 a Q-014 | Referências JSN-SR04T ou AJ-SR04M, cinco kits cabeados, T1592 de nível e DS18B20. Revisões, calibração, medições e implementação permanecem pendentes. |
| Q-015 a Q-018 | Caixa Schuhmacher de referência e fenolite 5 × 7 cm recuperadas. Validar montagem, conectores, alimentação e orçamento de GPIOs por perfil. |
| Q-019 a Q-027 | Documentos de origem descrevem BLE, autonomia, acesso e histórico. Framework, stack, implementação, compatibilidade, retenção e procedimento de atualização seguem em aberto. |
| Q-028 a Q-030 | Custos históricos e distribuição planejada conhecidos. Orçamento disponível, homologação física e atribuição operacional dependem de confirmação. |

Consulte a [classificação das divergências](../outputs/GATE-002A/RELATORIO_RECUPERACAO.md#divergências).

## Evidências da auditoria GATE-002B

A ficha Vishay de 1 A do 1N5819 confirma a divergência em Q-032. A19 permanece em recomendação de substituição, dependente de dimensionamento e bancada. Q-006, Q-017 e Q-018 receberam estimativas, com medições e decisões ainda pendentes. Q-005 requer verificação de recarga antes de aceitar célula primária. Q-031 permanece aberta para a especificação futura do P02, com parecer REMOVE para P02-01. Consulte as [evidências da auditoria](../outputs/GATE-002B/RELATORIO_AUDITORIA_TECNICA.md).

## Q-034

Selecionar topologia cabeada para cinco lixeiras e comprovar captura de Echo e contenção de falhas por canal.

- **Categoria** — P03 · arquitetura dos ramais.
- **Motivação** — A hipótese direta soma 39 sinais frente a 24 candidatos.
- **Impacto** — Afeta alcance, latência, falso preenchimento e manutenção.
- **Prioridade** — Alta.
- **Dependências** — Q-010, Q-011, Q-017 e Q-018. Levantamento por lixeira e ensaio de cinco ramais.
- **Status** — `OPEN`.
- **Decisão relacionada** — [ADR-006](decisions.md#adr-006).

## Q-035

Gabaritar placa, caixa e conectores e decidir mecanismo de manutenção e sinalização física.

- **Categoria** — Montagem · volume e interfaces.
- **Motivação** — A DevKit de referência quase ocupa o comprimento da fenolite. A caixa anuncia dimensões externas e IP de fábrica.
- **Impacto** — Afeta segurança, térmica, reposição e vedação.
- **Prioridade** — Alta.
- **Dependências** — Q-015, Q-016 e Q-029. Amostras físicas e gabarito sem PCB.
- **Status** — `OPEN`.
- **Decisão relacionada** — [ADR-018](decisions.md#adr-018).

## Q-036

Verificar TFT e slot integrado, escrita de SD e política de retenção.

- **Categoria** — Armazenamento · SPI e retenção.
- **Motivação** — Pinout, níveis, MISO, corrente de backlight e comportamento em perda de energia dependem da revisão.
- **Impacto** — Afeta histórico offline e estabilidade da interface local.
- **Prioridade** — Alta.
- **Dependências** — Q-003, Q-004 e Q-026. Testar coatividade, corte e compatibilidade com cartão.
- **Status** — `OPEN`.
- **Decisão relacionada** — [ADR-021](decisions.md#adr-021).

## Q-037

Avaliar a proposta C híbrida e confirmar funções comuns versus recursos didáticos ou de perfil.

- **Categoria** — Arquitetura · núcleo e kits didáticos.
- **Motivação** — Sensores comuns, toque e buzzer podem ser realocados sem perda das funções obrigatórias se houver kits adequados.
- **Impacto** — Afeta educação, estoque, orçamento, GPIO e montagem.
- **Prioridade** — Alta.
- **Dependências** — Decisão do gestor, Q-009, Q-018 e Q-028, com validação das funções de interface.
- **Status** — `OPEN`.
- **Decisão relacionada** — [ADR-016](decisions.md#adr-016).

## Q-038

Validar T1592 ou alternativa contínua no recipiente e conferir BME280 genuíno.

- **Categoria** — P04 · metrologia e ambiente.
- **Motivação** — Faixa útil, condutividade, corrosão e condensação não estão resolvidas documentalmente.
- **Impacto** — Afeta o nível 0–100% e a precisão meteorológica.
- **Prioridade** — Alta.
- **Dependências** — Q-012, Q-013 e Q-029. Recipiente, exposição e tolerância a definir.
- **Status** — `OPEN`.
- **Decisão relacionada** — [ADR-007](decisions.md#adr-007).

## Q-039

Qualificar duas sondas, ligação com VDD dedicado e conector polarizado.

- **Categoria** — P05 · 1-Wire e vedação.
- **Motivação** — Dados do CI não descrevem resistência química, vedação e comprimento reais.
- **Impacto** — Afeta identificação por ROM, estabilidade dos dados e troca de sondas.
- **Prioridade** — Média.
- **Dependências** — Q-014, Q-016 e Q-029. Ensaiar cabos e perda de um canal.
- **Status** — `OPEN`.
- **Decisão relacionada** — [ADR-020](decisions.md#adr-020).

## Q-040

Inventariar instrumentos, consumíveis, peças e capacidade de reposição.

- **Categoria** — Bancada · estoque e reposição.
- **Motivação** — Os quantitativos da V4 são históricos e o inventário escolar não foi apresentado.
- **Impacto** — Afeta custo, repetibilidade dos testes e tempo de reparo.
- **Prioridade** — Média.
- **Dependências** — Q-028 e Q-029. Conferir condição, disponibilidade e prazo por SKU.
- **Status** — `OPEN`.
- **Decisão relacionada** — A definir.

## Q-041

Confirmar preço, revisão e disponibilidade do lote da BOM V5 candidata.

- **Categoria** — Aquisição e rastreabilidade.
- **Motivação** — Preços variam por condição e CEP. Ofertas de maior impacto, como ESP32, caixas, fontes e sensores P03, precisam corresponder às variantes e quantidades escolhidas.
- **Impacto** — Afeta orçamento A–D, estoque e compatibilidade de lote.
- **Prioridade** — Alta.
- **Dependências** — Q-002, Q-010, Q-015, Q-017, Q-028 e Q-040. Confirmar preço do cabo por metro apenas após o levantamento do P03.
- **Status** — `OPEN`.
- **Decisão relacionada** — A definir na revisão da BOM.

## Q-042

Definir reaproveitamento do piloto e os itens de bancada a adquirir.

- **Categoria** — Implantação e inventário.
- **Motivação** — O cenário D depende de inventário. O piloto pode integrar o lote das dez centrais se o responsável comprovar a adequação.
- **Impacto** — Afeta quantidades incrementais, ferramentas, kits didáticos e reservas.
- **Prioridade** — Média.
- **Dependências** — Q-029, Q-037 e Q-040.
- **Status** — `OPEN`.
- **Decisão relacionada** — [ADR-014](decisions.md#adr-014), ainda proposta.

A [lista de pendências V5](../hardware/bom/PENDENCIAS_SELECAO_V5.md) registra bloqueios de seleção e verificação física. As questões históricas conservam seus estados.

## Pendências da padronização REV1

A aprovação do conceito resolve a direção geral de Q-037. A implantação, as interfaces e os modelos comerciais continuam em aberto. O gabinete de referência acata o conceito de Q-015 e seu gabarito permanece pendente. Q-009 mantém a seleção do módulo e integração após a escolha do AHT20. Nenhuma questão foi encerrada nesta etapa.

## Q-043

Identificar modelo exato da expansão e compatibilidade da DevKit N16R8.

- **Categoria** — Placa de expansão e interface.
- **Motivação** — Resolver o dimensionamento de aplicação antes de liberar aquisição.
- **Impacto** — Capacidade de bornes, trilhas, fixação, USB, pinagem e revisão condicionam a montagem.
- **Prioridade** — Alta.
- **Dependências** — Q-002, Q-018 e Q-038.
- **Status** — `OPEN`.
- **Decisão relacionada** — [ADR-023](decisions.md#adr-023).

## Q-044

Qualificar fonte final, P4, interruptor DC e orçamento por ramo.

- **Categoria** — Alimentação e proteção.
- **Motivação** — Resolver o dimensionamento de aplicação antes de liberar aquisição.
- **Impacto** — Pico, limite, backfeed USB, inversão, curto, regulação, bitolas e condutores.
- **Prioridade** — Alta.
- **Dependências** — Q-006, Q-017, Q-034, Q-036 e Q-043.
- **Status** — `OPEN`.
- **Decisão relacionada** — [ADR-024](decisions.md#adr-024).

## Q-045

Confirmar o gabarito Steck e escolher furação por perfil ou universal.

- **Categoria** — Montagem.
- **Motivação** — Resolver o dimensionamento de aplicação antes de liberar aquisição.
- **Impacto** — Dimensões internas, espessura, posições, curvas e contraporca precisam de medidas.
- **Prioridade** — Alta.
- **Dependências** — Q-015, Q-016 e Q-043.
- **Status** — `OPEN`.
- **Decisão relacionada** — [ADR-031](decisions.md#adr-031).

## Q-046

Medir cabos e terminações para dimensionar prensa-cabos, tampões e conectores removíveis.

- **Categoria** — Passagem e interfaces.
- **Motivação** — Resolver o dimensionamento de aplicação antes de liberar aquisição.
- **Impacto** — Diferencia M/PG, contagem por perfil, alcance de inserto e proteção da capa.
- **Prioridade** — Alta.
- **Dependências** — Q-011, Q-041 e Q-045.
- **Status** — `OPEN`.
- **Decisão relacionada** — [ADR-032](decisions.md#adr-032).

## Q-047

Definir a exposição e os critérios de ensaio de vedação, temperatura e tração.

- **Categoria** — Proteção ambiental.
- **Motivação** — Resolver o dimensionamento de aplicação antes de liberar aquisição.
- **Impacto** — Grau de proteção do gabinete modificado, condições de uso e manutenção ficam dependentes de evidência.
- **Prioridade** — Alta.
- **Dependências** — Q-029, Q-045 e Q-046.
- **Status** — `OPEN`.
- **Decisão relacionada** — [ADR-032](decisions.md#adr-032).

## Q-048

Qualificar PCA9685, acionamento RGB e ultrassônicos cabeados.

- **Categoria** — P03 e drivers.
- **Motivação** — Resolver o dimensionamento de aplicação antes de liberar aquisição.
- **Impacto** — Eco, drivers, ruído, alimentação, cabo combinado ou segregado e geometria da lixeira ainda exigem ensaio.
- **Prioridade** — Alta.
- **Dependências** — Q-010, Q-011, Q-041, Q-044 e Q-046.
- **Status** — `OPEN`.
- **Decisão relacionada** — [ADR-030](decisions.md#adr-030).

## Q-049

Selecionar módulo AHT20 e validar montagem externa e I²C.

- **Categoria** — Sensor P02.
- **Motivação** — Resolver o dimensionamento de aplicação antes de liberar aquisição.
- **Impacto** — Posição, erro térmico, proteção, pull-ups, endereços e comprimento de cabo.
- **Prioridade** — Média.
- **Dependências** — Q-009, Q-043 e Q-046.
- **Status** — `OPEN`.
- **Decisão relacionada** — [ADR-029](decisions.md#adr-029).

## Dependências de engenharia GATE-003

Q-043 a Q-049 continuam abertas. As propostas a seguir explicitam as dependências do detalhamento e do piloto.

## Q-050

Coordenação de proteção e tensão disponível.

- **Categoria** — Engenharia do piloto.
- **Motivação** — Fechar configuração após evidência documental e física da revisão real.
- **Impacto** — Determinar curvas da 3509/alternativa, eFuse, respaldo e ramal, Vmín e partida.
- **Prioridade** — Alta.
- **Dependências** — Q-044.
- **Status** — `OPEN`.
- **Decisão relacionada** — [ADR-033](decisions.md#adr-033).

## Q-051

Alimentação USB e domínios desligados.

- **Categoria** — Engenharia do piloto.
- **Motivação** — Fechar configuração após evidência documental e física da revisão real.
- **Impacto** — Verificar VBUS e corrente por sinais na DevKit/expansão real e no buck.
- **Prioridade** — Alta.
- **Dependências** — Q-043, Q-044.
- **Status** — `OPEN`.
- **Decisão relacionada** — [ADR-033](decisions.md#adr-033).

## Q-052

Captura e integridade P03.

- **Categoria** — Engenharia do piloto.
- **Motivação** — Fechar configuração após evidência documental e física da revisão real.
- **Impacto** — Qualificar revisão dos ultrassônicos, seleção, 22 GPIO, chicote de oito vias, canais RGB e falha isolada.
- **Prioridade** — Alta.
- **Dependências** — Q-046 e Q-048.
- **Status** — `OPEN`.
- **Decisão relacionada** — [ADR-034](decisions.md#adr-034).

## Q-053

Gabarito e base interna.

- **Categoria** — Engenharia do piloto.
- **Motivação** — Fechar configuração após evidência documental e física da revisão real.
- **Impacto** — Confirmar relação 1399780/STX231, ancoragens, espaço útil, S000055, display, WAGO e retiradas.
- **Prioridade** — Alta.
- **Dependências** — Q-045 a Q-047.
- **Status** — `OPEN`.
- **Decisão relacionada** — [ADR-035](decisions.md#adr-035).

## Q-054

Material, fixadores e fabricação.

- **Categoria** — Engenharia do piloto.
- **Motivação** — Fechar configuração após evidência documental e física da revisão real.
- **Impacto** — Confirmar cotas, roscas, força, temperatura, declaração de comportamento ao fogo e custos da configuração física.
- **Prioridade** — Alta.
- **Dependências** — Q-045, Q-047 e Q-053.
- **Status** — `OPEN`.
- **Decisão relacionada** — [ADR-036](decisions.md#adr-036).
