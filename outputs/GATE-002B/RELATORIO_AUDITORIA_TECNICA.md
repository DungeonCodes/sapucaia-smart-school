# Relatório de auditoria técnica — GATE-002B

**Status** — `PASS` documental. **Data** — 11/12/2026. **Escopo** — 73 linhas do cenário B da BOM V4, incluindo opcionais, reservas, bancada e a função integrada M08.

| Parecer | Quantidade |
| --- | ---: |
| KEEP | 27 |
| REPLACE | 3 |
| REMOVE | 1 |
| OPTIONAL | 12 |
| RELOCATE | 6 |
| REVIEW | 24 |
| **Total** | **73** |

Os pareceres são recomendações. Os três REPLACE são A02, A19 e P05-03. O único REMOVE é P02-01 por ADR-005. As seis realocações são M02, M03, M04, M05, M06 e R04. As inclusões candidatas foram documentadas à parte. [Matriz completa](../../hardware/bom/BOM_V4_AUDITORIA.md) · [Componentes ausentes](../../hardware/bom/COMPONENTES_AUSENTES_CANDIDATOS.md)

## Arquitetura e riscos determinantes

- **PROPOSED** — Central comum híbrida C com processamento, proteção, TFT/SD, RTC, interface local, expansões e periféricos cabeados específicos. Firmware/app compartilhados são candidatos condicionados a testes de capacidades, autorização e operação autônoma. [Central comum](../../hardware/analysis/ANALISE_CENTRAL_COMUM.md)
- **P03.** Dez sinais Trigger/Echo e quinze saídas de RGB levam a 39 GPIO com a base de 14. A DevKit oficial N16R8 de referência tem 24 candidatos após reservas. Captura com canal selecionado e PWM local é hipótese de 20 sinais, sujeita à integridade temporal, níveis, isolamento de ramos e testes de geometria. [GPIO](../../hardware/analysis/ORCAMENTO_PRELIMINAR_GPIO.md) · [P03](../../hardware/analysis/ANALISE_P03.md)
- **A19.** O 1N5819 Vishay é de 1 A, sob condições de ficha. A V4 atribui 3 A. O P03 tem pico de projeto estimado de 1,39 A a 5 V e pode impor 0,87 A ao domínio de 3,3 V na alocação inicial. O PPTC e a proteção contra polaridade dependem da curva, temperatura, queda e energia de falha. USB e fonte externa em entradas mutuamente exclusivas na placa de referência. [Corrente](../../hardware/analysis/ORCAMENTO_PRELIMINAR_CORRENTE.md) · [Proteção](../../hardware/analysis/ANALISE_ALIMENTACAO_PROTECAO.md)
- **P01.** A fonte é rotulada 12 V/2 A. O anúncio da válvula cita ~0,85 A, sem prova do exemplar. Exigem-se ensaios de partida, fechamento, pressão, supressão e falha segura. O AOD4184A documentado não garante RDS(on) a 3,3 V. [P01](../../hardware/analysis/ANALISE_P01.md)
- **TFT, RTC e SD.** SK3870 exige confirmação do slot, MISO, backlight e níveis. DS3231 exige confirmação de circuito sem recarga ativa se houver CR2032, pull-ups, contenção de célula e perda de alimentação. ADR-021 permanece referência para Flash/SD/RTC. [Central comum](../../hardware/analysis/ANALISE_CENTRAL_COMUM.md)
- **Mecânica e sensores.** Fenolite 5 × 7 cm carece de gabarito de encaixe. P04 precisa validar alcance e corrosão do T1592, e P05, o encapsulamento e o cabo de duas sondas. [Montagem](../../hardware/analysis/ANALISE_MONTAGEM_MECANICA.md) · [P04](../../hardware/analysis/ANALISE_P04.md) · [P05](../../hardware/analysis/ANALISE_P05.md)

## Economia, reservas e bancada

O cenário C tem redução bruta comparável de **R$ 356,20** frente aos preços históricos publicados da V4, incluindo R$ 71,80 referentes a áudio. As substituições, dispositivos de proteção, cabo, caixas, perdas e reservas necessárias ainda precisam ser orçados. Nenhuma economia líquida foi confirmada. [Análise econômica](../../hardware/bom/ANALISE_ECONOMICA_PRELIMINAR.md)

O inventário escolar não foi apresentado. F01–F03 e F05 atendem funções necessárias a medição, soldagem prevista, alimentação de teste e proteção. F04 e C02–C04 dependem de procedimento e estoque. Um osciloscópio e medição de temperatura são recursos desejáveis ou necessários conforme teste de pulsos, ripple e proteção. Verificar disponibilidade antes de incluir orçamento. Para reservas, priorizar intercambialidade real de placa, fonte, instrumentação exposta às condições de uso e conectores. A V4 não quantifica reserva específica para kits P03, BME280 ou DS18B20. Só decidir quantidade após taxas de falha, prazo de reposição e teste de troca. [Matriz de reservas e bancada](../../hardware/bom/BOM_V4_AUDITORIA.md)

## Decisões e ensaios pendentes

| Responsável | Pendências |
| --- | --- |
| Gestor | Avaliar arquitetura C e funções permanentes vs. kits didáticos, confirmar precisão e grandezas de P02, política de histórico, sinalização e localização/ambientes. Definir orçamento, acesso e estoque de ferramenta/peças para piloto. |
| Bancada e campo autorizado | Identificar placas e variantes. Medir entradas/VBUS, potência e temperatura na caixa, A19 e PPTC, formas de onda SPI/SD, backup RTC, válvula, geometria e cinco ramais P03, calibração de nível, duas sondas 1-Wire e gabarito físico. |

As evidências e as lacunas por requisito ficaram nas análises por perfil e nas [questões](../../docs/open_questions.md). O acesso externo permitiu consultar fontes oficiais e fichas comerciais para identificação. Ausência de fabricante/lote, condições de catálogo, faixas ambientais, dados hidrológicos e medições de bancada continuam como limitações. [Registro de fontes](../../docs/references/FONTES_TECNICAS_HARDWARE.md)

## Aceite documental

- [x] 73 variantes/linhas avaliadas quanto a função, compatibilidade elétrica, lógica, física, risco, custo e pendências, com CSV e Markdown.
- [x] Três arquiteturas e cinco perfis comparados, com orçamentos de GPIO e corrente.
- [x] Proteção, válvula, P03, RTC/SD e montagem analisados. Redundâncias, faltantes e oportunidades rastreáveis.
- [x] Fontes, classificação, limitações e verificação documentadas.
- [x] Arquivos da V4 e origem preservados. Nenhuma implementação, validação física, aprovação de nova ADR, compra, commit ou push.
- [x] Evidências registradas no [RUN-004](../../docs/run_log.md#run-004--gate-002b).

**Próxima etapa autorizável** — GATE-002C, revisão das alternativas e BOM V5 candidata após autorização específica.
