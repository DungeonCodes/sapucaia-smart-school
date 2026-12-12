# 07 · P03 · Ultrassom e RGB

**GATE-004 · revisão A · CONDICIONAL.** Esquema intermediário por redes e terminais. Operações marcadas BLOCKED na tabela exigem solução antes de executar. [SVG editável](07-P03_LIXEIRAS.svg) · [Ligações por fio](../wiring/LIGACOES_MASTER.md)

### Caminho de seleção e Echo

| Ref. | Terminais | Valor/condição |
|---|---|---|
| U37 SN74LVC244A | 1A1/2/3←GPIO39/40/41, 1A4←GPIO42, 2A1←GPIO21, 2A2←GPIO2 | VCC PER, /OE ambos em OE_PER_N da folha 03, entradas restantes em GND. PD do lado DEV conforme master. |
| U31 74HCT238 | A0/A1/A2←1Y1/2/3 de U37, E1 ativo baixo via Q31.C, E2 ativo baixo em GND, E3←2Y1 de U37 | VCC=5V_P03, TTL, mínimo 4,5 V. E1 PU 10 kΩ a 5 V; preferir base 6,8 kΩ e PD 47 kΩ em Q31 2N3904. PD 10 kΩ em E3. Y0–Y4 para drivers Trigger. Y5–Y7 NC. |
| U32 74HC4051 | A:S0, B:S1, C:S2 compartilhados; E ativo baixo via Q32.C; VEE=GND; Y0–Y4 de U33, Z para U34.A | VCC PER. E PU 10 kΩ a PER. Q32 base 6,8 kΩ e PD 47 kΩ. Fixar Y5–Y7 em alto por 47 kΩ ou deixar canais isolados com Z em PU 47 kΩ PER, conforme escolha validada. |
| U33 SN74LVC14A | Entradas 1A a 5A←Echo X31–X35. Saídas inversoras 1Y a 5Y→U32.Y0–Y4 | VCC PER. Cada Echo com 1 kΩ série, 47 kΩ PD e proteção de baixa C condicionada. Entrada restante fixada a GND e saída NC. |
| U34 SN74LVC1G17 | A=Z U32; Y=GPIO1 | VCC DEV e Ioff; PU 47 kΩ DEV na saída. Medir largura do pulso baixo. |
| F31–F35 | Entre TB03 +5V e cada ramal | Referência Littelfuse 1206L025YR, Ihold 0,25 A a 20 °C e Itrip 0,50 A em condições da ficha, ou fusível DC substituível equivalente. Verificar capacidade de interrupção e seletividade a quente. |

Y0–Y4 de U31 usam a mesma célula de potência de alta do RGB descrita abaixo, com QNPN e QT3x alimentado pelo ramo após F3x. Saída do QT3x → 220 Ω → Trigger; 47 kΩ do Trigger a retorno de sonda. Assim a falha do alimentador do ramal não cria uma segunda fonte por Trigger. Caracterizar vazamento e pulsos sob falha. Um comando vence somente se endereço válido, E1 baixo, E2 baixo e E3 alto. Com a transição de endereço, force E3 baixo e desarme antes de trocar A0…A2. Começar com janela inativa de 10 µs em torno da troca e Trigger de 10 µs se a ficha do exemplar aceitar. Janela 60 ms por ramo na caracterização, com proteção contra ecos tardios e faixa de leitura derivado da zona morta. A 343 m/s, 6 m → aproximadamente 35 ms ida/volta. Resolução RMT inicial 1 µs, meta de erro eletrônico ≤50 µs (≈8,6 mm). Testar saída antes/durante/depois de reset e strap, perda de reserva/energia e travamento. RMT recebe o pulso invertido e nenhuma entrada ESP recebe Echo em 5 V.

### PCA9685 e célula por cor

