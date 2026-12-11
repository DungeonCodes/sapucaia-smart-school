# Pendências de seleção V5

| Fase | Pendente | Decisão ou evidência requerida |
| --- | --- | --- |
| Antes de aprovar compra | Proteção de entrada, seccionamento DC e interface externa | Validar A19 sucessor, termo de capacidade da fonte, janela de corrente, curto, inversão, VBUS e temperatura. Dimensionar painel e conectores DC reais. |
| Antes de aprovar placa | DevKit, TFT, SD, RTC, regulador e caixa | Solicitar foto, modelo/revisão, regulador e esquema. Testar SPI concorrente, slot, backlight, queda durante gravação, ausência de recarga indevida de CR2032 e gabarito da montagem. |
| Antes do campo P01 | Acionamento, cabo e válvula | Validar corrente fria/quente, tempo de fechamento, supressão, pressão diferencial, vazão e rosca. Testar atuação segura em boot e falhas. |
| Antes do P03 | Geometria, interfaces e comprimento | Medir as lixeiras e rotas. Ensaiar zona cega, temporização, tensão e bordas, queda, blindagem e falha de cada um dos cinco ramais. Confirmar estoque da revisão para 5/10 unidades. |
| Antes do P04 | Recipiente, faixa e durabilidade | Determinar altura útil, curva, corrosão, nível lógico, abrigo BME e regime de operação. |
| Antes do P05 | Sondas, 1-Wire e isolamento | Confirmar CI, ROM, cabo, material e vedação. Ensaiar CRC e desconexão de uma sonda. |
| Antes de fechar D | Inventário escolar | Decidir reaproveitamento de protoboard, kits de aula, instrumentos, consumíveis e EPIs. Confirmar reservas adequadas aos SKUs escolhidos. |
| Antes de aprovar orçamento | Frete, condição de venda e lotes | Confirmar CEP, quantidade, nota fiscal, embalagem e vigência. Os subtotais são mínimos parciais e não comprovam custo completo. |

O gestor deve decidir arquitetura e uso pedagógico de kits compartilhados, faixa metrológica do P02 e P04, estratégia de acesso, tipo de montagem, retenção histórica e orçamento. Manter as questões da auditoria abertas até as evidências correspondentes. [Questões](../../docs/open_questions.md)

O CSV registra cada linha em **CANDIDATE**, **CONDITIONAL**, **ALTERNATIVE** ou **BLOCKED**. Todas as linhas BLOCKED têm validação explicitada. Os itens ALTERNATIVE têm quantidade zero nos cenários e não compõem os custos. [BOM V5 candidata](BOM_V5_CANDIDATA.md)
