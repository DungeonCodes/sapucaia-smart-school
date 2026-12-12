# Contexto técnico inicial

## Contexto institucional e escopo

**CONFIRMADO.** O Colégio Sapucaia desenvolverá em 2027 o Smart School com estudantes do 1º ano do Ensino Médio. O planejamento em `plano_ti_pedagogico_2027` permanece como referência para os objetivos educacionais e requisitos das atividades. Este repositório tem responsabilidade exclusivamente técnica.

O escopo abrange engenharia eletrônica, revisão de materiais, arquitetura das centrais, especificações de hardware, desenvolvimento de firmware e aplicativo, comunicação entre dispositivos, testes técnicos, montagem, homologação e documentação de manutenção. As decisões formais e as propostas estão no [registro de decisões](decisions.md).

## Objetivo e dimensionamento

Desenvolver centrais inteligentes baseadas em ESP32 para cinco projetos de automação e monitoramento ambiental. O responsável técnico desenvolverá, programará, montará e testará as centrais antes do uso pelos estudantes, além de conduzir o desenvolvimento principal do firmware e do aplicativo. Os estudantes usarão o aplicativo para visualizar informações e alterar apenas parâmetros autorizados. Poderão interagir com sensores e atuadores dentro dos limites de cada projeto. O desenvolvimento do firmware principal fica a cargo do responsável técnico.

