# SPEC-002 · Arquitetura elétrica

**PROPOSTO — GATE-003.** Engenharia documental. Revisão A. A qualificação física é etapa posterior.

| Campo | Definição |
|---|---|
| Problema | Distribuir energia e sinais de forma repetível, mantendo falhas externas confinadas. |
| Objetivo | Definir uma arquitetura candidata e critérios mensuráveis para o piloto e cinco perfis. |
| Escopo | Domínios 5 V, 3,3 V e 12 V P01, proteção, USB, barramentos, conectores, corrente, GPIO e P03 cabeado. |
| Fora de escopo | Pinagem, esquemas executivos, PCB, firmware, aplicativo, aquisição e homologação. |
| Requisitos funcionais | Energia em paralelo, chave física DC, ESP removível, TFT/SD/RTC, AHT20 e BH1750, cinco sondas e cinco RGB por P03, válvula NF com desligamento seguro. |
| Requisitos não funcionais | Margem de corrente e GPIO, manutenção com desconexão, isolamento de falha de ramal, rastreabilidade de hipóteses. |
| Restrições e dependências | ADR-016 e 022–032, REV1, identificação de lotes e gabarito. Somente fontes fechadas externas no lado de rede. |
| Riscos e validação | FMEA e ensaios de alimentação, captura, queda, níveis, falhas e temperatura. |
| Critérios de aceite documental | Perfis, diagramas, cenários, valores reproduzíveis, interfaces, riscos e ensaios registrados. |
| Status | DRAFT, revisão A, 11/12/2026. |

Sequência de engenharia: confirmar envelopes e interfaces, dimensionar proteção e condutores, ensaiar subsistemas desenergizando para reconfiguração, fechar pinagem e esquemas quando autorizados. Medição do piloto precede liberar o lote. [Arquitetura](../hardware/architecture/ARQUITETURA_ELETRICA_GERAL.md) · [Orçamento](../hardware/analysis/ORCAMENTO_ELETRICO_V2.md) · [Plano de bancada](../hardware/analysis/PLANO_QUALIFICACAO_BANCADA.md)
