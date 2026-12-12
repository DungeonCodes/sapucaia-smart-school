# Arquitetura elétrica geral

**PROPOSTO — GATE-003.** Engenharia documental. Revisão A. A qualificação física é etapa posterior.

A central híbrida combina ESP32-S3 N16R8 removível, expansão compatível com o lote, ST7735 SK3870, microSD e DS3231, controle local e porta de perfil. A DevKit recebe 5 V pela entrada de placa candidata e mantém sua regulação local. Um barramento periférico de 3,3 V separado alimenta os módulos compatíveis. O GND de referência dos domínios sem isolamento converge na distribuição. No P01, energia de potência/retorno da válvula permanece externa e independente.

| Domínio | Caminho candidato | Limite a validar |
|---|---|---|
| 5 V comum | P4 → fusível de respaldo → interruptor DC → eFuse → distribuição | Quedas, coordenação, corrente de partida e acesso protegido. |
| 3,3 V DevKit | Regulador da DevKit para a própria placa | Temperatura, revisão, picos de rádio e margem da alimentação da placa. |
| 3,3 V periférico | Buck alimentado pela distribuição 5 V | Dropout e ripple em baixa tensão, startup, compatibilidade de TFT/SD e simultaneidade. |
| 12 V P01 | Fonte externa fechada, proteção, driver e válvula NF | Estado seguro sob perda do 5 V, falha do driver, condição hidráulica e baixa tensão acessível. |

A expansão 44 pinos tem três opções de compra herdadas: Smart Kits R$ 29,90, Bit Maker R$ 28,40 e Usinainfo 9136 R$ 33,73. Escolha de orçamento Smart Kits, 79 × 70 × 10 mm anunciados para a expansão isolada. Confirmar passo 2,54 mm, separação 23/25,5 mm conforme o SKU, simetria do encaixe, polaridade e continuidade dos 44 terminais, fixação, corrente de trilhas e bornes, acesso USB e posição da antena. Inspecionar regulador/diodo da expansão antes de alimentar e manter o caminho de potência dos periféricos na distribuição. As outras duas expansões permanecem candidatas. [Guia oficial DevKitC-1](https://documentation.espressif.com/esp-dev-kits/en/latest/esp32s3/esp32-s3-devkitc-1/user_guide_v1.1.html) · [Pesquisa da expansão](../analysis/ANALISE_EXPANSAO_ESP32.md)

[Diagramas 01–11](diagrams/README.md) · [Interfaces](INTERFACES_EXTERNAS.md) · [Bancada](../analysis/PLANO_QUALIFICACAO_BANCADA.md)