O dimensionamento inicial prevê **dez centrais para cinco projetos**. A aprovação de planejamento recuperada prevê duas turmas com cinco equipes cada, uma por projeto em cada turma, e uma central por equipe. A atribuição operacional permanece em [Q-030](open_questions.md#q-030). A arquitetura deverá priorizar padronização, modularidade, reutilização, manutenção, redução de custos, facilidade de montagem, segurança e expansibilidade.

**PROPOSTO.** Desenvolver e homologar uma central piloto antes da produção em escala ([ADR-014](decisions.md#adr-014)).

## Projetos atendidos

### P01 — Irrigação inteligente

Monitorar a umidade e acionar a irrigação de modo controlado. A V4 indica sensor capacitivo de umidade do solo, válvula NF de **12 V DC** e fonte fechada de **12 V / 2 A**. A corrente da válvula está **PENDENTE**. A divergência com o handoff está registrada em D-003.

Investigar o tipo e a calibração do sensor, o driver da válvula, a corrente real, a proteção contra cargas indutivas, o tempo máximo de acionamento, a prevenção de irrigação excessiva e o comportamento em caso de falha do sensor.

### P02 — Conforto ambiental

Monitorar condições ambientais das salas. **CONFIRMADO.** O projeto não utilizará captação de áudio. A linha do microfone consta na V4 histórica e está marcada como divergente em D-001.

Investigar sensores, grandezas ambientais, limites operacionais, precisão, frequência de amostragem, calibração e apresentação dos dados.

### P03 — Gestão inteligente de resíduos

Monitorar o preenchimento de lixeiras. **CONFIRMADO.** São cinco lixeiras existentes por equipe, com sensores cabeados. A BOM V4 registra JSN-SR04T ou AJ-SR04M. A variante exata está pendente.

Investigar a variante exata, a tensão de alimentação, o nível lógico do sinal Echo, a distância mínima, a compatibilidade com as dimensões das lixeiras, a interferência entre sensores ultrassônicos, os GPIOs necessários, o comprimento máximo dos cabos, o sequenciamento das medições, a conversão da distância em porcentagem e a necessidade de expansão de entradas e saídas.

### P04 — Estação meteorológica

Monitorar condições climáticas e nível de água. **CONFIRMADO.** O nível de água deve ser apresentado de **0 a 100%** da faixa calibrada. O T1592 é a referência da V4 para o próprio sensor de nível.

Investigar a identificação e documentação do T1592, os sensores meteorológicos, o método de medição de nível, a calibração, a proteção ambiental, o registro histórico e o tratamento de medições inválidas.

### P05 — Compostagem inteligente

Monitorar condições relevantes ao processo de compostagem. **CONFIRMADO.** A aquisição na BOM deve contemplar apenas os componentes eletrônicos deste projeto.

Investigar sensores, grandezas monitoradas, faixas de medição, proteção dos sensores, umidade e temperatura ambientais, calibração, limites dos parâmetros e registro de dados.

## BOM V4 e requisitos recuperados

A origem é o projeto CENTRAL em `C:\Users\tisap\Documents\GitHub\plano_ti_pedagogico_2027\docs\rascunhos\1_medio\2027\central_inteligente_esp32`. O cenário B da V4 foi aprovado para planejamento. A placa de fenolite de **5 × 7 cm** consta na aprovação histórica.

- [BOM V4 original](../hardware/bom/references/BOM_V4_ORIGINAL.md), [proveniência](../hardware/bom/references/BOM_V4_PROVENANCE.md) e [CSV canônico](../hardware/bom/BOM_V4_CONSOLIDADA.csv), com [visão Markdown](../hardware/bom/BOM_V4_CONSOLIDADA.md).
- Requisitos da [central comum](requirements/REQ_CENTRAL_COMUM.md), [P01](requirements/REQ_P01_IRRIGACAO.md), [P02](requirements/REQ_P02_CONFORTO_AMBIENTAL.md), [P03](requirements/REQ_P03_RESIDUOS.md), [P04](requirements/REQ_P04_ESTACAO_METEOROLOGICA.md) e [P05](requirements/REQ_P05_COMPOSTAGEM.md).

As divergências mais relevantes envolvem captação de áudio no P02, leitor SD integrado, corrente da válvula, alternativas do sensor P03, caixa de referência e proteção A19. Consulte o [relatório](../outputs/GATE-002A/RELATORIO_RECUPERACAO.md#divergências) e as [questões](open_questions.md). A recuperação encerrou [Q-001](open_questions.md#q-001).

## Arquitetura de referência

**APROVADA EM CONCEITO.** Arquitetura híbrida com dez centrais padronizadas e periféricos por projeto. A REV1 inclui gabinete Steck transparente, expansão com ESP32 removível, fonte externa de referência 5 V / 3 A, P4 de painel, interruptor DC, proteção interna, distribuição paralela e passagem mecânica de cabos. AHT20 é a diretriz para P02 e PCA9685 é o candidato principal para sinalização P03. A engenharia elétrica, os SKUs, o gabarito e a vedação global seguem pendentes. [ADRs](decisions.md#adr-016) · [Arquitetura](../hardware/architecture/README.md) · [BOM REV1](../hardware/bom/BOM_V5_REV1.md)

**PROPOSTO.** Usar firmware modular compartilhado com perfis P01 a P05 e aplicativo compartilhado com interface adaptada ao perfil ativo. Separar drivers, automação, configuração, comunicação, interface local, registro, diagnóstico e segurança.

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
| GATE-002D | Registro das decisões conceituais e padronização da REV1. |
| GATE-003 | Engenharia elétrica e mecânica. |
| GATE-004 | Pinagem, esquemas elétricos e detalhamento dos suportes. |
| GATE-004A | BOM executiva para aquisição do piloto. |
| GATE-005 | Seleção da stack tecnológica. |
| GATE-006 | Desenvolvimento do firmware base. |
| GATE-007 | Protocolo de comunicação entre a central e o aplicativo. |
| GATE-008 | Desenvolvimento do aplicativo de controle. |
| GATE-009 | Implementação dos perfis P01 a P05. |
| GATE-010 | Montagem e testes da central piloto. |
| GATE-011 | Homologação física dos cinco projetos. |
| GATE-012 | Produção e validação das dez centrais após homologação do piloto. |

A ordem pode ser revista por decisão documentada. A prototipagem física requer autorização específica. **GATE-002A a GATE-003 estão `PASS` documental.** A próxima etapa autorizável é **GATE-004**, ainda `NOT_STARTED`. A REV1 permanece referência e a compra do lote depende do piloto homologado. Os ensaios eletromecânicos do piloto podem ser iniciados com carga limitada e instrumentos após autorização, antes de concluir o software. [Relatório 002D](../outputs/GATE-002D/RELATORIO_PADRONIZACAO_V5.md) · [Relatório 003](../outputs/GATE-003/RELATORIO_ARQUITETURA_ELETROMECANICA.md)

### Arquitetura candidata do GATE-003

**PROPOSTO.** Separar regulação da DevKit e alimentação periférica, com proteção reversa, seccionamento DC e dois blocos WAGO independentes. P03 mantém cinco ramais cabeados, seleção e captura temporal, PWM separado e chicote de oito vias para ensaio. A montagem estuda base removível, moldura elevada do display, suportes WAGO e furação específica por perfil. Medir gabinete, ancoragens e módulos no piloto antes de definir placas, suportes ou recortes. [Elétrica](../hardware/architecture/ARQUITETURA_ELETRICA_GERAL.md) · [Mecânica](../hardware/mechanical/README.md) · [Pendências](open_questions.md)

### Parecer eletrônico do GATE-002B

**PROPOSED.** Central híbrida C com núcleo comum e periféricos específicos. A matriz documental cobre 73 linhas e propõe realocar sensores e acionamento, retirar áudio histórico do escopo do P02 e reavaliar proteção de entrada, montagem e conector das sondas. A configuração final da placa comercial, leitores, RTC, cabos e alimentação depende dos ensaios documentados.

O P03 cabeado permanece com cinco lixeiras. A hipótese direta requer 39 GPIO frente a 24 candidatos na DevKit N16R8 de referência. A solução cabeada de seleção com captura temporal e PWM local é candidata de 20 sinais e exige validação. A corrente P03 é estimativa de 0,32/0,80/1,39 A a 5 V em três regimes. A proteção A19 e o caminho de 3,3 V precisam de revisão. Consulte a [matriz de auditoria](../hardware/bom/BOM_V4_AUDITORIA.md), os [orçamentos](../hardware/analysis/README.md) e o [relatório](../outputs/GATE-002B/RELATORIO_AUDITORIA_TECNICA.md).

### Orientação futura para a BOM V5

A [BOM V5 candidata](../hardware/bom/BOM_V5_CANDIDATA.md) usa a arquitetura híbrida C em escopo `PROPOSED`. Inclui [cotações brasileiras](../hardware/bom/COTACOES_V5.csv), [quatro cenários](../hardware/bom/CENARIOS_AQUISICAO_V5.md) e o [mapa dos 73 IDs V4](../hardware/bom/COMPARATIVO_BOM_V4_V5.md). As seleções de proteção de entrada, driver P01 e interfaces P03 permanecem condicionadas à engenharia e ao piloto. Os subtotais são parciais. O gestor ainda deve confirmar inventário, faixa do nível, geometria das lixeiras e orçamento. Consulte o [relatório 002C](../outputs/GATE-002C/RELATORIO_BOM_V5_CANDIDATA.md).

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
