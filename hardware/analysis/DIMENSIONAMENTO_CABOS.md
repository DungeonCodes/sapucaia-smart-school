# Dimensionamento de cabos e matriz de passagem V2

Dimensionar pelo menor limite de corrente, temperatura, contato, isolamento, agrupamento e proteção de cada trecho. Alvo inicial condutor cobre 0,50–0,75 mm² no tronco interno 5 V e ramo 12 V; 0,22–0,34 mm² em sinais e ramais de baixa corrente. Compatibilidade com bornes, crimpagem, pinos, capa, distância e perdas são condições. Não inferir diâmetro da capa pela bitola. O lado de rede fica integralmente nos conjuntos externos certificados.

Laço condutor R = 2ρL/A, ΔV = I·R, perda = I²R. Cobre ρ≈0,01724 Ω·mm²/m a 20 °C. Adotar fator de sensibilidade térmica 1,2 e adicionar contatos. Exemplos de triagem:

| Trecho hipotético | Cálculo do condutor | Queda com fator 1,2 |
|---|---|---:|
| Tronco interno 0,5 m, 0,50 mm², 1,8 A | R=0,0345 Ω, P≈0,112 W | 74 mV |
| Uma lixeira a 5 m, 0,22 mm², 0,10 A | R=0,784 Ω, P≈8 mW | 94 mV |
| Válvula a 5 m, 0,75 mm², 0,85 A | R=0,230 Ω, P≈0,166 W | 234 mV |

Distribuição de exemplo em 5 V: se a fonte entregar 4,75 V sob carga, 74 mV de tronco e ≈50 mV na eFuse deixam ≈4,63 V antes dos contatos. Conferir a tolerância mais estrita e limitar a perda após medição. Verificar queda, aquecimento e esforços de curto de cada conector. Proteger pontos expostos e conferir queda e crosstalk nas duas pontas sob PWM e rádio.

## Matriz V2

[CSV UTF-8 com delimitador ponto e vírgula](MATRIZ_CABOS_PRENSA_CABOS_V2.csv) · [Matriz 002D preservada](MATRIZ_CABOS_PRENSA_CABOS.csv)

