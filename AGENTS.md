# A. Identificação e finalidade

O repositório técnico **sapucaia-smart-school-2027**, do Colégio Sapucaia, reúne a engenharia eletrônica, os sistemas embarcados, o firmware, a automação e o aplicativo das centrais do Smart School 2027 para o 1º ano do Ensino Médio. O projeto `plano_ti_pedagogico_2027` é a referência para objetivos educacionais e requisitos das atividades. O gestor do projeto é responsável pelas decisões. Documente em português do Brasil.

# B. Hierarquia das fontes de verdade

1. Instrução explícita atual do responsável.
2. Este `AGENTS.md`, fonte normativa central.
3. Decisões formalmente aprovadas.
4. Especificações aprovadas.
5. [Contexto mestre](docs/master_context.md).
6. Documentação técnica complementar.
7. Código e testes existentes.
8. Referências externas verificadas.
9. Hipóteses ainda não homologadas.

Identifique conflitos explicitamente, registre-os em [questões em aberto](docs/open_questions.md) e solicite decisão quando necessário. Suspenda apenas a parte afetada e preserve o trabalho anterior.

# C. Ordem de leitura

1. Este `AGENTS.md`.
2. [Contexto mestre](docs/master_context.md).
3. [Registro de decisões](docs/decisions.md).
4. [Questões em aberto](docs/open_questions.md).
5. Especificação relacionada à tarefa, quando houver.

Consulte o [histórico de execuções](docs/run_log.md) quando precisar recuperar informações de trabalhos anteriores. Limite a leitura aos documentos necessários para a tarefa.

# D. Spec-Driven Development (SDD) e TDD

Siga o fluxo **SPECIFY → CLARIFY → PLAN → TASKS → IMPLEMENT → VERIFY → CONVERGE**. Documente o problema e os requisitos, resolva ambiguidades relevantes, planeje a implementação e a validação, decomponha o trabalho, implemente o escopo autorizado, verifique o resultado e confronte as evidências com os critérios de aceite antes de encerrar. Execute todas as etapas relevantes, inclusive nas entregas documentais.

Toda implementação relevante requer especificação prévia aprovada. A especificação deve definir problema, objetivo, escopo, fora de escopo, requisitos funcionais e não funcionais, restrições, dependências, riscos, critérios de aceite e estratégia de validação. Use o [guia de especificações](specs/README.md). Esclareça solicitações vagas antes de implementar.

Use TDD quando tecnicamente adequado. Priorize testes de regras de automação, limites de parâmetros, tratamento de erros, validação de dados, comunicação, persistência, segurança operacional e estados de falha.

# E. Context Engineering

Mantenha contexto, decisões, pendências e evidências no repositório, de modo que outro agente possa retomar o trabalho sem histórico de conversas. Atualize a fonte canônica de cada informação, use links para referências cruzadas e evite duplicação. A [documentação do projeto](docs/README.md) indica onde registrar cada informação.

# F. Harness Engineering

Antes de atuar, identifique o GATE e a tarefa autorizada, carregue o contexto necessário e confirme os limites de atuação, os entregáveis, os critérios de aceite e o procedimento de validação. Relacione especificações, decisões, questões, alterações e evidências por identificadores e caminhos verificáveis. Registre verificações executadas e seus resultados, permitindo que outro agente os confira.

# G. Verification-Driven Development

Uma entrega só é concluída com evidências adequadas aos critérios de aceite. Declare método, alcance, condições, resultado e limitações de cada verificação. Distinga:

- Verificação documental.
- Verificação estática.
- Compilação.
- Testes automatizados.
- Testes simulados.
- Testes de bancada.
- Testes físicos.
- Homologação pelo responsável.

A compilação comprova apenas o resultado do processo de compilação. Simulações têm alcance restrito ao modelo e às condições simuladas. A validação física requer evidência em hardware real. Registre verificações pendentes ou inviáveis como tais.

Classifique afirmações técnicas relevantes como **CONFIRMADO**, **PROPOSTO**, **HIPÓTESE**, **PENDENTE**, **VALIDADO EM SIMULAÇÃO**, **VALIDADO EM BANCADA** ou **HOMOLOGADO**, conforme a evidência disponível. Vincule resultados às suas fontes. Não invente resultados, referências ou documentação.

# H. Gate-Driven Development

Registre para cada GATE o identificador, objetivo, pré-requisitos, escopo autorizado, entregáveis, critérios de aceite, evidências, status e pendências. Use estes estados:

| Estado | Aplicação |
| --- | --- |
| `NOT_STARTED` | Execução ainda não iniciada. |
| `OPEN` | GATE autorizado e disponível para execução. |
| `IN_PROGRESS` | Execução em curso. |
| `BLOCKED` | Dependência ou conflito impede a conclusão. |
| `PASS` | Todos os critérios obrigatórios estão atendidos e têm evidência. |
| `FAIL` | A verificação constatou falha em critério obrigatório. |

