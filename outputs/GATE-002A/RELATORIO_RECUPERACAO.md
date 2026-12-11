# Relatório de recuperação — GATE-002A

**Status final** — `PASS` documental. **Data** — 11/12/2026.

## Origem e documentos

- **Projeto CENTRAL** — `C:\Users\tisap\Documents\GitHub\plano_ti_pedagogico_2027\docs\rascunhos\1_medio\2027\central_inteligente_esp32`.
- **BOM original** — `BOM_CONSOLIDADA_PROJETOS_2027.md`, dentro da pasta acima. A matriz é `fonte_bom_central_esp32_2027.json`.
- **Fontes complementares** — BOM comum, fichas P01–P05, decisões de 08/12, pesquisa de preços, requisitos da central e aplicativo, matrizes elétrica e de sensores, arquitetura, protocolo, segurança, histórico e cotação REV2. O inventário por arquivo, caminho, commit e hash está na [proveniência](../../hardware/bom/references/BOM_V4_PROVENANCE.md).
- **Versões e aprovação** — Rascunho de 07/12, V3 arquivada e V4 de 08/12. O cenário B da V4 é aprovado para planejamento. A revisão REV2 é comercial, com projeções e cobertura próprias. Não foi localizada uma BOM posterior à V4. Compra e homologação física seguem fora do aceite documental.

## Inventário e custos históricos

Valores em reais, cenário B e sem frete. As linhas a cotar ficam fora do subtotal conhecido.

| Bloco original | Escopo | Registros | Soma das quantidades das linhas | Subtotal conhecido | Linhas a cotar |
| --- | --- | ---: | ---: | ---: | ---: |
| A | Central comum, alimentação, proteção e montagem | 37 | 630 | 4.290,30 | 1 |
| B | P01 | 3 | 6 | 180,36 | 0 |
| C | P02, com microfone histórico | 2 | 4 | 97,60 | 0 |
| D | P03 | 6 | 80 | 557,30 | 3 |
| E | P04 | 2 | 4 | 173,80 | 0 |
| F | P05 | 3 | 8 | 48,86 | 0 |
| G | Opcionais e expansões em avaliação | 5 | 6 | 53,70 | 0 |
| H | Reposição comparativa | 7 | 20 | 381,65 | 0 |
| I | Bancada compartilhada | 8 | 20 | 1.066,10 | 0 |
| A–F | **Obrigatório no cenário histórico B** | **53** | **732** | **5.348,22** | **4** |
| A–I | Todos os registros e escopos | **73** | **778** | **6.849,67** | **4** |

A soma de quantidades mistura peças, pacotes, conjuntos e dez ocorrências de M08, função integrada ao ESP32. Sem contar M08, são 768 unidades de fornecimento heterogêneas, 722 em A–F. Os 60 pacotes A03–A05 representam 600 cabos. A composição física de outros conjuntos não está completa, portanto o total exato de peças não é determinável. O bloco J original descreve materiais das equipes sem itens estruturados, preços ou quantidades. As dez lixeiras citadas para P03 são existentes e a central por equipe já pertence ao bloco A.

A V4 informa **R$ 429,03 + 1 linha a cotar** no cenário A de uma central e **R$ 6.206,28 + 4 linhas a cotar** no C, com 12 centrais. O piloto com uma central e expansões registra **R$ 957,99 + 4 linhas a cotar** em eletrônica, além de R$ 645,00 em ferramentas e R$ 83,31 em consumíveis. São referências de 08/12/2026. A soma A–I acima reúne escopos distintos e não é o orçamento obrigatório. A cotação histórica REV2 inclui projeções separadas, como R$ 4.802,98 para cenário nacional multiloja e R$ 4.322,28 para cenário híbrido. Elas não substituem os valores registrados na V4.

## Divergências

