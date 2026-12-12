# 10 · Interfaces externas

**GATE-004 · revisão A · CONDICIONAL.** Esquema intermediário por redes e terminais. Operações marcadas BLOCKED na tabela exigem solução antes de executar. [SVG editável](10-INTERFACES_EXTERNAS.svg) · [Ligações por fio](../wiring/LIGACOES_MASTER.md)

X00 e X13 separam os conectores da fonte 5 V e da fonte P01 12 V por geometria. X14 só admite a válvula. Os X31–X35 de oito vias compartilham pinout de lixeira, identificados por ramal na central. X21/X41 são I²C e compartilham codificação elétrica compatível. X11/X42/X43, X51–X53 mantêm terminais de cada transdutor conforme seus perfis. USB01 permanece interno até definir estratégia de vedação.

| Rede | Distribuição e proteção |
|---|---|
| +5 V | W01, vermelho, P4 por trás do seccionamento indicado na folha 01. |
| GND | W02, preto, retorno de distribuição 5 V e 3,3 V. |
| G12 | Separado no P01, preto com etiqueta G12, transposição por opto na folha 05. |
| RGB_K | Separado de GND_SONDA no cabo, converge no ponto em estrela TB03. |
| 3V3_DEV / 3V3_PER | Bornes separados, laranja com etiquetas distintas. A troca de chicotes deve ser mecanicamente bloqueada onde houver risco de tensão ou atuação incompatível. |
| Passagem | Fixação/vedação mecânica e etiqueta externa. Um cabo por prensa-cabo convencional. Conectores sem grau comprovado ficam em abrigo protegido. |

Os [pinouts dos 21 conectores](../wiring/CONECTORES.md) e os [segmentos das ligações](../wiring/LIGACOES_MASTER.md) são parte desta folha. Rodar continuidade em face de acoplamento, inspeção de crimp, posição da trava e teste de desconexão individual antes da energização.
