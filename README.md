# About

My collection of ESPHome configurations includes the following platforms:

- [MH-Z19 CO_2 Gas Sensor + TM1637 4 Digit 7 Segment Display](/templates/sensors/gas_co2_mhz19_display.yaml) ([Example Device](/example-mhz19-tm1637-co2.yaml))
- [MH-Z19 CO_2 Gas Sensor + Red LED + Green LED](/templates/sensors/gas_co2_mhz19_2led.yaml) ([Example Device](/example-mhz19-2led-co2.yaml)) (deprecated)
- [CAJOE Geiger Counter / Radiation Sensor](/templates/sensors/radiation_cajoe.yaml) ([Example Device](/example-cajoe-radiation.yaml))
- [IKEA Vindriknting Particle Sensor](/templates/sensors/radiation_cajoe.yaml) ([Example Device](/example-vindriktning-particle.yaml))

All [boards](/templates/boards/) are configured to use ESP-IDF instead of Arduino for [Bluetooth proxy](/templates/common/bluetooth_proxy.yaml) performance. Additionally, all devices are configured to expose the [wifi_signal](/templates/sensors/wifi_signal.yaml) sensor.

# Setup

Install [uv](https://docs.astral.sh/uv/) and copy an example from the repository root.

```bash
cp -n example-mhz19-tm1637-co2.yaml my-device.yaml
```

- Set the device names and IP in `my-device.yaml`. Check the board and pins.
- Set Wi-Fi credentials in `secrets.yaml`. Never commit credentials.
- Check network settings in [common.yaml](templates/common/common.yaml) and set `platform: esphome` under `ota:`.

## First install (USB)

Connect the board, then validate and flash. Select the serial port when prompted.

```bash
uvx --from esphome==2026.12.2 esphome config my-device.yaml &&
uvx --from esphome==2026.12.2 esphome run my-device.yaml
```

## Update over Wi-Fi (OTA)

Use the existing device YAML and replace `<device-ip>` with its current IP.

```bash
uvx --from esphome==2026.12.2 esphome run my-device.yaml --device '<device-ip>'
```

After reboot, check the sensor readings. Press Ctrl+C to exit the logs.
