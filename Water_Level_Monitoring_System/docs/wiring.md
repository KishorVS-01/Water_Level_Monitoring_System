# Wiring Guide (NodeMCU ESP8266)

| Component            | Pin on component | NodeMCU pin (GPIO)   |
|----------------------|------------------|----------------------|
| HC-SR04 ultrasonic   | VCC              | VIN (5V)             |
|                      | GND              | GND                  |
|                      | TRIG             | D7 (GPIO13)          |
|                      | ECHO             | D8 (GPIO15) *via voltage divider* |
| 16x2 I2C LCD         | VCC              | VIN (5V)             |
|                      | GND              | GND                  |
|                      | SDA              | D2 (GPIO4)           |
|                      | SCL              | D1 (GPIO5)           |
| LED 1 (Very Low)     | anode (+ resistor) | D0 (GPIO16)        |
| LED 2 (Low)          | anode (+ resistor) | D3 (GPIO0)         |
| LED 3 (Medium)       | anode (+ resistor) | D4 (GPIO2)         |
| LED 4 (High)         | anode (+ resistor) | D5 (GPIO14)        |
| LED 5 (Full)         | anode (+ resistor) | D6 (GPIO12)        |
| Relay module         | VCC / GND        | VIN (5V) / GND       |
|                      | IN               | `3` = GPIO3 (RX pin) |

LED cathodes go to GND through a 220 Ω resistor each.

## Notes
- **Echo pin level:** the HC-SR04 echo output is 5 V but ESP8266 pins are 3.3 V tolerant only. Use a voltage divider (for example 1 kΩ + 2 kΩ) on the ECHO line.
- **Boot pins:** D3 (GPIO0), D4 (GPIO2) and D8 (GPIO15) affect booting. If the board will not boot or upload, disconnect those LEDs / the echo wire temporarily.
- **Relay on GPIO3:** the sketch uses GPIO3, which is the RX pin of the USB serial. It can disturb serial uploads and the Serial Monitor. Disconnect the relay input while uploading, or move the relay to a free pin and change `#define relay`.
- The relay is **active-LOW**: the pin is driven `LOW` to switch the pump ON.
- Power the pump from a separate supply through the relay.
- Default LCD I2C address is `0x27`. If the screen stays blank, try `0x3F`.
