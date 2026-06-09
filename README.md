# Smart Rose Flower Monitoring System

## Deliverable 1

### Group Porsche

| Name             | Registration Number |
| ---------------- | ------------------- |
| Peter Nyamu      | 155390              |
| Kimberly Wanjiru | 159745              |
| Joy Senetwo      | 157463              |
| Joe Ndeto        | 169686              |
| Jesse Mbugua     | 149540              |

---

# Evidence of Group Work

## Online Meeting

![Group Meeting](group_meeting.jpeg)



---

# 1. Rose Flower Growth Requirements

| Metric            | Recommended Range                                               |
| ----------------- | --------------------------------------------------------------- |
| Temperature       | Day: 24–27°C, Night: 15–18°C                                    |
| Relative Humidity | 60–70% RH                                                       |
| Soil Type         | Loose, fertile, well-drained loamy soil                         |
| Soil Moisture     | Moist but not waterlogged; drip irrigation recommended          |
| Soil pH           | 5.5–6.5                                                         |
| Sunlight Exposure | Minimum 6–8 hours; ideally 14–16 hours in greenhouse production |

---

# 2. Hardware Components

| Component                        | Purpose                                   |
| -------------------------------- | ----------------------------------------- |
| ESP32S DevKit Wi-Fi + BLE Module | Main microcontroller                      |
| DHT22 (AM2302)                   | Measures temperature and humidity         |
| MQ-5 Gas Sensor                  | Detects methane, propane, butane, and LPG |
| 1.3" IIC 128×64 OLED Display     | Displays local sensor readings            |
| 5V 1-Channel Relay Module        | Controls external devices                 |
| Soil Moisture Sensor             | Measures soil moisture                    |
| Soil pH Sensor                   | Measures soil pH                          |
| BH1750/LDR Light Sensor          | Measures light intensity                  |
| Breadboard                       | Circuit prototyping                       |
| Jumper Wires                     | Electrical connections                    |
| 4.7kΩ, 10kΩ, 20kΩ Resistors      | Pull-up and voltage divider circuits      |
| 100nF and 10µF Capacitors        | Noise filtering and power stability       |
| 12V-to-5V Buck Converter         | Voltage conversion                        |
| 5V-to-3.3V Regulator             | Powers 3.3V components safely             |

---

# 3. Datasheet Links

| Component                        | Datasheet Link                                                                                                   |
| -------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| ESP32S DevKit Wi-Fi + BLE Module | https://docs.espressif.com/projects/esp-dev-kits/en/latest/                                                      |
| DHT22 (AM2302)                   | https://cdn.sparkfun.com/assets/f/7/d/9/c/DHT22.pdf                                                              |
| MQ-5 Gas Sensor                  | https://www.sparkfun.com/datasheets/Sensors/Biometric/MQ-5.pdf                                                   |
| 1.3" IIC 128×64 OLED Display     | https://www.waveshare.com/wiki/1.3inch_OLED_Module                                                               |
| 5V 1-Channel Relay Module        | https://components101.com/switches/5v-single-channel-relay-module-pinout-features-applications-working-datasheet |

---

# 4. Schematic Diagrams

## 4.a ESP32S Connected to MQ-5, DHT22 and LCD

![Schematic 1](schematic1.jpeg)

---

## 4.b ESP32S Connected to MQ-5 Interfaced with Another ESP32S Connected to DHT22

![Schematic 2](schematic2.jpeg)

---

## 4.c ESP32S Connected to DHT22 Connected to a Relay Which is Connected to Another ESP32S Connected to MQ-5

![Schematic 3](schematic3.jpeg)

---

# References

1. Espressif Systems. *ESP32 Development Kit Documentation.*

2. Waveshare Electronics. *1.3-inch OLED Display Documentation.*

3. DHT22 (AM2302) Temperature and Humidity Sensor Datasheet.

4. MQ-5 Gas Sensor Datasheet.

5. 5V Single-Channel Relay Module Documentation.
