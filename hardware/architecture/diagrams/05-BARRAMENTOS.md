# 05 · Barramentos

**CONCEITUAL · NÃO HOMOLOGADO · PENDENTE DE MEDIÇÕES FÍSICAS.** TFT/SD com CS próprios, Echo com captura temporal.

```mermaid
flowchart LR
    N0["ESP32"]
    N1["SPI: TFT e SD"]
    N2["I²C: RTC e perfis"]
    N3["ADC: solo e nível/luz"]
    N4["1-Wire e DHT11"]
    N5["PWM e Echo P03"]
    N0 --> N1
    N0 --> N2
    N0 --> N3
    N0 --> N4
    N0 --> N5
```

[SVG editável](05-BARRAMENTOS.svg)
