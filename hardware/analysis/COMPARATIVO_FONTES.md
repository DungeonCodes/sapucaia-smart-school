# Fontes de alimentação e proteção

| Referência | Interface anunciada | Preço observado | Uso na REV1 |
| --- | --- | ---: | --- |
| Usinainfo SKU 3509 | 5 V DC / 3 A, 5,5 × 2,1 mm | R$ 52,46 | Candidata econômica, fabricante e proteção ainda a comprovar. [Usinainfo](https://www.usinainfo.com.br/fonte-chaveada-usb-e-p4/fonte-de-alimentacao-5vdc-3a-plug-p4-55x21mm-3509.html) |
| Mean Well GST18A05-P1J | 5 V / 3 A, P1J de 2,1 mm | R$ 124,65 | Alternativa documentada, fora do subtotal-base. [Ficha Mean Well](https://www.meanwell.com/Upload/PDF/GST18A/GST18A-SPEC.PDF) · [Mean Well Brasil/LRI](https://www.meanwellbrasil.com.br/fontes-acdc/adaptadores/fonte-industrial-de-mesa-acdc-de-5v-3a-15w-com-plug-de-2-1mm-nivel-vi) |

R$ 72,19 por fonte e R$ 721,90 para dez é diferença potencial de preço, condicionada à qualificação da fonte econômica. A fonte que passar no piloto define o modelo de reposição e o acoplamento P4. Antes de lote, avaliar fabricante, lote, documentação de segurança, garantia, polaridade, curso do plug, regulação, ripple, carga contínua, partida, aquecimento, comportamento em sobrecarga e estabilidade durante transmissão e picos de periféricos. Manter cabo original intacto. O ramo 12 V do P01 permanece separado.

## Distribuição e proteção

Prever dez conjuntos, um no piloto. Cada conjunto de referência possui dois WAGO 221-415 de um potencial cada, R$ 11,34 por par no orçamento, fixação e terminais a definir. A oferta de 20 peças por R$ 69,15 Pix é alternativa comercial com embalagem e preço distintos. Identificar vermelho para +5 V e preto para GND. Outros sinais e tensões terão etiquetas e cores próprias. Determinar bitolas, perda nos chicotes, corrente de cada ramo, montagem e isolamento. [Astheck](https://loja.astheck.com.br/wago/conector-wago-5-vias-221-415-4mm-unidade?limit=100) · [GMC Automação](https://www.gmcautomacao.com.br/conector-de-emenda-4-0mm-5-polos-221415-kit-c-20-136227/) · [Ficha WAGO](https://www.wago.com/gb/installation-terminal-blocks-and-connectors/splicing-connector-with-levers/p/221-415)

| Opção | Verificar no GATE-003 |
| --- | --- |
| Fusível ou PPTC | Corrente de partida, temperatura interna, abertura ou atuação, resistência, coordenação com fonte e bitolas. |
| Schottky em série | Queda e dissipação na corrente real. O 1N5819 da V4 fica fora da seleção automática. |
| MOSFET de proteção | Condição de acionamento, comportamento reverso, transientes, fuga e dissipação. |
| eFuse, p. ex. família TPS25947 | Faixa de entrada, variante, partida, limite, bloqueio reverso, resposta a falhas e dissipação. [Família TI](https://www.ti.com/product/TPS25947) |
| Conversor 3,3 V dedicado | Margem térmica, corrente contínua e transitória, retorno de corrente e relação com as demais fontes. |

Priorizar proteção contra inversão, sobrecorrente e curto, desacoplamento e mitigação de transientes conforme exposição. Ordem de proteção e seccionamento pendente. O orçamento de corrente do GATE-002B permanece referência preliminar. Dimensionar por perfil e ensaiar em 5 V, 3,3 V e 12 V separadamente. Cargas 3,3 V devem seguir o orçamento da alimentação da placa ou ter regulador próprio. Verificar referência comum nos circuitos sem isolamento e manter a energia de 12 V separada da entrada P4 de 5 V. Verificar isolamento ou comutação do USB antes de qualquer alimentação simultânea. [Orçamento anterior](ORCAMENTO_PRELIMINAR_CORRENTE.md) · [Guia DevKitC-1](https://documentation.espressif.com/esp-dev-kits/en/latest/esp32s3/esp32-s3-devkitc-1/user_guide_v1.1.html)

A GST18A05-P1J é classe I, com entrada CA IEC C14. Para a oferta sem cabo, considerar um cabo C13 com condutor de proteção e frete ao comparar. [Ficha Mean Well](https://www.meanwell.com/Upload/PDF/gst18a/gst18a-spec.pdf)
