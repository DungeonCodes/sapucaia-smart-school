# Cores, etiquetas e identificação

Usar cor, etiqueta e conector polarizado em conjunto. Se o cabo multipolar tiver outras cores de fábrica, registrar correspondência real e etiquetar as duas extremidades. Predomínio de preto para retornos, com G12 e RGB_K identificados separadamente.

| Função | Cor | Etiqueta mínima |
|---|---|---|
| +5 V | vermelho | 5V / 5V_PROT |
| GND | preto | GND |
| 3,3 V | laranja | DEV ou PER |
| 12 V | amarelo | 12V ou VALV_LOW |
| Retorno isolado 12 V | preto | G12 |
| I²C SDA/SCL | violeta / cinza | SDA / SCL |
| SPI MOSI/MISO/SCK | azul / verde / branco | MOSI / MISO / SCK |
| CS, D/C, reset, select, habilitação | marrom | função e origem/destino |
| Trigger/Echo | azul / branco | TRIG / ECHO |
| PWM/R/G/B | marrom para PWM lógico; rosa/verde/azul para R/G/B potência | PWM_CH / RGB-R / RGB-G / RGB-B |
| Retorno RGB | preto com anilha branca | RGB_K |
| ADC | amarelo com etiqueta | ADC; família física de sinal distinta da de potência |
| 1-Wire e DHT11 | verde / cinza | 1-WIRE / DHT |

Padrão `CE-nn/P0n` para central/perfil, `CE-nn-Uxx` para placa, `CE-nn-Xxx` para conector, `CE-nn-Lnnn` para o segmento do chicote, `CE-nn-RAM-0n` para ramal e `CE-nn-SEN-nn` para sensor. Identificar saída e destino também na ficha de manutenção. Alocação de referência para as duas equipes por perfil, sem presumir identidade das equipes reais.

| Central | Perfil | Banco reservado | Suporte do chicote |
|---|---|---|---|
| CE-01 | P01 | Equipe A | Etiquetas do perfil; cinco ramais somente no P03 |
| CE-02 | P02 | Equipe A | Etiquetas do perfil; cinco ramais somente no P03 |
| CE-03 | P03 | Equipe A | Etiquetas do perfil; cinco ramais somente no P03 |
| CE-04 | P04 | Equipe A | Etiquetas do perfil; cinco ramais somente no P03 |
| CE-05 | P05 | Equipe A | Etiquetas do perfil; cinco ramais somente no P03 |
| CE-06 | P01 | Equipe B | Etiquetas do perfil; cinco ramais somente no P03 |
| CE-07 | P02 | Equipe B | Etiquetas do perfil; cinco ramais somente no P03 |
| CE-08 | P03 | Equipe B | Etiquetas do perfil; cinco ramais somente no P03 |
| CE-09 | P04 | Equipe B | Etiquetas do perfil; cinco ramais somente no P03 |
| CE-10 | P05 | Equipe B | Etiquetas do perfil; cinco ramais somente no P03 |
