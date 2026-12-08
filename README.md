# Recon
An intrusion alert system designed for use with an ESP32 microcontroller.

## Wiring

| Component | Signal | ESP32 GPIO | Notes |
|---|---|---:|---|
| Red LED | `LED_1` | 2 | |
| Yellow LED | `LED_2` | 4 | |
| Green LED | `LED_3` | 15 | |
| Passive buzzer | `BUZZER` | 27 | |
| I2C data | `I2C_SDA` | 21 | For MPU-6050 |
| I2C clock | `I2C_SCL` | 22 | For MPU-6050 |
| SPI clock | `SPI_SCK` | 18 | For OLED|
| SPI MISO | `SPI_MISO` | 19 | For OLED|
| SPI MOSI | `SPI_MOSI` | 23 | For OLED|
| OLED chip select | `OLED_CS` | 5 | |
| OLED data/command | `OLED_DC` | 16 | |
| OLED reset | `OLED_RST` | 17 | |