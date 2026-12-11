# Gabarito dimensional preliminar

**Conceitual, sem escala e sem cotas de furação.** Gabinete Steck transparente, referência comercial 1399780, 234 × 174 × 90 mm como referência externa informada. A loja apresenta 23,4 × 17,5 cm na página comercial. Confirmar largura, profundidade útil e tolerâncias com o fabricante e amostra. Os R$ 63,68 são referência registrada, com revalidação de CEP e preço pendente. [Gabinete Steck](https://www.telhanorte.com.br/caixa-de-passagem-cega-23-4x17-5cm-14-transparente-steck-1399780/p)

| Região | Alocação preliminar | Verificações antes de aprovar |
| --- | --- | --- |
| Tampo transparente | Visada do ST7735, sem furo como primeira opção | Altura de leitura, visibilidade, fixação interna, reflexão, transição de cabos, acesso microSD. |
| Parede lateral | Entrada P4, interruptor DC, botões, eventual USB | Recorte, espessura, porcas, conectores, ferramenta, vedação, curso do plugue. |
| Fundo interno | Placa de expansão e ESP32 removível, RTC, proteção, distribuição, placa auxiliar conforme arquitetura | Distância dos postes e paredes, profundidade, intervalo de bornes, acesso a parafusos, retirada do ESP32, encaixe SD e USB. |
| Face inferior, preferencial | Passagens, tampões e ramais externos | Distância entre furos, rigidez, bordas, gaxetas, contraporca, chaves, raio de curvatura, espaço interno e folgas. |

Medir parede útil, nervuras, ressaltos, diâmetros e profundidade da caixa, contorno e furos da expansão, distância entre fileiras de headers, dimensões dos conectores montados, rigidez e espaço para soltar chicotes. Reservar percurso separado para energia e sinais e evitar carga de tração nos bornes. Instalar protoboard e jumpers Dupont apenas na bancada. Uma placa auxiliar continua candidata para proteção ou drivers. Demonstração de encaixe depende do conjunto real.

```mermaid
flowchart TB
    Lid["Tampa transparente: visada do ST7735"]
    Side["Lateral: P4, interruptor, botões e acesso USB"]
    Core["Fundo: expansão, ESP32 removível, RTC e microSD"]
    Power["Proteção, barramentos e placa auxiliar"]
    Bottom["Face inferior preferencial: prensa-cabos e tampões"]
    Out["Ramais externos por perfil"]
    Lid --- Core
    Side --- Power
    Core --- Bottom
    Power --- Bottom
    Bottom --- Out
```

[Vista editável](../architecture/LAYOUT_MECANICO_CONCEITUAL.svg)
