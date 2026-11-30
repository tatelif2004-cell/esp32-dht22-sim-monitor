# ESP32 DHT22 Simulation Monitor

Temperature and humidity reading simulation using an ESP32 and a DHT22 sensor on Wokwi.

## Connections
- **VCC** $\rightarrow$ `3V3`
- **GND** $\rightarrow$ `GND`
- **DATA / SDA** $\rightarrow$ `GPIO 15`

## Output Format
Outputs CSV lines in the serial monitor in the format `zaman_ms,sicaklik_c,nem_yuzde,durum` (`OK` or `ERR_SENSOR_READ`).