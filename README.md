# Recon
Recon is a physical intrusion detection device that’s designed to alert the user when it detects any movement or tampering in the room that it’s deployed in. The user can plug the device next to any location they want to keep secure and arm it via a web dashboard when they are away. When the device detects any movement in front of it, it will send an alert to the dashboard notifying the user of an intrusion and sound an alarm to encourage the intruder to go away. It also detects whether the device itself has been moved, and will send an alert if it thinks it’s been moved around.

## Getting Started

### 1. Gather the hardware

- ESP32 DevKit V1
- SSD1306 SPI OLED display
- MPU6050 accelerometer/gyroscope
- HC-SR04P ultrasonic distance sensor
- Red, yellow, and green LEDs (can be any color and it will still work)
- Passive buzzer
- Breadboard and jumper wires
- USB data cable
- An MQTT Broker setup with MQTT credentials

### 2. Wire the components

## Wiring

This table shows how the components should be wired into the ESP32.
The components should also be wired into +3.3V and GND individually if they have power and ground pins.
| Component | Signal | ESP32 GPIO | Notes |
|---|---|---:|---|
| Red LED | `LED_1` | 2 | Wire this in series with a 220 Ohm resistor |
| Yellow LED | `LED_2` | 4 | Wire this in series with a 220 Ohm resistor |
| Green LED | `LED_3` | 15 | Wire this in series with a 220 Ohm resistor |
| Passive buzzer | `BUZZER` | 27 | |
| Ultrasonic trigger | `TRIG` | 26 | For HC-SR04P|
| Ultrasonic echo | `ECHO` | 25 | For HC-SR04P|
| I2C data | `I2C_SDA` | 21 | For MPU-6050 and ATECC608A |
| I2C clock | `I2C_SCL` | 22 | For MPU-6050 and ATECC608A |
| SPI clock | `SPI_SCK` | 18 | For OLED |
| SPI MOSI | `SPI_MOSI` | 23 | For OLED |
| OLED chip select | `OLED_CS` | 5 | For OLED |
| OLED data/command | `OLED_DC` | 16 | For OLED |
| OLED reset | `OLED_RST` | 17 | For OLED |

### 3. Build and upload the firmware

1. Install [Visual Studio Code](https://code.visualstudio.com/) and the PlatformIO IDE extension.
2. Open this repository folder in VS Code.
3. Confirm that `platformio.ini` selects the `esp32dev` board and that `src/main.cpp` uses team ID `"recon"`:

   ```cpp
   #define TEAM_ID "recon"
   ```

   If you change the team ID, replace `recon` in the MQTT topics used by the Node-RED flow as well.
4. Connect the ESP32 over USB, then use PlatformIO's **Upload** action.
5. Open the PlatformIO **Serial Monitor** at `115200` baud.

### 4. Provision the ESP32

The ESP32 needs credentials entered into its NVS flash before it can operate. Enter `PROVISION` in the Serial Monitor and press Enter. Then enter:

- Wi-Fi SSID
- Wi-Fi password, or leave it blank for an open network
- HiveMQ cluster URL, such as `abc123.s1.eu.hivemq.cloud`
- HiveMQ MQTT username
- HiveMQ MQTT password

On later boots, enter `FORGET` at the startup prompt to erase them. `STATUS` prints the connection state, and `PUB` publishes one environment reading immediately.


### 5. Start the dashboard

1. Install and run Node-RED.
2. In the Node-RED editor, import `flows.json` from the `nodered` directory in the repo.
3. Install `node-red-dashboard` from the palette manager if it is not already available.
4. Open each MQTT node's broker configuration and enter the HiveMQ cluster URL, port `8883`, MQTT username, and MQTT password used above. Keep TLS certificate verification enabled.
5. Deploy the flow.
6. Open `http://SERVERIP:1880/dashboard/lab5`, replacing `SERVERIP` with the IP address of the Node-RED server.
7. Open the `Verify signed device payloads` node and change the `TRUSTED_PUBLIC_KEY_HEX` value to the public key given by the ESP32 in the Serial Monitor.

The device publishes to `iot/recon/environment`, `iot/recon/events`, and `iot/recon/status`, and subscribes to `iot/recon/cmd`.

### 6. Reproduce an intrusion alert

1. Connect the ESP32 to Wi-Fi and confirm that the dashboard shows it as online.
2. Use the dashboard's **Arm** button to set `armed = true`.
3. Move an object at least 100 mm closer or farther from the HC-SR04 sensor, or move the MPU6050 enough to change acceleration magnitude by at least `3 m/s²`.
4. The firmware publishes an event and activates the LEDs and buzzer for up to five minutes.
5. Press **Dismiss** to stop the active alert, **Arm** to enable future detections, or **Disarm** to disable detections.