U35 PCA9685, VDD=PER, GND comum, SDA/SCL no lado PER de U05, endereço padrão 0x40 sob straps, V+ dos servos deixa-se sem ligação. Usar 100 nF por CI, bulk condicionado em TB03 e pull-up local OE de 10 kΩ. Configurar futuramente boot com todos os canais em FULL_OFF, OUTDRV push-pull e OUTNE que mantenha zero ou alta impedância com PD do driver. U36 **SN74LVC1G123** retriggerável em 3,3 V PER, A baixo, borda positiva em B, /CLR da saída U39 SN74LVC1G08, AND entre o supervisor PER U38 TLV803E de 3,0 V com PU 10 kΩ e DEV_GOOD da folha 03. U39 opera em PER com 100 nF e Ioff. R36=330 kΩ de PER para Rext/Cext e C36=4,7 µF entre Cext e Rext/Cext, conforme pinagem TI. Q de U36 → Rbase 6,8 kΩ → Q36.B com PD 47 kΩ; Q36.C leva /OE a baixo só enquanto o watchdog estiver ativo. Medir tolerância e derating do RC para expiração entre 0,5 e 2 s e heartbeat candidato ≤200 ms. Software futuro só produz heartbeat após confirmar transação/recência e estado seguro. Falha de I²C e heartbeat estático deixam OE subir após expiração. Quando um ramo falhar, o circuito de proteção e a sequência limitam propagação; rever GND se houver falha comum.

**Canal único**: saída PWM → 6,8 kΩ → base do 2N3904, base PD 47 kΩ, emissor GND. Coletor → 1 kΩ → gate AO3401A. Gate → 10 kΩ → source ao +5V pós F3x. Dreno → resistor de cor → contato R/G/B → anodo. Cátodo comum → contato 8 → retorno RGB dedicado até TB03. MOSFET de alta abre com base baixa; a perda do 5 V do ramo deixa a carga sem alimentação. 510 Ω no vermelho e 360 Ω no verde/azul são pontos de ensaio: com 4,9 V úteis e Vf 2,0/3,0 V, cerca de 5,7/5,3 mA. Considerar Vf mínimo, 5 V máximo, resistores, queda e brilho; alvo 5–8 mA/cor, até 120 mA em 15 canais. A 8 mA mesmo com RDS(on) 85 mΩ, perda típica de cálculo do MOSFET ≈5,4 µW em condução; resistor 510 Ω no mesmo ensaio dissipa até ≈33 mW. Dimensionar e medir corrente agregada e temperatura. Os 10 kΩ/1 kΩ mantêm gate próximo da referência do source quando não acionado.

| Lixeira | Seletor A2 A1 A0 | X | Ultrassônico / Trigger / Echo | Canais U35 |
|---:|---|---|---|---|
| 1 | 000 | X31 | US31 / Y0 / Y0 | 0, 1, 2 |
| 2 | 001 | X32 | US32 / Y1 / Y1 | 3, 4, 5 |
| 3 | 010 | X33 | US33 / Y2 / Y2 | 6, 7, 8 |
| 4 | 011 | X34 | US34 / Y3 / Y3 | 9, 10, 11 |
| 5 | 100 | X35 | US35 / Y4 / Y4 | 12, 13, 14 |

Canal 15 em reserva e desabilitado. X31–X35: pino 1 +5 V após proteção, 2 GND da sonda, 3 Trigger, 4 Echo, 5 R, 6 G, 7 B, 8 retorno RGB. Usar 0,22–0,34 mm² sob confirmação do comprimento/corrente e terminal Molex. Em 5 m, 0,22 mm², 0,10 A e fator térmico 1,2, a queda no laço é ≈94 mV sem contatos. Separar PWM de Echo, preferir pares adequados, avaliar blindagem/terra em um lado conforme ensaio. Com dois cabos, o pinout divide vias 1–4 e 5–8 em famílias/compras distintas. Medir OD e confirmar faixa Metaltex, retentores e esforços. [74HCT238](https://assets.nexperia.com/documents/data-sheet/74HC_HCT238.pdf) · [SN74LVC14A](https://www.ti.com/product/SN74LVC14A) · [NXP PCA9685](https://www.nxp.com/docs/en/data-sheet/PCA9685.pdf) · [TI monostável](https://www.ti.com/lit/ds/symlink/sn74lvc1g123.pdf) · [AO3401A](https://www.aosmd.com/res/datasheets/AO3401A.pdf)
