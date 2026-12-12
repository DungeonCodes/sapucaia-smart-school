# P05 · Compostagem

**PROPOSTO — GATE-003.** Envelopes documentais com validação no piloto.

Duas sondas DS18B20 com alimentação de três fios a 3,3 V, um barramento 1-Wire e pull-up inicial 4,7 kΩ. Validar cabos e módulos vendidos como sonda, ligação física, endereços ROM da unidade e posição, CRC, falhas separadas e comportamento em cabo interrompido. O DS18B20 é documentado para 3,0 a 5,5 V, operação ativa da ordem de até 1,5 mA nas condições da ficha. A tensão no ponto extremo, cabo real e conversões simultâneas exigem ensaio. Preferir tronco com derivações curtas, ou acoplamento próximo de dois ramais pela geometria da central. A reserva de 3 passagens inclui sensor ambiente DHT11 da REV1, em interface digital distinta. Qualificar pull-up e posição ventilada. [Analog Devices DS18B20](https://www.analog.com/media/en/technical-documentation/data-sheets/ds18b20.pdf) · [Auditoria P05](../analysis/ANALISE_P05.md)

Empregar conectores polarizados em áreas protegidas e conduzir água para fora dos pontos de entrada. Verificar severidade ambiental da sonda completa, montagem, revestimento, limites de temperatura e limpeza. O P05 mantém aquisição limitada a eletrônicos. Indicar falha por sonda sem substituir valores ausentes por leitura normal. [Requisitos](../../docs/requirements/REQ_P05_COMPOSTAGEM.md)
