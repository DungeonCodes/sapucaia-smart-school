# Alimentação e distribuição

**PROPOSTO — GATE-003.** Engenharia documental. Revisão A. A qualificação física é etapa posterior.

### Fonte e entrada

Usinainfo 3509 (5 V / 3 A, 5,5 × 2,1 mm) é a primeira candidata no piloto. R$ 52,46 é referência REV1. Para a alternativa Mean Well GST18A05-P1J, ficha de 5 V / 3 A, P1J centro positivo, classe I e C14 com cabo C13 aterrado se fornecido à parte. O fabricante especifica ±5% e ripple de até 80 mVpp sob o método da ficha. Confirmar se a tensão após P4, proteção e cabeamento mantém a faixa da DevKit e dos módulos. Para a 3509, fabricante, segurança interna, ripple e corrente contínua precisam de evidência. Usar fonte fechada externa e medir somente a saída de extrabaixa tensão. [SKU 3509](https://www.usinainfo.com.br/fonte-chaveada-usb-e-p4/fonte-de-alimentacao-5vdc-3a-plug-p4-55x21mm-3509.html) · [Ficha Mean Well GST18A](https://www.meanwell.com/Upload/PDF/gst18a/gst18a-spec.pdf)

| Entrada candidata | Evidência e decisão |
|---|---|
| Switchcraft L721A | Painel por bucha/porca, pino 2,1 mm, 5 A no catálogo e sem vedação. Contato longo, comparar geometria do plugue original. Usar como referência de bancada ou local protegido após encaixe. |
| Switchcraft L721RAU | Terminais em ângulo para PCB, fixação por bucha. Desenho especifica vedação desacoplado. Para produção, verificar proteção acoplado e espessura efetiva com junta/porca. |
| Same Sky PJ-063AH | Ficha de 24 V DC e 8 A, pino de **2,0 mm** e montagem em PCB. Excluído como P4 direto para o plugue de 2,1 mm e a fixação de painel previstos. |
| Switchcraft 721A curto | Alternativa documentada de 2,1 × 5,5 mm de painel, US$ 5,06 no anúncio consultado, sem BRL nem frete confirmados. Verificar alcance, junta e terminais. |
| Opções econômicas locais | Eletroáquila 25.043.3 e 25.043.5 anunciadas por R$ 3,10 e R$ 4,40. Corrente DC de 3 A e vedação não confirmadas por ficha. Permanecem fora da seleção. Adaptador de borne solto fica restrito à bancada. |

Recorte e espessura do P4 virão do desenho do SKU selecionado e da amostra com junta. O Carling V1D1S00B-00000-000 está listado como SPST, 20 A / 12 V DC, encaixe de painel de 36,83 × 21,08 mm, lâminas de 6,3 mm e necessidade de atuador separado. Espessura admissível, comportamento a 5 V, pico, isolação dos terminais, capuz e condições de vedação permanecem sujeitos à ficha da configuração e ao conjunto montado. Comparar OTTO K1AHEAAAAA e família Marquardt 1930 na variante DC. Projetar corrente contínua de caminho ≥3 A e medir resistência de contato e partida. [Jack L721A](https://www.switchcraft.com/dc-power-jack-0-084-2-1mm-pin-solder-lugs-termination-long-bushing/l721a/) · [Desenho L721RAU](https://www.switchcraft.com/assets/1/6/L721RAU_CD.pdf) · [Ficha PJ-063AH](https://jp.sameskydevices.com/product/resource/pj-063ah.pdf) · [721A](https://www.digikey.com/en/products/detail/switchcraft-inc/721A/8571716) · [Opções locais](https://www.eletroaquila.com.br/p4) · [Carling no distribuidor](https://www.digikey.com.br/en/products/detail/carling-technologies/V1D1S00B-00000-000/3025052) · [Comparativo DC](../analysis/ANALISE_INTERRUPTOR_DC.md)

### WAGO e regulação

Dois WAGO 221-415, cinco vias eletricamente comuns por peça e uma via de entrada por nó. Quatro derivações separadas suficientes: 1 DevKit, 2 buck, 3 placa de ramais protegidos de 5 V, 4 reserva/interface auxiliar. A placa de ramais P03 distribui e protege cinco saídas. O retorno de referência de cada bloco tem alocação correspondente. Identificar 5 V em vermelho, GND em preto e outras tensões por etiquetas inequívocas. A ficha registra 11 mm de decapagem, fio flexível 0,14–4 mm² e sólido 0,2–4 mm² segundo a condição aplicável. Confirmar classe, bitola e retenção na ficha do lote. Evitar pontas estanhadas ou terminais incompatíveis. [Ficha WAGO 221-415](https://www.wago.com/gb/installation-terminal-blocks-and-connectors/splicing-connector-with-levers/p/221-415) · [Dimensionamento de cabos](../analysis/DIMENSIONAMENTO_CABOS.md)

| Regulação | Avaliação |
|---|---|
| Só regulador local | Mais simples, mas a estimativa da REV1 para todo o domínio chegava a 870 mA no P03. Referência oficial U2 SGM2212 de 800 mA sob condições da ficha, com limitação térmica. |
| Buck periférico por necessidade | Reduz perdas. Implica variantes de montagem e teste. |
| Buck periférico padronizado | **Candidato** no piloto e nas dez centrais se qualificado. Pololu D24V22F3 #2857, 3,3 V, referência de 2,6 A típica dependente de VIN e temperatura, faixa publicada de 4–36 V e tolerância inicial de 4%. Carga de projeto ≤0,46 A de pico. A eficiência e o ripple nas condições reais ficam para bancada. |
| Alternativa | Buck documentado com área térmica, margem de tensão no pior caso, partida previsível, documentação de eficiência, ripple, resposta dinâmica e isolamento/retorno compatível. |

A capacidade de etiqueta fica condicionada à entrada real, layout e temperatura. Usar 80% de eficiência no cálculo de projeto, verificar sequência, corrente de retorno e tensão nas duas saídas em todos os modos. Saídas DevKit 3V3 e buck 3V3 seguem separadas. As interfaces que podem ter um lado desligado exigem estágio com Ioff/alta impedância ou desconexão validada. [Pololu #2857](https://www.pololu.com/product/2857) · [Orçamento V2](../analysis/ORCAMENTO_ELETRICO_V2.md) · [Esquema da referência DevKit](https://dl.espressif.com/dl/schematics/SCH_ESP32-S3-DevKitC-1_V1.1_20220413.pdf)
