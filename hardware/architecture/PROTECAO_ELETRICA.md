# Proteção elétrica

**PROPOSTO — GATE-003.** Engenharia documental. Revisão A. A qualificação física é etapa posterior.

**Candidato** · P4 com polaridade central positiva a conferir → fusível DC de respaldo junto à entrada → interruptor no positivo → eFuse com proteção reversa, limite, partida controlada e desligamento com rearme deliberado → capacitores/desacoplamento e distribuição. A fiação anterior ao fusível deve ser curta, mecanicamente protegida e isolada. Em projeto, manter GND comum nos domínios não isolados. Posicionar o interruptor antes da eFuse para rearmá-la por ciclo manual. A análise do P01 trata o seccionamento do 12 V separadamente.

| Opção | Queda, calor, seletividade e manutenção |
|---|---|
| Fusível com supressor de inversão | Peça removível, custo e complexidade baixos. Schottky de referência, a 0,35 V e 1,4 A, dissiparia 0,49 W e consumiria 7% de 5 V. Verificar queda real e curva DC. |
| PPTC | Rearme térmico conveniente, resistência e tempo variam com temperatura; pode manter potência no defeito. Escolher pela corrente de retenção a quente, corrente de atuação, tensão e energia. |
| MOSFET de reversão | Baixa queda quando bem selecionado, mas limite de corrente e coordenação precisam de componentes próprios. |
| TPS259474LRPW | Candidato inicial da família TI a partir de 2,7 V, RON típico 28 mΩ, proteção de polaridade e corrente reversa, limiar ajustável, função circuit breaker e retenção em falha. Confirmar OVLO, UVLO, blanking e dV/dt. A variante 470L com limitação ativa é comparativa se os picos do sistema exigirem outra resposta. |
| Módulo documentado | Útil no piloto se datasheet/esquema comprovar polaridade reversa, faixa, modo de falha, proteção e tolerâncias a 5 V. |

### Envelopes de triagem

- P03, pico preliminar de **1,29 A** à entrada em condição nominal, **1,323 A** a 4,60 V no buck e **1,653 A** no cenário de estresse com reserva de 25%. Meta de janela inicial de atuação **1,8–2,2 A efetivos** em toda sua tolerância, sujeita à partida, seletividade de ramal e temperatura. Capacidade da fonte 3 A e das interfaces ≥3 A como alvo, independentemente do limite ajustado.
- Fusível de respaldo, candidato na classe de **2 a 2,5 A DC temporizado**, corrente de interrupção e I²t verificáveis. Selecionar somente após curvas de fonte, limitador, cabo e fusível. Uma fonte de corrente limitada pode impedir a fusão rápida. A eFuse é o meio ativo de desligamento esperado. Em falha simples da eFuse, demonstrar comportamento combinado e condição do trecho não protegido.
- Para P03, caminho por ramal de 5 V com proteção própria antes do transceptor e dos drivers, alvo de partida **0,25–0,40 A** sujeito às correntes reais e tempo de atuação. Isolar sinal e retorno de falha, manter os demais ramais e fazer interseção das curvas. Não usar corrente nominal da fonte como capacidade de ramal.
- Curto do 3,3 V exige limite próprio e a análise de caminhos por GPIO. Definir TVS somente após envelopes de transiente, capacitância, tensão de clamp e sobrevivência da entrada. Avaliar protetores com baixo C em sinais rápidos.
- Em 1,8 A, 28 mΩ típicos equivalem a 50 mV e 91 mW na eFuse em condução. Em limitação, uma queda de quase 5 V a 2 A pode implicar até 10 W transitórios, exigindo desligamento rápido e análise de SOA e temperatura. Antever sequenciamento próprio e retenção em falha.

O diodo 1N5819 permanece apenas na trilha histórica. Valores de proteção estão sujeitos a demonstração. [TI TPS25947 Rev. C](https://www.ti.com/lit/ds/symlink/tps25947.pdf) · [Plano de bancada](../analysis/PLANO_QUALIFICACAO_BANCADA.md)
