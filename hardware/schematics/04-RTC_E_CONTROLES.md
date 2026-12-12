# 04 · RTC e controles

**GATE-004 · revisão A · CONDICIONAL.** Esquema intermediário por redes e terminais. Operações marcadas BLOCKED na tabela exigem solução antes de executar. [SVG editável](04-RTC_E_CONTROLES.svg) · [Ligações por fio](../wiring/LIGACOES_MASTER.md)

| Ref. | Terminais e passivos |
|---|---|
| U05 TCA9517A | VCCA=DEV, VCCB=PER, EN=PER, SDAA/SCLA no ESP e SDAB/SCLB em X03/X21/X41/PCA conforme perfil. GND comum, 100 nF em cada alimentação. |
| RP05A/B | Dois 4,7 kΩ em DEV e dois 4,7 kΩ em PER como ponto de partida. Contar pull-ups dos módulos em paralelo. Subida alvo ≤1 µs a 100 kHz. |
| RTC01 DS3231 | X03: VCC PER, GND, SDA, SCL. Endereço 0x68; eventual EEPROM na faixa 0x50–0x57 conforme strap. INT e 32K sem uso. |
| BT01 | Bateria e suporte do módulo do RTC | Identificar variante e medir circuito de carga antes de inserir célula. CR2032 só em suporte sem carga ativa; opção recarregável somente conforme especificação real. |
| LED01/02 | LED local de cátodo comum e falha. GPIO4/5/6/7 → X04 → 680/390/390/680 Ω em série para anodos. Cátodos → GND. |
| SW01/02 | GPIO15/16 com PU 10 kΩ DEV, botão NO até GND. PD 47 kΩ em cada comando de LED. |

O offset VOL do lado B exige medir os periféricos e o seu VIL, capacidade de pull-down e corrente de todos os pull-ups. Exemplo C=200 pF e Req=2,35 kΩ dá tr≈0,40 µs. Testar nível quando um domínio está desligado e garantir ausência de pull-up 5 V em qualquer ligação ESP. P02 e P04 mantêm segmentos fisicamente curtos; extensão diferencial somente se necessário. [TCA9517A](https://www.ti.com/lit/ds/symlink/tca9517a.pdf) · [DS3231](https://www.analog.com/en/products/ds3231.html) · [NXP UM10204](https://www.nxp.com/docs/en/user-guide/UM10204.pdf)