| ID | Perfil | Cabo | Vias | Bitola mm² | Funções | Passagens | Conector | Comprimento | Ø externo | Faixa candidata de aperto | Estado |
|---|---|---|---|---|---|---:|---|---|---|---|---|
| CB-01 | P01 | Solo | 3 | 0,22–0,34 | 3,3 V/GND/ADC | 1 | Polarizado interno | PENDENTE | PENDENTE | CH M12 4–6,5; M16 4,5–8; M20 6–11 | CONDICIONAL |
| CB-02 | P01 | Comando driver | 2–4 | 0,22–0,34 | Sinal/retorno ou par isolado | 1 | Polarizado distinto de potência | PENDENTE | PENDENTE | CH M12 4–6,5; M16 4,5–8; M20 6–11 | CONDICIONAL |
| CB-03 | P01 | Válvula 12 V | 2 | 0,50–0,75 | +12 V e retorno de potência | 0 | Chave mecânica exclusiva 12 V, fora da central | PENDENTE | PENDENTE | Conforme montagem | CONDICIONAL |
| CB-04 | P02 | AHT20 | 4 | 0,22–0,34 | 3,3 V/GND/SDA/SCL | 1 | Polarizado, avaliar CB-05 combinado | PENDENTE | PENDENTE | CH M12 4–6,5; M16 4,5–8; M20 6–11 | CONDICIONAL |
| CB-05 | P02 | BH1750 | 4 | 0,22–0,34 | 3,3 V/GND/SDA/SCL | 1 | Combinação possível, 1 em vez de 2 passagens | PENDENTE | PENDENTE | CH M12 4–6,5; M16 4,5–8; M20 6–11 | CONDICIONAL |
| CB-06 | P03 | Lixeiras combinadas | 8 | 0,22–0,34 | Sonda +5/GND/Trigger/Echo, RGB 3 cores e retorno | 5 | Multipolar polarizado com alívio | PENDENTE | PENDENTE | CH M12 4–6,5; M16 4,5–8; M20 6–11 | CONDICIONAL |
| CB-07 | P03 | Ultrassom em separado | 4 | 0,22–0,34 | +5/GND/Trigger/Echo | 5 | Contingência, parear com CB-08 | PENDENTE | PENDENTE | CH M12 4–6,5; M16 4,5–8; M20 6–11 | CONDICIONAL |
| CB-08 | P03 | RGB em separado | 4 | 0,22–0,34 | R,G,B e retorno | 5 | Contingência, parear com CB-07 | PENDENTE | PENDENTE | CH M12 4–6,5; M16 4,5–8; M20 6–11 | CONDICIONAL |
| CB-09 | P03 | Abrigo periférico | 4 ou 8 | 0,22–0,34 | Entradas à jusante, por lixeira | 0 | Contagem separada V5-P03-PASS | PENDENTE | PENDENTE | Conforme montagem | CONDICIONAL |
| CB-10 | P03 | Sonda pré-terminada | Original | Pendente | Interface OEM | 0 | Passagem divisível ou painel, sem cortar plugue | PENDENTE | PENDENTE | Conforme montagem | CONDICIONAL |
| CB-11 | P04 | BME280 | 4 | 0,22–0,34 | 3,3 V/GND/SDA/SCL | 1 | Polarizado protegido | PENDENTE | PENDENTE | CH M12 4–6,5; M16 4,5–8; M20 6–11 | CONDICIONAL |
| CB-12 | P04 | T1592 | 3 | 0,22–0,34 | Alimentação, GND e ADC | 1 | Polarizado; versão e excitação pendentes | PENDENTE | PENDENTE | CH M12 4–6,5; M16 4,5–8; M20 6–11 | CONDICIONAL |
| CB-13 | P04 | LDR | 2–3 | 0,22–0,34 | Elemento resistivo ou módulo | 1 | Polarizado protegido | PENDENTE | PENDENTE | CH M12 4–6,5; M16 4,5–8; M20 6–11 | CONDICIONAL |
| CB-14 | P05 | Sonda DS18B20 A | 3 | 0,22–0,34 | 3,3 V/GND/1-Wire | 1 | Vedação por capa real | PENDENTE | PENDENTE | CH M12 4–6,5; M16 4,5–8; M20 6–11 | CONDICIONAL |
| CB-15 | P05 | Sonda DS18B20 B | 3 | 0,22–0,34 | 3,3 V/GND/1-Wire | 1 | Verificar derivações e identificação | PENDENTE | PENDENTE | CH M12 4–6,5; M16 4,5–8; M20 6–11 | CONDICIONAL |
| CB-16 | P05 | DHT11 | 3 | 0,22–0,34 | Alimentação/GND/Dados | 1 | Área protegida e ventilada | PENDENTE | PENDENTE | CH M12 4–6,5; M16 4,5–8; M20 6–11 | CONDICIONAL |
| CB-17 | COMUM | Tronco interno protegido | 2 | 0,50–0,75 | +5 V/GND | 0 | P4 de painel separado, terminais protegidos | PENDENTE | PENDENTE | Conforme montagem | CONDICIONAL |

Os diâmetros nominais de rosca M12/M16/M20 são 12/16/20 mm. O furo e sua tolerância dependem do fabricante, da gaxeta e da ligação. M12 documentado 4–6,5 mm apesar de oferta 3–6,5. M16 4,5–8 mm apesar de oferta 4–8. M20 6–11 mm. Uma capa por prensa-cabo convencional. Usar tampa para passagem ociosa, insertos múltiplos certificados ou elementos bipartidos para cabo pré-terminado. [Metaltex CH](https://arquivo.metaltex.com.br/produtos/pdf/ch.pdf)

| Estratégia | Perfis e produção |
|---|---|
| Específica, hipótese de custo | P01 2, P02 2, P03 5, P04 3, P05 3. Duas equipes por perfil geram 30 posições ativas + 3 reservas. |
| Específica, chicote separado P03 | 40 posições, +4 reservas, duas caixas P03 com 10 aberturas. |
| Universal de 5, P03 combinado | 50 aberturas, 30 ativas, 20 tampões e 3 reservas de prensa-cabos. Inviável para P03 segregado sem revisão. |
| P02 combinado | Pode retirar duas posições ativas da frota mediante ensaio, antes de atualizar custo. |
| P03 abrigos | 20 prensa-cabos periféricos de referência (dois por lixeira); manter distintos das 30 ou 40 entradas nas centrais. |

Quando a corrente passa por mais de um contato, somar as resistências reais completas. Desconexão/codificação impede contato de 12 V com 5/3,3 V. Deixar folga, alívio de tração, raios adequados e espaço para contraporca. [Vedação 002D](ANALISE_PASSAGEM_E_VEDACAO.md) · [P03](../architecture/ARQUITETURA_P03.md) · [Gabarito](../mechanical/GABARITO_DIMENSIONAL_V2.md)
