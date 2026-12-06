# 💧 Water Level Monitoring System

An IoT water tank monitor built on the **ESP8266 (NodeMCU)** and the **Blynk** platform. An ultrasonic sensor measures the water level, which is shown on a 16x2 LCD and five LEDs and sent to the Blynk app. A relay lets you switch a water pump on or off remotely.

## Features

- Contactless water level measurement with an HC-SR04 ultrasonic sensor
- Five level states: **Very Low, Low, Medium, High, Full**
- Level shown on a 16x2 I2C LCD and on a 5-LED bar
- Live level sent to the Blynk app (virtual pin `V0`)
- Remote pump control from the app (virtual pin `V1`) through a relay
- Wi-Fi connectivity via ESP8266

## Hardware Required

| Component | Qty |
|-----------|-----|
| NodeMCU ESP8266 (or compatible) | 1 |
| HC-SR04 ultrasonic sensor | 1 |
| 16x2 LCD with I2C backpack (PCF8574) | 1 |
| 5V relay module (active-LOW) | 1 |
| LEDs | 5 |
| 220 Ω resistors (LEDs) | 5 |
| Resistors for echo voltage divider (1 kΩ + 2 kΩ) | 1 set |
| Water pump and external supply | 1 |
| Jumper wires, breadboard | – |

## Pin Summary

| Function | Pin |
|----------|-----|
| Ultrasonic TRIG / ECHO | `D7` / `D8` |
| LEDs 1 to 5 | `D0`, `D3`, `D4`, `D5`, `D6` |
| Relay | `3` (GPIO3) |
| LCD SDA / SCL | `D2` / `D1` |

See [docs/wiring.md](docs/wiring.md) for the full table and important notes (voltage divider on ECHO, boot pins, relay on GPIO3).

## Software Requirements

- [Arduino IDE](https://www.arduino.cc/en/software)
- ESP8266 board package (add `http://arduino.esp8266.com/stable/package_esp8266com_index.json` in *Preferences → Additional Boards Manager URLs*, then install **esp8266** from Boards Manager)
- Libraries (Library Manager): **Blynk** and **LiquidCrystal I2C**

## Blynk Setup

1. Create a free account at [Blynk Cloud](https://blynk.cloud) and install the Blynk app.
2. Create a **Template** and a **Device** from it.
3. Add these datastreams:

   | Virtual Pin | Name | Type | Range |
   |-------------|------|------|-------|
   | `V0` | Water Level | Integer | 0 – tank height in cm |
   | `V1` | Pump | Integer | 0 – 1 |

4. Build the dashboard: a **Gauge/Level** widget on `V0` and a **Switch** on `V1`.
5. Note the **Template ID**, **Template Name** and **Auth Token** from the device's *Device Info* tab.

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/Water_Level_Monitoring_System.git
   cd Water_Level_Monitoring_System
   ```
2. Create your secrets file:
   ```bash
   cp secrets.example.h secrets.h
   ```
3. Edit `secrets.h` with your Blynk and Wi-Fi details.
4. Open `Water_Level_Monitoring_System.ino` in the Arduino IDE.
5. Set `MaxLevel` to your tank's sensor-to-bottom distance in cm (default is `10`).
6. Select **Tools → Board → NodeMCU 1.0 (ESP-12E Module)** and the correct port.
7. Upload, then open the Serial Monitor at **9600 baud**.

> `secrets.h` is in `.gitignore`, so your credentials are never pushed to GitHub.

## How It Works

1. The ultrasonic sensor measures the distance from the sensor (mounted at the top) down to the water surface.
2. Water level = `MaxLevel − distance`, sent to Blynk on `V0`.
3. The distance is compared with thresholds set as a percentage of `MaxLevel`:

   | Distance (smaller = fuller) | State | LEDs on |
   |-----------------------------|-------|---------|
   | ≥ 75% of MaxLevel | Very Low | 1 |
   | ≥ 65% | Low | 2 |
   | ≥ 55% | Medium | 3 |
   | ≥ 45% | High | 4 |
   | ≤ 35% | Full | 5 |

4. The switch on `V1` turns the relay (pump) on or off.

## Project Structure

```
Water_Level_Monitoring_System/
├── Water_Level_Monitoring_System.ino   # Main sketch
├── secrets.example.h                   # Credentials template (copy to secrets.h)
├── docs/
│   └── wiring.md                       # Wiring guide
├── .gitignore
├── LICENSE
└── README.md
```

## Future Improvements

- Automatic pump control (on at low level, off when full)
- Low-level and overflow notifications
- Water level history graph
- Median filtering of sensor readings for stability

## Acknowledgements

Based on the water level monitoring tutorial by [srituhobby](https://srituhobby.com).

## License

Released under the [MIT License](LICENSE).
