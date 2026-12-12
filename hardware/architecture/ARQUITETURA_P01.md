# P01 · Irrigação

**PROPOSTO — GATE-003.** Envelopes documentais com validação no piloto.

O sensor capacitivo usa 3,3 V ou 5 V conforme revisão e envia sinal analógico condicionado ao ADC. Qualificar partida, range real, cabo, RC/proteção e calibração seca e úmida do substrato. O DFRobot SEN0193 tem saída anunciada 0–3 V e serve de comparação técnica, com verificação separada do módulo selecionado. [DFRobot](https://wiki.dfrobot.com/sen0193) · [Requisitos](../../docs/requirements/REQ_P01_IRRIGACAO.md)

A alimentação 12 V / 2 A fechada segue separada fisicamente, com proteção de ramo e desconexão acessível. Para a válvula NF SKU 4572 a corrente comercial da ordem de 0,85 A implica cerca de 10,2 W em 12 V, hipótese até medir partida, patamar quente, pressão, vazão, diferencial e tempo de fechamento. A capacidade de 2 A é da fonte. [Análise da válvula](../analysis/ANALISE_P01.md)

| Opção | Análise |
|---|---|
| Relé | Verificar contato DC indutivo, vida, isolamento, retirada do comando sem 5 V, contatos que soldam e corrente de bobina. |
| MOSFET lógico | Candidato, desde que RDS(on) garantida no VGS real e existir margem VDS para clamp. Usar gate em estado desligado com comando ausente. O IRLML6344 é referência a verificar em corrente, SOA, encapsulamento e térmica. |
| Driver protegido | Preferível se relatar falha, suportar energia da carga, desabilitar na ausência de 5 V e tolerar caminhos de retorno. Cotar após a caracterização. |

**Caminho recomendado:** lógica 5 V → interface isolada ou habilitação fail-off no lado de 12 V → driver de potência normalmente desligado → bobina e supressão. Proteger alimentação com fusível do ramo e prever corte independente do driver quando a consequência de curto D–S exigir, além de desconexão manual do 12 V. O desligamento da chave geral de 5 V deve remover a habilitação por hardware mesmo com 12 V presente; se a válvula travar aberta ou o semicondutor entrar em curto, encaminhar corte independente e fechamento hidráulico manual. Testar diodo de roda livre versus clamp com tensão/energia classificadas e medir tempo de fechamento. Nenhum estudante deve acessar o lado da rede. [Proteção](PROTECAO_ELETRICA.md) · [FMEA](../analysis/FMEA_PRELIMINAR.md)
