# Detalhamento dos suportes · revisão A

**NOT_FOR_PRODUCTION · PENDENTE DE MEDIÇÃO.** A modelagem usa uma origem na vista interna do fundo e coordenadas locais em cada suporte. Dimensões de oferta auxiliam o planejamento e a amostra libera o CAD. Fixar componentes pela PCB nos furos confirmados ou em zonas estruturais da borda. Garantir isolamento e fluxo de ar.

| Peça | Construção candidata | Parâmetros a preencher | Decisão de montagem |
|---|---|---|---|
| S01 TFT | Moldura e dois montantes aparafusados à bandeja | L, W, H da PCB, área ativa e deslocamento, espessura de moldura, altura da tampa, offsets, furos e folgas para SD/header | Visada pela tampa e apoio somente na PCB. Folga mínima ao vidro calculada após flexão e tolerâncias. Verificar abertura e remoção. |
| S02 base | Placa Steck ou chapa isolante híbrida com suportes impressos | L/W contorno, Z, espessura, raio dos cantos, coordenadas das torres, Ø/rosca, zona de cabos e folga para extração | Ancoragem reversível nos pontos internos constatados. |
| S03 expansão | Quatro espaçadores candidatos ou berço | L/W/Z de EX01, furos XY/Ø, saliência de soldas e altura com DevKit encaixada | Confirmar furos, acesso de chave, eixo de extração do ESP32 e antena livre. |
| S04 RTC | Berço e/ou espaçadores | PCB, bateria, posição do conector, grampo, folga inferior | Proteger acesso indevido e permitir troca autorizada, sem pressionar a célula. |
| S05 PCA9685 | Berço com espaçadores | PCB, furos e terminais, altura dos chicotes e folga de ar | Somente P03, saída de LEDs e OE acessíveis. |
| S06 buck | Espaçadores M2 conforme amostra Pololu ou outro após revisão | PCB, furos Ø2,18 mm nominal no #2857, espessura, terminais, área térmica | Dois pontos de referência, confirmar lote e curva térmica. |
| S07 WAGO | Berço com batente e retenção aparafusada | Contorno 221-415, folga, abertura total da alavanca, paredes, furo e força de soltura | 2 por central, sem componente solto. Validar contra o original e testar calor. |
| S08 guias | Presilha removível sobre a base | Ø externo do conjunto, raio, afastamento do sinal e zona da junta | Alívio independente das soldas e bornes. |
| S09 P02 | Suporte ventilado e janela óptica | Folga sensor/parede, conector, abertura de luz, ventilação e fixação | Afastar da central aquecida, manter campo óptico e proteção ao toque. |
| S10 específicos | Berços P01/P03 e auxiliares | Envelope e terminais, tração, temperatura, acesso a fusível e conexão | Segregar 12 V e alimentação, manter acesso a todos os pontos de manutenção. |

**TFT.** A moldura elevada S01 permite a tampa transparente intacta. Encaixe em nervuras e pontos internos da tampa continuam alternativas condicionais: não pressionar vidro, não apoiar tampa no chicote, prever eixo e conector removível. O catálogo SK3870 informa 58 × 35 × 7 mm e 13 mm com pinos como referência comercial. Levantar a saliência efetiva e a região de exclusão do microSD. A distância à tampa deve superar envelope de flexão, tolerância e expansão térmica. [SK3870](https://www.smartkits.com.br/display-lcd-tft-1-8-128x160-driver-st7735)

**Placas.** Usar espaçador de 5/6/8/10 mm apenas depois de medir Z underside, isolação, engate e deformação. Nylon ou chapa isolante qualificada têm preferência onde a bandeja for condutora. M2/M2,5/M3 selecionados pelo furo e comprimento efetivo do parafuso; insertos somente em berço compatível após teste de torque, calor e arrancamento. Fixar proteção e drivers como módulos separados quando fora da placa auxiliar. A zona do ESP32 reserva acesso à antena e ao USB.

**WAGO.** Original 221-505 tem retenção documentada para cinco vias; 221-500 acrescenta opção DIN e pede folga. S07 é contingência local, PETG só após teste térmico e de fluência. Não modificar carcaça, alavancas, isolação nem contato. Avaliar 20 suportes e recalcular se houver nova derivação. WAGO original em estudo: US$ 30,60 por 20 no preço de referência de faixa, sem frete/impostos.

[Parâmetros S01–S10](models/PARAMETROS_GATE004.json) · [Ficha dimensional](FICHA_MEDICAO_FISICA.md) · [Procedimento](PROCEDIMENTO_MONTAGEM.md)
