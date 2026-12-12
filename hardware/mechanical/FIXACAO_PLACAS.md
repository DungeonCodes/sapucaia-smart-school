# Fixação individual de placas

**PROPOSTO — GATE-003.** Conceitual, sem escala e pendente de medições físicas.

Fixar a expansão à base por suportes nos furos da amostra e manter espaço para retirar o ESP32 verticalmente, inserir USB, apertar bornes, soltar chicotes e preservar antena. Nylon M2/M2,5/M3 e alturas **5, 6, 8 e 10 mm** são famílias de triagem. Medir o contorno e espessura da PCB, rebarbas e saliência de soldas. A altura deve superar a maior saliência inferior, incluindo flexão, variação de montagem e folga de isolamento. Confirmar comprimento útil do parafuso e engate sem atingir componentes. Não assumir M3 na expansão.

| Módulo | Estratégia |
|---|---|
| RTC DS3231 | Separadores pelos furos ou berço periférico sem pressão. Bateria acessível com intervenção autorizada e proteção contra retirada indevida. Confirmar suporte e variante, inclusive carregamento antes de escolher célula. |
| PCA9685 | Espaçadores/berço aparafusado à base, reservar acesso OE, conectores e ventilação dos estágios RGB. Duas unidades na frota, apenas P03. |
| Regulador Pololu #2857 | Dois furos nominais 0,086″ para M2/#2. Fabricante indica 17,8 × 17,8 × 8 mm; validar o lote e a folga para terminais/fluxo térmico. |
| Auxiliar | Fenolite 7×9 cm é a referência REV1. Comparar 9×15 cm, duas menores e futura PCB pelo volume, caminho de sinais, fixação e manutenção. Aceitar somente após secção térmica e espaço de engenharia. |
| Proteção, driver, adaptação e controle | Fixar na auxiliar se integrados. Se placas próprias, fixar cada módulo pelos furos ou por berço sem pressão em cabos, capacitores e componentes. Mapear se requer novos fixadores. |
| Cartão e controles | SD no conector de retenção da PCB do TFT com acesso. Botões/LED fixados na auxiliar ou por mecanismo de painel conforme SKU, terminais isolados. |

Usar espaçadores isolantes, arruelas quando não interferirem na PCB, e parafusos com torques do SKU. Parafuso metálico e insertos só em posições com margem de isolamento e retenção verificadas. Instalar insertos em suportes impressos com nervura e parede adequadas após ensaio de torque, arrancamento, fadiga e temperatura; não aplicar insertos quentes diretamente no gabinete. [Pololu #2857](https://www.pololu.com/product/2857) · [Matriz](MATRIZ_FIXACAO_MECANICA.md)
