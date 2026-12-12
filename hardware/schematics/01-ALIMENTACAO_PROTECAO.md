# 01 · Alimentação e proteção

**GATE-004 · revisão A · CONDICIONAL.** Esquema intermediário por redes e terminais. Operações marcadas BLOCKED na tabela exigem solução antes de executar. [SVG editável](01-ALIMENTACAO_PROTECAO.svg) · [Ligações por fio](../wiring/LIGACOES_MASTER.md)

| Ref. | Peça / candidato | Terminais e rede |
|---|---|---|
| PS01 / X00 | Usinainfo 3509 ou Mean Well GST18A05-P1J / P4 painel | Centro 5V_IN, luva GND. Confirmar centro positivo, curso e corrente ≥3 A. |
| F01 / S01 | Eaton BK/S506-2-R, T 2 A, DC 32 V declarado, em porta-fusível coberto / chave DC | F01 entre 5V_IN e 5V_FUSED, chave entre 5V_FUSED e 5V_SWITCHED. Confirmar ruptura DC, temperatura, corrente de partida e placa de origem. |
| U00 | TPS25947EVM canal 4 para diagnóstico do piloto, ou porta-módulo equivalente validado | J16 VIN4/GND e J15 VOUT4/GND. Verificar ramo de configuração e habilitação em 5 V antes de ligar à central. |
| W01 / W02 | dois 221-415 de cinco polos | Via 1 entrada. Via 2 DevKit. Via 3 buck. Via 4 placa P03 (somente no P03). Via 5 positiva livre, via 5 GND alimenta TB01. |
| U02 | Pololu D24V22F3 #2857 | VIN/5V_PROT e GND. VOUT/3V3_PER. EN permanece habilitado pelo módulo; PG fica em ponto de teste. |
| TB01 / TB02 | Bornes no auxiliar | Separar dois positivos de 3,3 V. GND comum na distribuição dos circuitos de 5 V, afastado de G12 do P01. |

Configurar U00 antes de instalar. RILM de **1,65 kΩ, 1%** é a referência de ficha para **1,8–2,2 A** (condições publicadas a 12 V e faixa térmica); verificar a 5 V. No canal 4 da EVM, UVLO **10,83 V** e OVLO **16,38 V** constam na tabela de fábrica. Rever os divisores e jumpers pela revisão do esquema. Selecionar J19 3–4 para 2 A, J18 3–4 para 1,83 ms e J20 3–4 para 0,2 mV/µs como ponto de partida documentado. Confirmar os componentes de entrada do CH4, em especial TVS e capacitância polarizada, antes de aplicar polaridade inversa. Definir UVLO/OVLO a partir do envelope de entrada, das tolerâncias do componente mais restritivo e da queda real. O canal requer ajuste, medição de rampa, blanking e tempo de rearme. F01 pode não abrir se a fonte limitar a corrente antes da sua curva. Comprovar que o sistema limita energia, inclusive na janela anterior a desligar o módulo.

WAGO: 11 mm de decapagem conforme ficha e classe/bitola do condutor. Não colocar condutores diferentes na mesma alavanca. Fixar dois suportes 221-505, com polaridades identificadas e laço independente. Testar continuidade de GND antes de aplicar 5 V. [TI EVM, figs. 3-1 e 5-1](https://www.ti.com/lit/ug/slvuc01/slvuc01.pdf) · [Ficha Eaton F01](https://www.eaton.com/us/en-us/skuPage.BK%7B%7DS506-2-R.html) · [Comparativo](../analysis/COMPARATIVO_PROTECAO_SIMPLIFICADA.md)
