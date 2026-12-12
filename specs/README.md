# Especificações técnicas

Crie especificações por tarefa autorizada, com numeração sequencial no formato `SPEC-001-nome-da-especificacao.md`, `SPEC-002-nome-da-especificacao.md` e assim por diante. Na etapa SPECIFY, descreva o problema, requisitos e critérios verificáveis. Resolva questões em CLARIFY, planeje em PLAN e desdobre o trabalho em TASKS. Obtenha aprovação da especificação antes de IMPLEMENT. Registre evidências em VERIFY e confronte-as com os critérios de aceite em CONVERGE. Vincule as decisões, questões e o GATE pertinente.

## Conteúdo obrigatório

1. Identificação.
2. Status.
3. Contexto e problema.
4. Objetivo.
5. Escopo.
6. Fora de escopo.
7. Requisitos funcionais.
8. Requisitos não funcionais.
9. Arquitetura relevante.
10. Dependências.
11. Restrições.
12. Riscos.
13. Questões em aberto.
14. Plano de implementação.
15. Critérios de aceite.
16. Plano de testes e estratégia de validação.
17. Evidências de validação.
18. Histórico de alterações.

Distinga requisitos de hardware e software, com critérios de aceite e verificação próprios. Registre o alcance e as limitações das evidências conforme o [AGENTS.md](../AGENTS.md).

## Conteúdo por natureza da especificação

- **Eletrônica.** Quando aplicável, inclua BOM, datasheets, pinagem, diagrama elétrico, orçamentos de corrente e potência, análise de níveis lógicos, circuitos de proteção, tolerâncias e procedimentos de montagem e de teste em bancada.
- **Firmware.** Inclua interfaces, estados, eventos, drivers, limites operacionais, tratamento de falhas, persistência, comunicação e compatibilidade.
- **Aplicativo.** Inclua usuários, permissões, fluxos, telas, contratos de comunicação, validação, estados de erro e compatibilidade.

A criação de especificações de implementação está fora do escopo dos GATES 000 e 001.

## Especificações de engenharia

- [SPEC-002 · Arquitetura elétrica](SPEC-002-arquitetura-eletrica.md).
- [SPEC-003 · Arquitetura mecânica](SPEC-003-arquitetura-mecanica.md).
