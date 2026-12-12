# P03 · Cinco lixeiras cabeadas por equipe

**PROPOSTO — GATE-003.** Envelopes documentais com validação no piloto.

### Seleção e captura

| Alternativa | Demanda e consequência |
|---|---|
| A · Cinco Trigger/Echo diretos | Dez sinais de sonda mais OE para PWM. Com a base V2, 26 GPIO, acima dos 24 candidatos. Uma captura por vez continua necessária. |
| B · Seleção síncrona e captura | Um Trigger distribuído a um único ramal mediante demultiplexação, um Echo multiplexado, três seletores compartilhados, habilitação de seleção e OE independente do PCA9685. **22 GPIO** com base de 15. |
| C · Captura local e diferencial | Transceptor cabeado e captura perto da sonda, envio digital do tempo. Aumenta eletrônica, manutenção e protocolo. É contingência quando integridade/latência da opção B falhar. |

**Opção B**. Alimentar ramais com proteção individual. Desabilitar, selecionar, aguardar assentamento, limpar a captura, habilitar um canal e enviar Trigger. Manter os Trigger não selecionados em baixo por hardware. Condicionar cada Echo antes do multiplexador lógico. Confirmar nível, tolerância, comportamento sem energia e retorno por sinal. Um Schmitt/interface tolerante à tensão, como SN74LVC1G17 conforme os requisitos específicos, é candidato para entrada. O 74HC4051 pode operar no domínio 3,3 V com VEE=GND, sinal já condicionado dentro dos trilhos e latência, fuga, resistência e C validadas. Exigir buffer conforme impedância e tensão de limiar. Usar captura temporizada RMT RX no ESP32 e expirar cada ramal, com tempo morto entre sondas para ecos tardios. Não ligar Echo de 5 V ao multiplexador alimentado a 3,3 V sem condicionamento. Expansor I²C pode controlar sinais lentos e não participa da cronometragem. [TI SN74LVC1G17](https://www.ti.com/product/SN74LVC1G17) · [Nexperia 74HC4051](https://assets.nexperia.com/documents/data-sheet/74HC_HCT4051.pdf) · [Espressif RMT](https://docs.espressif.com/projects/esp-idf/en/stable/esp32s3/api-reference/peripherals/rmt.html)

A distância é d = vt/2. Referência a 343 m/s: 50 µs representam 8,6 mm. Meta inicial de erro eletrônico ≤50 µs para observação no piloto e resolução candidata de 1 µs. Em 6 m hipotéticos o percurso de ida/volta dá 35 ms; janelas iniciais de até 60 ms por lixeira representam ≥300 ms por ciclo. Ajustar pela revisão, pela área útil e pelo eco múltiplo. Medir zona cega, geometria, tampa, saco de lixo e falha de sonda. Ao perder captura, marcar dado inválido e seguir para os próximos ramais após desabilitar o ramo defeituoso. [Auditoria P03](../analysis/ANALISE_P03.md)

### PCA9685 e chicote

Um PCA9685 a 3,3 V lógico por equipe. Canais RGB 0–2, 3–5, 6–8, 9–11 e 12–14. Canal 15 reserva. O CI admite até 25 mA de sink e 10 mA de source por saída na condição especificada na ficha; a solução candidata usa o CI como controle e estágio de alta para os LEDs de cátodo comum anunciados na REV1. O pino V+ dos módulos de servo pode ser simples barramento auxiliar e deve ser identificado. OE com pull-up e drivers no estado desligado na ausência de lógica. Confirmar inversão, polaridade após boot, corrente, perdas e níveis. Cada LED tem resistor próprio por cor. [Ficha NXP PCA9685, §§7–10](https://www.nxp.com/docs/en/data-sheet/PCA9685.pdf)

Meta de ensaio 5–8 mA por cor, 15–24 mA por lixeira e até 75–120 mA em cinco com todas as cores. Cálculo ilustrativo com trilho de 5 V e queda de driver de 0,1 V, (R=(V_{RAMAL}-V_F-V_{driver})/I). Para 6 mA, vermelho com Vf de 2,0 V dá cerca de 483 Ω e azul com Vf de 3,0 V, 317 Ω. Candidatos de ensaio 510 Ω e 330 Ω respectivamente; ajustar por lote, brilho, Vf mínimo e máximo, pico de tensão e perda no cabo. Ensaiar canal com driver aberto/curto, OE ativo/inativo, retorno de PWM e descarga térmica.

**Oito vias por lixeira**: +5 V protegido da sonda, GND da sonda, Trigger, Echo, R, G, B e retorno RGB dedicado. O retorno RGB junta-se ao GND do ponto correspondente na central, com caminho de corrente separado do retorno de Echo no cabo. Evitar compartilhar o retorno RGB com o Echo em sete vias exceto se ensaio demonstrar margem. Cabos de nove/dez vias com referência adicional ou pares adequados são alternativa. Contingência com dois cabos de quatro vias, seleção de conectores e ramais ainda polarizados (dez entradas na central P03). Confirmar capacitância, bitola, blindagem, eficácia do retorno/teste EMC, raio, diâmetro, formação de pares, preço e proteção nos abrigos. As cinco entradas combinadas da central são distintas dos prensa-cabos periféricos V5-P03-PASS. [Matriz e cenários](../analysis/DIMENSIONAMENTO_CABOS.md)
