# Matriz de fixação mecânica

Dimensões em mm. Espaços vazios correspondem a dados desconhecidos ou inaplicáveis. Para variantes P01/P02/P03, quantidade por central significa por central do perfil. Quantidades de suporte alternativo permanecem condicionais. A [matriz de origem CSV](MATRIZ_FIXACAO_MECANICA.csv) conserva os 20 campos e fontes.

| ID | Componente · modelo | X/Y/Z | Fixação candidata | Tipo | Central / produção | Medição |
|---|---|---|---|---|---|---|
| MX01 | Base · Steck S000055 candidata | 230/170/0,9 | Parafusada em pontos existentes, Conforme torres, Conforme base | COMERCIAL | 1 / 10 | Material, furos, rigidez e folga |
| MX02 | Display TFT · SK3870 1,8″ | —/—/— | S01 elevado na base, M2–M3 cond., 5–10 mm cond. | IMPRESSAO_3D | 1 / 10 | PCB, furos, saliências, curso SD e alinhamento |
| MX03 | Expansão ESP32-S3 · Smart Kits 44 pinos | 79/70/10 | Espaçadores na base, M2–M3 cond., 5–10 mm cond. | FIXACAO_DIRETA | 1 / 10 | Validar dimensões, furação, altura com ESP e bornes |
| MX04 | ESP32 removível · DevKitC-1 N16R8 | —/—/— | Inserção e retenção verificadas, —, — | FIXACAO_DIRETA | 1 / 10 | Lote, distância dos headers, massa e USB |
| MX05 | RTC · DS3231 | —/—/— | Berço ou espaçadores, M2–M3 cond., 5–10 mm cond. | IMPRESSAO_3D | 1 / 10 | PCB e bateria, altura e retenção |
| MX06 | Distribuidor +5 V · WAGO 221-415 + 221-505 | —/—/— | 221-505 na base, Pelo suporte, — | COMERCIAL | 1 / 10 | Furo, curso e distância alavanca |
| MX07 | Distribuidor GND · WAGO 221-415 + 221-505 | —/—/— | 221-505 na base, Pelo suporte, — | COMERCIAL | 1 / 10 | Furo, curso e distância alavanca |
| MX08 | Buck · Pololu D24V22F3 | 17,8/17,8/8 | Espaçadores na bandeja, M2, #2 ou M2, altura a medir | FIXACAO_DIRETA | 1 / 10 | Saliência, térmica e revisão |
| MX09 | Placa auxiliar · Fenolite candidata 7×9 cm | 70/90/— | Aparafusar na base, M2–M3 cond., 5–10 mm cond. | FABRICACAO_LOCAL | 1 / 10 | Contorno, furos, componentes e conversores |
| MX10 | Proteção geral · eFuse/fusível DC | —/—/— | Base ou auxiliar, Pelo componente, Quando separado | CONDICIONAL | 1 / 10 | Dimensões, afastamento e acesso |
| MX11 | PCA9685 P03 · Placa 16 canais | —/—/— | Berço ou espaçadores, M2–M3 cond., 5–10 mm cond. | IMPRESSAO_3D | 1 / 2 | PCB, terminais, espaço e retenção |
| MX12 | Seleção e proteção por ramal P03 · Mux, buffers, drivers e distribuição | —/—/— | Auxiliar ou módulo fixo separado, Conforme circuito, A definir | CONDICIONAL | 1 / 2 | Layout final e acessos |
| MX13 | Driver P01 · Comando separado e lado 12 V externo | —/—/— | PCB auxiliar da interface e abrigo do driver, Conforme circuito, A definir | CONDICIONAL | 1 / 2 | Dissipação e arquitetura |
| MX14 | Adaptação de perfis · Condicionamento ADC/digital/1-Wire | —/—/— | Fixação ou integração, A definir, A definir | CONDICIONAL | 1 / 10 | Verificar por perfil e lote |
| MX15 | Interruptor DC · Carling candidato | —/—/— | Parede lateral com gaxeta adequada, Do SKU, — | FIXACAO_DIRETA | 1 / 10 | Recorte, espessura, distância e terminais |
| MX16 | P4 · L721A/L721RAU candidatos | —/—/— | Retenção painel, Porca do SKU, — | FIXACAO_DIRETA | 1 / 10 | Recorte, acoplamento e folga |
| MX17 | Botões e LEDs · Tácteis, RGB e indicador de falha | —/—/— | Retenção do SKU, Do SKU, Se PCB | FIXACAO_DIRETA | 1 / 10 | Acesso e área de atuação |
| MX18 | Cartão · microSDHC 8 GB | —/—/— | Retenção do módulo, —, — | FIXACAO_DIRETA | 1 / 10 | Curso e acesso |
| MX19 | Prensa-cabos centrais · Metaltex CH M12/M16/M20 | —/—/— | Mecânico na face inferior, Contraporca original, — | FIXACAO_DIRETA | 2–5 / 30 | Capa, painel, diâmetro, contraporca |
| MX20 | Chicotes internos · Guias, presilhas e bases | —/—/— | S08 ou base aparafusada, Conforme suporte, — | IMPRESSAO_3D | 4 / 40 | Curva, retenção, torque e posição |
| MX21 | Sensores P02 externos · AHT20 e BH1750 | —/—/— | Parede ou suporte externo autorizado, Conforme amostra, — | IMPRESSAO_3D | 1 / 2 | Ventilação, ótica, ponto e fixação |

Fixadores isolantes estimados em orçamento com quatro pontos para expansão, quatro para a interface de fixação do TFT, quatro para placa auxiliar, dois para RTC, dois para buck e quatro para PCA9685 em cada P03. As contagens de pontos são alocações para custo. Confirmar furos e separar o que vier do kit original. [BOM mecânica](../bom/BOM_MECANICA_CANDIDATA.md)
