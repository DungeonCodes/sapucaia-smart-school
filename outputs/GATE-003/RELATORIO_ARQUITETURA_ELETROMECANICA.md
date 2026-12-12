# GATE-003 · Arquitetura eletromecânica

**PASS documental.** A etapa cobriu engenharia elétrica e mecânica, especificações ainda em rascunho, arquiteturas P01–P05, análises de falhas e plano de ensaios. Seleções são candidatas. Medições da amostra, esquemas executivos, furação, qualificação e autorização de implementação continuam pendentes.

| Critérios de aceite | Evidência entregue |
|---|---|
| Arquitetura, fonte, proteção, distribuição, reguladores e USB | [Arquitetura elétrica](../../hardware/architecture/ARQUITETURA_ELETRICA_GERAL.md), [proteção](../../hardware/architecture/PROTECAO_ELETRICA.md), [alimentação](../../hardware/architecture/ALIMENTACAO_E_DISTRIBUICAO.md) e [USB](../../hardware/architecture/ALIMENTACAO_USB.md). |
| Cinco perfis, captura Echo, PCA9685 e cabeamento | [P01](../../hardware/architecture/ARQUITETURA_P01.md), [P02](../../hardware/architecture/ARQUITETURA_P02.md), [P03](../../hardware/architecture/ARQUITETURA_P03.md), [P04](../../hardware/architecture/ARQUITETURA_P04.md), [P05](../../hardware/architecture/ARQUITETURA_P05.md) e [matriz V2](../../hardware/analysis/DIMENSIONAMENTO_CABOS.md). |
| Corrente, GPIO e margem | [Orçamento elétrico](../../hardware/analysis/ORCAMENTO_ELETRICO_V2.md) e [GPIO](../../hardware/analysis/ORCAMENTO_GPIO_V2.md). P03 de referência: 1,290 A a 5 V, 1,323 A no estresse, 22 GPIO com dois de margem. |
| Gabinete, base, fixação de placas, display, WAGO e chicotes | [Índice mecânico](../../hardware/mechanical/README.md), [matriz com 21 registros](../../hardware/mechanical/MATRIZ_FIXACAO_MECANICA.md) e [ficha física](../../hardware/mechanical/FICHA_MEDICAO_FISICA.md). |
| Layout, vedação e suportes | [Diagramas elétricos 01–11](../../hardware/architecture/diagrams/README.md), [diagramas mecânicos 12–24](../../hardware/mechanical/diagrams/README.md), [catálogo S01–S10](../../hardware/mechanical/CATALOGO_SUPORTES_CANDIDATOS.md), [gabarito](../../hardware/mechanical/GABARITO_DIMENSIONAL_V2.md). |
| Preços, BOM candidata e impactos | [BOM mecânica de 20 registros](../../hardware/bom/BOM_MECANICA_CANDIDATA.md), [alterações propostas](../../hardware/bom/ALTERACOES_CANDIDATAS_GATE003.md) e [fontes](../../docs/references/FONTES_GATE003.md). |
| FMEA e piloto | [24 modos de falha](../../hardware/analysis/FMEA_PRELIMINAR.md) e [dez ensaios planejados](../../hardware/analysis/PLANO_QUALIFICACAO_BANCADA.md). |

## Propostas e decisão pendente

- Alimentação Usinainfo 3509 para o primeiro piloto, proteção de respaldo e eFuse com retenção, buck dedicado em 3,3 V periféricos e isolamento de energia durante a programação USB.
- P03 com seleção e captura RMT; PCA9685 seguido de drivers RGB; chicote de oito vias com retorno separado para RGB. Ensaiar separação para reduzir interferência e manter cinco ramais funcionais.
- Base Steck S000055 de referência em ancoragens existentes, display em suporte elevado e WAGO preso em 221-505. Validar gabinete comercial 1399780 com a identificação do STX231 e medidas da amostra.
- Furação por perfil como hipótese de trabalho. Medir pressões, folgas, cabos e retenção antes de optar por passagens universais, conectores ou suportes.
- Subtotal mecânico rateado de **R$ 82,64 por central e R$ 826,40 para dez**, total combinado conhecido **R$ 5.976,50**. A compra de pacotes identificados para dez teria subtotal de R$ 828,12 sem reservas e R$ 869,94 com reservas orçadas. WAGO em USD, itens de preço pendente, mão de obra, frete, massa e tempo de impressão ficam fora do subtotal.

## Verificação e encaminhamento

Verificação documental e estrutural dos arquivos, reprodução dos cálculos por verificador temporário, comparação de IDs CSV/Markdown, pares Mermaid/SVG, referências locais e hashes da REV1. Confirme o alcance no [RUN-007](../../docs/run_log.md#run-007--gate-003). Preservados ADRs aprovados e os cinco arquivos com REV1. Destino e fonte pedagógica permaneceram nos HEADs do precheck. Engenharia física, software, compra, commit e push não ocorreram nesta etapa.

**Próxima autorização:** GATE-004, pinagem, esquemas e detalhamento de suportes. Medir o lote de referência antes de definir peças. A executiva de compra do piloto segue no GATE-004A.