| ID | Nível | Assunto | Evidência e motivo do nível | Tratamento |
| --- | --- | --- | --- | --- |
| D-001 | CRITICAL | P02 e captação | A V4 e a ficha P02 incluem dois INMP441 e amostras de áudio em RAM para agregação. A instrução vigente e ADR-005 proíbem captação. Importar esse comportamento violaria uma restrição expressa de privacidade. | Preservada a linha P02-01 como histórica. Excluir captação dos requisitos aplicáveis. Q-009 e Q-031. |
| D-002 | HIGH | Leitor SD | O handoff previa módulo microSD separado. A V4 usa leitor integrado ao TFT ST7735 (M15), cartão G-SD e nenhum segundo leitor como item. A diferença afeta BOM, SPI, montagem e pinos. | Validar tipo de slot, adaptador, pinagem, níveis, MISO e compatibilidade. Q-003, Q-004 e Q-018. |
| D-003 | HIGH | Corrente da válvula | O handoff atribuiu 12 V / 2 A à válvula. A ficha P01 separa válvula NF de 12 V e fonte P01-02 de 12 V / 2 A. Confundir capacidade da fonte com consumo da carga afeta proteção e acionamento. | Corrente de partida e regime permanecem sem valor confirmado. Q-007 e Q-017. |
| D-004 | MEDIUM | Caixa | O handoff menciona Patola. V4 identifica como referência Schuhmacher Multibox transparente 185 × 155 × 85 mm, com preço de captura docente. A diferença impacta montagem, dimensões úteis e custo. | SKU e condições após montagem pendentes. Q-015 e Q-016. |
| D-005 | HIGH | Ultrassônico P03 | O handoff menciona JSN-SR04T. A fonte admite também AJ-SR04M, com preço histórico para JSN-SR04T OEM. O material técnico aponta variantes com condições distintas de alimentação, alcance, zona cega e níveis. | Preservadas as alternativas e oferta de referência. A confirmação do lote e do cabo continua em Q-010, Q-011 e Q-018. |
| D-006 | MEDIUM | Nível do P04 | O handoff lista T1592 e sensor de nível separadamente. Na V4, P04-02 é a própria referência T1592 de nível analógico. Contar os dois nomes como peças distintas duplicaria a linha. | Um item no CSV, com duas unidades históricas e faixa/calibração pendentes. Q-012 e Q-013. |
| D-007 | MEDIUM | Preço do TFT | A ficha apresenta R$ 49,90 para orçamento e outra captura de R$ 34,93 a confirmar. A diferença afeta projeções, sem alterar o preço definido para o cenário B. | Manter ambos com sua origem. R$ 49,90 permanece na coluna do cenário B. |
| D-008 | MEDIUM | Stack e escopo de arquitetura | A origem documenta BLE GATT, automação local e aplicativo/firmware universais. No destino, a escolha de protocolo e a arquitetura técnica continuam abertas ou propostas. Confundir o alcance autorizaria decisões prematuras. | Registrar especificações de origem como referência, sem promoção de ADR-012 a ADR-016. Q-019 a Q-025, conforme aplicável. |
| D-009 | LOW | Rótulos de identificação | C04 cita CENTRAL-01 a CENTRAL-12, e PROTOCOLO_COMUNICACAO.md, linha 13, usa SAP-C01 a SAP-C10. A discrepância afeta o mapa de rótulos e a identificação da central. | Preservar as referências históricas. Q-033. |
| D-010 | HIGH | Proteção de entrada A19 | A V4 atribui 3 A ao 1N5819. A cotação REV2, linha 64, reporta 1 A de corrente retificada média na ficha que cita. A divergência afeta a adequação da proteção de entrada. | Preservar a especificação original. A menção ao 1N5822 na REV2 é candidata, sem substituição. Q-017 e Q-032. |
| D-011 | LOW | Versões e projeções comerciais | O rascunho, a V3 e os preços da REV2 são registros de escopos distintos. A REV2 projeta alternativas comerciais e não constitui nova versão de engenharia. Usá-la como BOM alteraria a referência histórica. | V4 continua a referência, com preços fornecidos e cenários originais. |

## Dados ausentes e questões

- **Encerrada** — Q-001. A cópia Markdown integral, o vínculo ao JSON, o commit e os hashes sustentam o encerramento.
- **A cotar na origem** — A23, P03-02, P03-03 e P03-04. Os campos de preço correspondentes ficam vazios no CSV.
- **Pendentes** — Q-002 a Q-030 seguem abertas. Q-031 a Q-033 registram o conflito de escopo e os dados pendentes de proteção e identificação. Ressalvas das linhas incluem fabricante da placa comercial, variantes, características elétricas de exemplares, modelos de conectores, proteção e metragem dos ramais. As unidades-base e as referências de preço foram preservadas, sem assumir valor zero em ausência de dados.
- **Distribuição** — O plano de duas equipes por projeto foi recuperado. A atribuição de centrais a equipes e a revisão do plano operacional permanecem em Q-030.
- **Requisitos** — 32 registros com localização de origem. O histórico conflitante do P02 foi preservado com status explícito. As condições de compra, montagem em escala e homologação física permanecem pendentes.

## Verificações de aceite

- Cópia integral byte a byte e SHA-256 verificados. A proveniência fixa os arquivos de origem em seus commits e mantém os links relativos da cópia tal como no original.
- Conferidos 73 IDs únicos e correspondentes no JSON, no Markdown original, no CSV e na representação Markdown. Quantidades e preços históricos foram conferidos por linha, incluindo o preço zero de M08 e os preços herdados por referência.
- Conferidos os seis documentos de requisitos, as referências internas e as condições documentais das decisões. Credenciais verificadas por revisão e busca por padrões. A [SPEC-001](../../specs/SPEC-001-auditoria-bom.md) está `DRAFT`.
- Conferidos Git e arquivos não rastreados. A origem permaneceu limpa e com o mesmo HEAD. Evidências no [RUN-003](../../docs/run_log.md#run-003--gate-002a).
- Execução documental, sem auditoria elétrica, substituição, atualização de preços, firmware, aplicativo, compras ou escrita Git.

A próxima etapa autorizável é **GATE-002B — Auditoria técnica dos componentes**.
