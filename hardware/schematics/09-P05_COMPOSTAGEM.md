# 09 · P05 · Compostagem

**GATE-004 · revisão A · CONDICIONAL.** Esquema intermediário por redes e terminais. Operações marcadas BLOCKED na tabela exigem solução antes de executar. [SVG editável](09-P05_COMPOSTAGEM.svg) · [Ligações por fio](../wiring/LIGACOES_MASTER.md)

| Conector | Pino 1 | Pino 2 | Pino 3 |
|---|---|---|---|
| X51/X52 | 3V3_DEV → VDD | GND | GPIO1 → DQ em ambas DS18B20 |
| X53 | 3V3_DEV | GND | GPIO2 → DATA DHT11 |

PU único **4,7 kΩ** para o nó DQ e PU inicial **10 kΩ** no DHT11. Alimentação de três fios para ambas as sondas. Verificar 3,0 V mínimos no DS18B20 mais distante, subida de nível, topologia e capacitância. Duas sondas e pull-up alocam até 12 mA, DHT11 até 8 mA na estimativa. Preferir tronco com stubs curtos ou retorno em caixa com as duas derivações controladas. Comprimentos medidos após instalar, sem assumir a bitola interna da sonda. Alternativa de chicote combinado exige ensaio e cadastro ROM→posição. A montagem usa conectores independentes para troca e diagnóstico. DHT11 do lote deve ser comprovado em 3,3 V; não deixar um módulo de 5 V puxar o GPIO diretamente. Manter aquisição limitada à eletrônica. [Analog Devices DS18B20](https://www.analog.com/media/en/technical-documentation/data-sheets/ds18b20.pdf)
