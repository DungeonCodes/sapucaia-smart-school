# Contexto técnico inicial

## Contexto institucional e escopo

**CONFIRMADO.** O Colégio Sapucaia desenvolverá em 2027 o Smart School com estudantes do 1º ano do Ensino Médio. O planejamento em `plano_ti_pedagogico_2027` permanece como referência para os objetivos educacionais e requisitos das atividades. Este repositório tem responsabilidade exclusivamente técnica.

O escopo abrange engenharia eletrônica, revisão de materiais, arquitetura das centrais, especificações de hardware, desenvolvimento de firmware e aplicativo, comunicação entre dispositivos, testes técnicos, montagem, homologação e documentação de manutenção. As decisões formais e as propostas estão no [registro de decisões](decisions.md).

## Objetivo e dimensionamento

Desenvolver centrais inteligentes baseadas em ESP32 para cinco projetos de automação e monitoramento ambiental. O responsável técnico desenvolverá, programará, montará e testará as centrais antes do uso pelos estudantes, além de conduzir o desenvolvimento principal do firmware e do aplicativo. Os estudantes usarão o aplicativo para visualizar informações e alterar apenas parâmetros autorizados. Poderão interagir com sensores e atuadores dentro dos limites de cada projeto. O desenvolvimento do firmware principal fica a cargo do responsável técnico.