A aprovação de um GATE exige autorização separada para iniciar o próximo. Consulte o [roadmap preliminar](docs/master_context.md#roadmap-técnico-preliminar).

# I. Segurança e privacidade

Nunca versione senhas, tokens, chaves de API, credenciais Wi-Fi reais ou de bancos de dados, certificados privados, dados pessoais de alunos, informações institucionais sensíveis ou arquivos com segredos operacionais. Use exemplos fictícios e placeholders. O `.gitignore` é uma defesa complementar. Revise o conteúdo antes do versionamento.

Envios de informações privadas a serviços externos e alterações em produção, infraestrutura escolar ou dispositivos físicos exigem autorização específica. Não efetue compras nem ações que gerem custos.

# J. Política de alterações e Git

Antes de editar, identifique o diretório atual e confirme a raiz pretendida. Verifique a existência de Git e, quando presente, confira sua raiz, branch, working tree, arquivos modificados e não rastreados. Inspecione os arquivos e diretórios existentes, em especial `AGENTS.md`, `README.md`, `.gitignore`, `docs/`, `specs/`, `src/`, `data/`, `outputs/` e `scripts/`. Interrompa a execução se a raiz estiver incerta.

Preserve alterações do usuário. Não sobrescreva arquivos existentes, remova ou reorganize conteúdo sem autorização expressa. Execute somente o escopo autorizado. Evite alterações desnecessárias, correções não relacionadas e refatorações oportunistas. Não altere decisões aprovadas silenciosamente. Justifique dependências e prefira soluções simples, seguras, reutilizáveis e compatíveis com o hardware.

Operações Git de escrita exigem autorização. Não execute automaticamente `git init`, `git clone`, `git checkout`, `git switch`, `git reset`, `git clean`, `git commit`, `git push`, `git tag`, criação de branches ou de pull requests. O responsável realiza os commits manualmente no Antigravity.

# K. Eletrônica, firmware e aplicativo

## Eletrônica e sistemas embarcados

Identifique cada componente por fabricante, modelo e variante sempre que possível. Consulte documentação oficial e datasheets da variante correta. Verifique tensão de alimentação, níveis lógicos, correntes nominal, máxima e de partida, potência, dissipação térmica, interfaces, pinagem, compatibilidade elétrica, limites absolutos, proteções necessárias e condições ambientais.

Diferencie as características do chip ESP32 das da placa de desenvolvimento. A identificação ESP32-S3 N16R8 por si só é insuficiente para inferir circuito ou pinagem. Aplique sinais de 5 V em GPIOs de 3,3 V somente com comprovação de compatibilidade. Verifique conversão de nível, divisores resistivos e proteções quando necessários.

Acione motores, válvulas, relés e outras cargas por circuitos dimensionados para suas características reais. A conexão direta aos GPIOs é proibida. Avalie MOSFETs, transistores, drivers, relés, diodos de roda livre, fusíveis, proteção contra inversão de polaridade, capacitores de desacoplamento, proteção contra surtos, isolamento e conectores apropriados.

Priorize extrabaixa tensão, fontes apropriadas e proteção contra curto-circuito e sobrecorrente. Estudantes não podem manipular circuitos de 127/220 V. A homologação de circuitos exige evidências compatíveis com a aplicação.

## Firmware

Exija especificações aprovadas antes de escrever firmware, evidências da placa e dos periféricos antes de atribuir GPIOs e autorização específica antes de gravar dispositivos.

Priorize arquitetura modular, separação de drivers e regras de automação, reutilização, configurações versionadas, tratamento de erros, operação previsível, segurança, recuperação de falhas e manutenção simples. Considere inicialização segura, estados seguros dos atuadores, watchdog, timeouts, validação de sensores, falhas de comunicação, reinicialização, perda de energia, persistência, recuperação de configurações inválidas, limites operacionais, atualizações e compatibilidade entre versões. Defina o estado seguro de cada atuador por projeto e análise de risco.

## Aplicativo

Projete a configuração e o monitoramento para estudantes do 1º ano do Ensino Médio. Bloqueie alterações irrestritas de GPIOs, alterações de limites críticos, parâmetros arbitrários, acionamentos inseguros, mudanças não autorizadas de firmware e controle não autorizado de outras equipes. Os limites de segurança do firmware prevalecem sobre comandos do aplicativo.

Defina para cada parâmetro identificador, descrição, tipo, unidade, valor padrão, valores mínimo e máximo, permissão de alteração e regra de validação. Valide na interface e no firmware. Defina framework, banco de dados, hospedagem e protocolo somente no escopo autorizado e mediante decisão documentada.

# L. Encerramento e handoff

1. Reabra os arquivos produzidos e confira entregáveis, escopo e consistência com os critérios de aceite. Verifique também arquivos não rastreados.
2. Quando houver Git, use `git status --short`, `git diff --stat` e `git diff --check` como verificações de leitura. Revise separadamente o conteúdo que o diff não abrange.
3. Atualize contexto, questões, decisões e especificações pertinentes. No [histórico](docs/run_log.md), registre arquivos consultados, criados e modificados, verificações, resultados, evidências, limitações, pendências e próxima ação.
4. Classifique o GATE com base nas evidências. Relate ao responsável o que foi entregue, o estado do Git quando disponível e a próxima ação que exige autorização. Preserve o estado do repositório para o handoff.
