# P03 — Cinco lixeiras cabeadas por equipe

## Sensor e geometria

A folha comercial espelhada **JSN-SR04T-2.0** publica cerca de 20–600 cm, e sua autoria de fábrica não foi autenticada. O SKU 4704 encontrado para **JSN-SR04M-2** anuncia 5 V e 25 cm a aproximadamente 1,3 m. AJ-SR04M e JSN-SR04T possuem revisões e modos distintos citados nas fichas de origem. Trigger/Echo, pulso automático e serial podem aparecer dependendo do PCB e da configuração. A semelhança de nomes não garante modo, largura de pulso, alimentação, limiar, faixa, repetibilidade, ângulo ou IP. Registrar foto, revisão, esquema/ficha correspondente e medir cada amostra. A sonda anunciada como resistente à água não comprova vedação da placa, conectores ou transdutor montado. [Fontes C03–C04 e L01](../../docs/references/FONTES_TECNICAS_HARDWARE.md)

Caracterizar altura e largura internas, cone útil, reflexões de paredes e tampa, fundos irregulares, sacos, resíduos inclinados, condensação e zona cega quando cheia. Preservar detecção de vazio e limite, saturação de 0–100% e indicação de erro/idade da amostra. Se o limite geométrico cair dentro da zona cega, rever posição ou tecnologia mantendo cinco ramais cabeados. Confirmar leitura de cada lixeira sob interferência e o efeito de falhar/desconectar uma ramificação.

## GPIO, latência e arquitetura

Cinco Trigger/Echo = **10 sinais** e cinco RGB de três canais = **15 saídas**, total **25 GPIO adicionais**. Base híbrida de 14 implica 39 previstos, contra 24 candidatos. Medir um sensor por vez melhora interferência, mas a implementação direta ainda usa dez sinais. A distância é proporcional ao tempo de voo de ida e volta. A ~343 m/s, um erro de **50 µs** corresponde a cerca de **8,6 mm**, e seis metros correspondem a cerca de 35 ms de ida e volta. Se um piloto usar janela de 60 ms por ponto, um ciclo de cinco dura pelo menos 300 ms antes de processar; selecionar intervalo/timeout reais pelo alcance e ecos tardios.

| Alternativa | Resultado de auditoria |
| --- | --- |
| Trigger/Echo direto, LEDs por PWM I²C | Até 24 GPIO usados na base C, sem reserva. PCA9685 tem 16 canais, suficientes em contagem para 15 cores. Avaliar corrente total, saída por canal, frequência PWM, cátodo comum, estágio externo e comportamento no boot. É candidato para LED, sem tirar carga lógica da captura de Echo. |
| Seleção ou multiplexação cabeada com captura direta e PWM de LED | 20 GPIO no cenário documentado. **Candidata prioritária** se um ramo puder ser isolado e selecionado com caminho de Echo para periférico temporizado do ESP32. Testar atraso, carga, banda, recuperação, estados ociosos e tensão antes de aceitar. |
| Expansor GPIO I²C genérico | Bom para seleção estática e estados lentos. A interrupção sinaliza mudança, mas o ciclo I²C, escalonamento e captura de duas bordas variam. Sem prova de latência e resolução, não usá-lo como cronômetro do Echo. |
| RGB endereçável | Uma linha lógica por cadeia, mas exige níveis adequados, alimentação distribuída e análise do efeito de falhar ou desconectar um kit. Limiar e corrente dependem da revisão. Cabos longos e perda dos LEDs a jusante tornam a topologia de campo menos atraente sem proteção e validação. |
| Ramais diferenciais, com captura local e comunicação cabeada | Candidato para percursos que excedam integridade de sinais single-ended. Cronometrar junto ao sensor e transportar a medida. Exige eletrônica por ponto, alimentação, identificação, protocolo e manutenção adicionais. |

[Orçamento GPIO](ORCAMENTO_PRELIMINAR_GPIO.md) · [Fontes T18–T21](../../docs/references/FONTES_TECNICAS_HARDWARE.md)

## Cabeamento e homologação

Levantar percurso de cada lixeira, ida e retorno, quantidade de vias e condições de umidade. Em ligação direta simples, reservar funções de alimentação, retorno, Trigger e Echo antes dos canais de LED, sem fixar número final de vias. Calcular queda DC pela resistência real de ida+volta e corrente em regime/pico. Medir flancos, overshoot, atenuação, cross-talk, referência de terra e níveis do Echo no extremo. Exemplo condicional de perda: 0,10 A num laço de 2 Ω perde 0,20 V. O tubo/cabo fornecido com a sonda liga sonda à placa e não garante alcance entre a placa e a central. Não alongar sem especificação e teste.

Usar conectores polarizados/identificados, retenção, proteção contra umidade e falha por ramo. Comparar estrela e solução diferencial após medir distâncias. Ensaiar desconexão, curto de um ramal em bancada controlada, oscilações, inicialização das demais lixeiras, latência com cinco, mutabilidade de kit sem retrabalho, limpeza e leitura de falha no painel. Bitola, conector e topologia permanecem em REVIEW. [Requisitos P03](../../docs/requirements/REQ_P03_RESIDUOS.md)