O dimensionamento inicial prevê **dez centrais para cinco projetos**. A distribuição entre projetos e equipes depende do planejamento pedagógico ([Q-030](open_questions.md#q-030)). A arquitetura deverá priorizar padronização, modularidade, reutilização, manutenção, redução de custos, facilidade de montagem, segurança e expansibilidade.

**PROPOSTO.** Desenvolver e homologar uma central piloto antes da produção em escala ([ADR-014](decisions.md#adr-014)).

## Projetos atendidos

### P01 — Irrigação inteligente

Monitorar a umidade e acionar a irrigação de modo controlado. As referências iniciais são sensor de umidade, válvula elétrica, automação parametrizada e alimentação apropriada para o atuador. A válvula indicada no handoff da BOM V4 é de **12 V / 2 A**, com especificação **PENDENTE** de confirmação.

Investigar o tipo e a calibração do sensor, o driver da válvula, a corrente real, a proteção contra cargas indutivas, o tempo máximo de acionamento, a prevenção de irrigação excessiva e o comportamento em caso de falha do sensor.

### P02 — Conforto ambiental

Monitorar condições ambientais das salas. **CONFIRMADO.** O projeto não utilizará captação de áudio.

Investigar sensores, grandezas ambientais, limites operacionais, precisão, frequência de amostragem, calibração e apresentação dos dados.

### P03 — Gestão inteligente de resíduos

Monitorar o preenchimento de lixeiras. **CONFIRMADO.** São cinco lixeiras por equipe, com sensores cabeados. O JSN-SR04T impermeável consta como referência da BOM V4 e sua variante está pendente.

Investigar a variante exata, a tensão de alimentação, o nível lógico do sinal Echo, a distância mínima, a compatibilidade com as dimensões das lixeiras, a interferência entre sensores ultrassônicos, os GPIOs necessários, o comprimento máximo dos cabos, o sequenciamento das medições, a conversão da distância em porcentagem e a necessidade de expansão de entradas e saídas.

### P04 — Estação meteorológica

Monitorar condições climáticas e nível de água. **CONFIRMADO.** O nível de água deve ser apresentado de **0 a 100%**. As referências da BOM V4 incluem T1592 e um sensor de nível.

Investigar a identificação e documentação do T1592, os sensores meteorológicos, o método de medição de nível, a calibração, a proteção ambiental, o registro histórico e o tratamento de medições inválidas.

### P05 — Compostagem inteligente

Monitorar condições relevantes ao processo de compostagem. **CONFIRMADO.** A aquisição na BOM deve contemplar apenas os componentes eletrônicos deste projeto.

Investigar sensores, grandezas monitoradas, faixas de medição, proteção dos sensores, umidade e temperatura ambientais, calibração, limites dos parâmetros e registro de dados.

## BOM V4 — Referência inicial

A relação abaixo é parcial e vem do handoff do gestor. Seus itens são referências de trabalho sem homologação. A BOM V4 integral está pendente de recuperação ([Q-001](open_questions.md#q-001)). Quantidades, variantes e demais componentes dependem da fonte original e da revisão técnica.

| Item | Referência |
| --- | --- |
| ESP32-S3 N16R8 | Referência inicial de hardware. Fabricante, modelo e variante da placa pendentes. |
| Display TFT ST7735 | Variante, interface e resolução pendentes. |
| Módulo microSD | Características elétricas pendentes. |
| Cartão microSD de 8 GB | Referência do handoff. |
| Módulo RTC DS3231 | Variante e compatibilidade da bateria pendentes. |
| Fonte de 5 V / 3 A | Capacidade para os perfis de maior consumo pendente de verificação. |
| Caixa Patola transparente | Dimensões pendentes. |
| Válvula elétrica de 12 V / 2 A | Referência para P01, pendente de confirmação. |
| Sensor ultrassônico JSN-SR04T | Referência para P03, variante pendente. |
| T1592 | Referência para P04, identificação pendente. |
| Sensor de nível | Referência para P04, método de medição pendente. |

O handoff menciona uma placa de fenolite de **5 × 7 cm**. Confirme sua inclusão na BOM original antes de adotá-la. A revisão da BOM é a primeira atividade técnica após o scaffolding, no GATE-002 autorizado separadamente.

## Arquitetura inicial proposta

**PROPOSTO.** Usar uma central de hardware padronizada com periféricos específicos por projeto, um firmware modular compartilhado com perfis P01 a P05 e um aplicativo compartilhado com interface adaptada ao perfil ativo. Separar drivers de sensores, drivers de atuadores, regras de automação, gerenciamento de configurações, comunicação, interface local, registro de dados, diagnóstico e segurança operacional.

É desejável preservar a operação essencial da central sem conexão permanente com o aplicativo. A viabilidade da arquitetura e o grau de compartilhamento dos circuitos serão avaliados por perfil. Consulte as propostas do [registro de decisões](decisions.md#adr-012).

## Aplicativo de controle

As especificações futuras deverão tratar de identificação de centrais, conexão à central autorizada, visualização de sensores, estados dos atuadores, indicadores, alertas e dados históricos quando viáveis, alteração de parâmetros permitidos, consulta a configurações atuais, restauração autorizada de configurações e identificação de falhas de comunicação.

Investigar compatibilidade com Chromebooks, computadores Windows, navegadores e, se necessário, dispositivos móveis. Aplicativo web, PWA, aplicativo nativo e solução híbrida são opções em avaliação. O framework permanece **PENDENTE**.

## Comunicação

**Candidatas para avaliação.** Wi-Fi em rede local, Wi-Fi em modo Access Point, Bluetooth Low Energy, USB, HTTP, WebSocket, MQTT e outras alternativas justificadas. A seleção está **PENDENTE**.

Avaliar compatibilidade com Chromebooks, infraestrutura escolar, segurança, facilidade de uso, necessidade de internet, comunicação simultânea, identificação de equipes, latência, consumo de recursos, manutenção, custo e funcionamento offline.

## Stack tecnológica

| Área | Situação |
| --- | --- |
| Microcontrolador de referência e configuração inicial de memória | ESP32-S3 N16R8, referência de trabalho. |
| Placa de desenvolvimento exata | PENDENTE. |
| Framework de firmware | PENDENTE. Avaliar Arduino Framework e ESP-IDF. |
| Ambiente de compilação | PENDENTE. |
| Framework do aplicativo | PENDENTE. |
| Protocolo de comunicação | PENDENTE. |
| Banco de dados | PENDENTE. |
| Hospedagem | PENDENTE. |
| Sistema operacional alvo | PENDENTE DE ESPECIFICAÇÃO. |

## Roadmap técnico preliminar

| GATE | Objetivo |
| --- | --- |
| GATE-000 | Scaffolding e governança do repositório. |
| GATE-001 | Contextualização técnica inicial. |
| GATE-002 | Recuperação, auditoria e revisão da BOM V4. Entregável pretendido é a BOM V5 revisada para análise e aprovação. |
| GATE-003 | Arquitetura elétrica e dimensionamento. |
| GATE-004 | Pinagem, esquemas eletrônicos e conectores. |
| GATE-005 | Seleção da stack tecnológica. |
| GATE-006 | Desenvolvimento do firmware base. |
| GATE-007 | Protocolo de comunicação entre a central e o aplicativo. |
| GATE-008 | Desenvolvimento do aplicativo de controle. |
| GATE-009 | Implementação dos perfis P01 a P05. |
| GATE-010 | Montagem e testes da central piloto. |
| GATE-011 | Homologação física dos cinco projetos. |
| GATE-012 | Montagem e validação das dez centrais. |

A ordem pode ser revista por decisão documentada. Quando necessário, a prototipagem física poderá ser antecipada com autorização específica para validar premissas elétricas antes de investimentos maiores. Os resultados dos GATES executados constam no [histórico](run_log.md). O GATE-002 permanece **NOT_STARTED** e exige autorização própria.

### Orientação futura para a BOM V5

Preservar a BOM V4 original e vincular cada item da V5 ao registro de origem, indicando se foi mantido, alterado, adicionado ou removido. Registrar itens novos e mudanças com justificativa. Preparar a lista para análise e aprovação.

**Campos por componente**

| Grupo | Campos |
| --- | --- |
| Identificação | ID do componente, categoria, projeto relacionado, descrição, fabricante, modelo e variante. |
| Quantidades | Quantidade por central, por equipe, total e de reserva. |
| Características | Tensão de operação, corrente nominal, corrente máxima, interface, níveis lógicos, dimensões, compatibilidade e proteções necessárias. |
| Referência e custo | Datasheet, fornecedor, preço unitário, preço total e data da pesquisa. |
| Situação | Status de validação e observações. |

**Categorias de materiais**

- A. Componentes comuns às centrais.
- B. Componentes específicos do P01.
- C. Componentes específicos do P02.
- D. Componentes específicos do P03.
- E. Componentes específicos do P04.
- F. Componentes específicos do P05.
- G. Alimentação e proteção.
- H. Montagem e conectores.
- I. Materiais de bancada.
- J. Componentes de reserva.

Apurar separadamente os custos de uma central piloto, uma central individual, dez centrais, periféricos por projeto, componentes compartilhados e estoque de reserva. Identificar os itens compartilhados e evitar sua contagem duplicada nos totais.
