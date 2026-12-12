# Procedimento de montagem · checklist de execução futura

**CONDICIONAL · NOT_FOR_PRODUCTION.** Entrega documental. Somente o responsável autorizado executa montagem e ensaios em baixa tensão. Referências do kit por central na [tabela master](../wiring/LIGACOES_MASTER.md).

| Etapa | Ação | Evidência para seguir |
|---|---|---|
| A · Conferência | Comparar modelos/lotes, serigrafia, variantes de ESP32, sensores, fusível, P4, chave, U00, expansão e fichas. | Inventário e fotos. Nenhuma linha BLOCKED necessária em uso. |
| B · Medição | Preencher ficha do gabinete, slot, módulo, tampões e cabo. | Gabarito e suportes revisados com medidas verificadas. |
| C · Base | Conferir ancoragens, área de antena, dimensões, isolação e retirada da bandeja. | Encaixe reversível sem tração ou contato de PCB. |
| D · Furação | Somente após autorização e gabarito aprovado. Remover eletrônica, desenergizar e limpar rebarbas/resíduos. | Recortes sem trinca, esquadro e folgas. |
| E · Conectores de painel | Instalar P4, chave, vedação e prensa-cabos/tampões, com fixação mecânica e sem cola. | Travas, porcas/gaxetas inspecionadas. Sem recorte do TFT na tampa. |
| F · Suportes e placas | Fixar expansão, TFT, RTC, regulador, proteção e módulos de perfil. | PCB isolada, LCD sem pressão, SD/USB, bateria e ferramentas acessíveis. |
| G · Proteção | Instalar fusível, chave, U00 qualificado e proteções de ramo. | Ajuste documentado, sem alimentar painel ou ramais. |
| H · Alimentação | Conferir W01/W02, bitolas e condutores e separar 3V3_DEV, 3V3_PER e G12. | Continuidade do retorno, resistência sem curto, sem saídas de 3,3 V unidas. |
| I · Módulos comuns | Ligar TFT/SD, I²C/RTC e controles conforme ID por fio. | CS independentes, módulo e bateria confirmados. |
| J · Periféricos | Unir só o perfil etiquetado. Para P03 começar com uma sonda; P01 com carga de teste. | Pinout, polarização e caminho de falha conferidos. |
| K · Chicotes | Etiquetas nas duas pontas, folgas de serviço, retenção, potência separada e cabo afastado da junta. | A tampa e placas podem ser abertas sem esforço nos fios. |
| L · Verificação sem energia | Inspecionar polaridade, shim de proteção mecânica, curtos, cadeia de continuidade, conectores e fixações. | Checklist assinado, com bloqueio de defeitos. |
| M · Energização controlada | Fonte de bancada limitada, medir trilhos sem módulos, depois isoladamente, registrar pico e estados prévios ao comando. | Proteção, trilhos, DEV/PER e ref. térmica dentro das condições aprovadas. |
| N · Ensaios funcionais | Seguir plano GATE-003 e extensões GATE-004. Água somente em procedimento físico desenergizado separado. | Evidência por perfil, isolação de falha e liberação técnica posterior. |

Verificações após montar: fonte real, partida, ripple e contato do P4; seletividade da eFuse e do ramo; I²C nos dois domínios; liberação MISO; tempo de falta e retorno do P01; RMT/OE no P03; calibre P04; identificação ROM P05; abertura, retenção, térmica e vedação. [Plano de bancada](../analysis/PLANO_QUALIFICACAO_BANCADA.md) · [Ficha de medição](FICHA_MEDICAO_FISICA.md)
