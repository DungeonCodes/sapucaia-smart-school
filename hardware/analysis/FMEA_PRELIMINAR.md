# FMEA preliminar elétrica e mecânica

Análise qualitativa antes do piloto. Crítica indica risco de dano relevante, contaminação, aquecimento ou exposição a falha de impacto alto. Alta indica perda de segurança funcional ou risco material. Média indica perda localizada de função. Probabilidade e evidências residuais serão registradas depois dos ensaios. Os estados seguros são requisitos de projeto. [Plano de bancada por ID](PLANO_QUALIFICACAO_BANCADA.md)

| ID | Modo de falha | Causa | Efeito | Risco | Prevenção | Mitigação | Estado seguro | Teste |
|---|---|---|---|---|---|---|---|---|
| F01 | Inversão de polaridade | Fonte ou plugue incorreto | Dano generalizado | Alta | Polarização e marcação; eFuse com proteção reversa | Cortar entrada, inspecionar | Entrada inativa | A2 |
| F02 | Curto-circuito | Contato entre fios ou PCB | Calor e queda de barramento | Crítica | Fusível de respaldo e limite ativo; compor proteção e seção | Desligar e testar por ramo | Sem energia no trecho em falha | A2 |
| F03 | Sobrecorrente | Ramo sobrecarregado ou pico excessivo | Reset e aquecimento | Alta | Reservas e proteção coordenada; barramentos segregados | Limitar/rearmar após inspeção | Trecho bloqueado | A1/A2 |
| F04 | Falha da fonte | Regulação, cabo ou ripple | Perda de dados e comando | Alta | Fonte qualificada e detecção de instabilidade | Desenergizar e diagnosticar | Saídas em desligado físico | A1/A6 |
| F05 | Falha do regulador | Curto, sobrevoltagem ou perda de margem | Dano em lógica/periféricos | Alta | Domínios separados, proteção e monitoramento | Isolar ramo de 3,3 V | Ramo bloqueado e atuadores desabilitados | A3 |
| F06 | Falha de sensor | Descalibração, cabo ou dado inválido | Decisão errada de perfil | Alta | Janela/limites e detecção por canal | Sinalizar dado inválido | P01 fecha; demais preservam diagnóstico | A5/A6 |
| F07 | Falha de driver | MOSFET em curto ou aberto, relé soldado | Carga em estado indesejado | Crítica | Gate fail-off, análise de corte independente, supressão | Desligar fonte do ramo e inspecionar | Sem potência disponível ao atuador | A6 |
| F08 | Válvula que não fecha | Sujeira, hidráulica, driver em curto | Irrigação contínua | Crítica | Válvula NF, verificar filtragem, pressão e corte independente | Corte de 12 V e válvula manual acessível | Interromper fluxo; isolar infraestrutura | A6 |
| F09 | Cabo rompido | Tração, passo de curva inadequado | Sinal intermitente ou aberto | Alta | Alívio, raio, ensaio de retenção e diagnóstico | Isolar ponto e substituir cabo | Falha indicada; outros ramos operam | A5/M2 |
| F10 | Entrada de água | Junta, furo ou conexão inadequados | Curto e corrosão | Crítica | Vedação mecânica, tampões, gabarito e ensaio | Desenergizar e secar/inspecionar antes de nova energização | Equipamento desenergizado | M3 |
| F11 | Condensação | Mudanças térmicas e umidade | Corrosão e leituras erradas | Alta | Inspecionar exposição, sem abertura de ventilação por conveniência | Desligar, revisar disposição e proteção | Sem leitura válida até restabelecer | M3/M4 |
| F12 | Superaquecimento | Carga simultânea e caixa fechada | Degradação ou deformação | Crítica | Mapa térmico, folgas, derating e proteção | Desligar ramo, revisar materiais | Sem carga no ponto quente | A1/A3/M4 |
| F13 | Parafuso solto | Torque ou rosca incompatível | Peça solta ou curto | Alta | Inspeção de torque e montagem de fixadores adequados | Desenergizar e reapertar/repôr por SKU | Sem operação com peça solta | M1/M2 |
| F14 | Suporte deformado | Fluência, calor e orientação de impressão | Perda de alinhamento/contato | Alta | Testar material, orientar camadas e limitar carga | Substituir e revisar geometria | Módulo imobilizado ou central fora de uso | M2/M4 |
| F15 | Display solto | Falha nos apoios PCB | Dano ao vidro e terminais | Alta | Moldura removível e retenção mecânica | Isolar alimentação e remontar | Sem carga sobre LCD | M1/M2 |
| F16 | Pressão sobre LCD | Altura ou flexão da tampa | Trinca e falha visual | Média | Folga ótica real e apoio na PCB | Rever elevação e tolerâncias | Display fora de uso até troca | M1 |
| F17 | PCB em contato com fundo | Espaçador baixo ou base condutora | Curto ou ruído | Alta | Isolamento e altura após medir soldas | Cortar energia e montar com folga | Placa isolada da base | M1/A2 |
| F18 | Esforço sobre conectores | Chicote curto ou remoção sem desconectar | Falha intermitente ou solda trincada | Alta | Guias, desconexão identificada e laço de serviço | Substituir conector afetado | Circuito isolado | M2 |
| F19 | Chicote prensado pela tampa | Folga inadequada ou rota ruim | Vazamento e dano de isolação | Alta | Inspecionar trilha da junta e curso | Reencaminhar e substituir se deformado | Sem energizar até inspeção | M1/M3 |
| F20 | Cabo sustentando tampa | Falta de apoio independente | Rompimento e queda da tampa | Alta | Suporte na base e apoio próprio da tampa | Desconectar e reparar danos | Sem carga no chicote | M1/M2 |
| F21 | Deslocamento do WAGO | Sem retenção ou cabo sob tração | Exposição de terminais/curto | Alta | Suporte original ou validado; terminais e alavancas livres | Isolar e reaplicar retenção | Sem energia até fixação | M2/A2 |
| F22 | Falha de ramal P03 | Curto, Echo travado ou conector solto | Falha causal entre lixeiras | Alta | Proteção individual, mux com timeout e OE seguro | Isolar ramal e sinalizar falha | Outros ramais independentes e LEDs seguros | A5 |
| F23 | Realimentação USB | P4, VBUS e linhas lógicas compartilhados | Corrente reversa e controle indesejado | Alta | Programação USB isolada e sequência documentada | Desconectar e inspecionar proteção | Sem tensão no lado desconectado | A4 |
| F24 | Bateria RTC inadequada ou acessível | Módulo com carregamento ou berço acessível | Dano ou retirada indevida | Alta | Confirmar variante/célula e limitar acesso | Retirar do uso e substituir só com especificação | Célula protegida e correta | M1/A3 |
