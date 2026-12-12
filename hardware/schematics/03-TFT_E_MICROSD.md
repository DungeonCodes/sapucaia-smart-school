# 03 · TFT e microSD

**GATE-004 · revisão A · CONDICIONAL.** Esquema intermediário por redes e terminais. Operações marcadas BLOCKED na tabela exigem solução antes de executar. [SVG editável](03-TFT_E_MICROSD.svg) · [Ligações por fio](../wiring/LIGACOES_MASTER.md)

| Ref. | Componente | Rede |
|---|---|---|
| U03 | SN74LVC244A com Ioff, VCC=PER | 1A1–1A4 = RES, DC, CS TFT, MOSI. 2A1/2A2 = SCK, CS SD. Respectivos Y → X02. Ambos /OE no nó OE_PER_N, desabilitados até o DEV estabilizar. Entradas 2A3/2A4 em GND, saídas NC. |
| U04 | SN74LVC1G125 com Ioff, VCC=DEV | A=SD_MISO, /OE=SD_CS_N do DEV, Y=GPIO13. |
| T01 | SK3870 ST7735 e slot SD | X02.* na ordem de projeto. Usar rótulos físicos de função conferidos, com ramificações MOSI e SCK para as duas interfaces. SD_MISO exclusivo. |
| RBL01 | Limitação do LED ou jumper apenas quando resistência já interna | Série entre 3V3_PER e BL. Corrente definida pelo circuito e amostra. |

U06 é um supervisor TLV803E de 3,0 V, open-drain com PU 10 kΩ em DEV e desacoplamento de 100 nF. Após estabilização, DEV_GOOD aciona Q03 NPN por 6,8 kΩ. Q03 tem PD de base 47 kΩ e emissor em GND. Coletor no nó OE_PER_N com PU 10 kΩ em PER. Sem 3V3_DEV, Q03 abre e U03/U37 ficam em alta impedância. Conferir a variante e o intervalo de reset ensaiado.

PU DEV 10 kΩ nos dois CS. PU PER 10 kΩ em ambos CS no lado TFT/SD, manter ambos inativos antes de configurar SPI. PD DEV 47 kΩ em SCK, MOSI, D/C e RES, PD/PU nos respectivos nós PER conforme o padrão para interdição da energização. PD DEV 47 kΩ em MISO inativo. 100 nF em cada buffer e 100 nF + 10 µF junto a T01/SD, valores de partida sujeitos a lote. TFT SDO sem ligação no arranjo de escrita. Para card, iniciar ≤400 kHz e validar liberação de MISO, captura do primeiro byte e ausência de disputa durante boot e reset. Continuar a bloquear se slot ou TFT usar translator com níveis incompatíveis.

O anúncio SK3870 registra VCC 3,3–5 V, backlight 3,3 V, 58 × 35 × 7 mm e 13 mm com pinos. Nomes lógicos do chicote X02 não constituem ordem confirmada dos terminais físicos. Obter fotos legíveis e continuidade do lote, verificar LDO ou adaptação, tensão no cartão e alimentação do LED. Manter chicote curto, alvo de 0,20 m a medir, e alívio na base sem carga sobre a tampa. [SK3870](https://www.smartkits.com.br/display-lcd-tft-1-8-128x160-driver-st7735) · [SN74LVC244A](https://www.ti.com/product/SN74LVC244A) · [SN74LVC1G125](https://www.ti.com/product/SN74LVC1G125)
