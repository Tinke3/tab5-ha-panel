# M5Stack Tab5 – Home Assistant wall panel

An M5Stack Tab5 used as a Home Assistant control panel on the hallway wall. It runs [ESPHome](https://esphome.io) with [LVGL](https://esphome.io/components/lvgl/), so no cloud service or tablet app is needed.

## Hardware

| | |
|---|---|
| Device | M5Stack Tab5 (ST7121 display controller) |
| Display | 5" IPS touchscreen, 1280 × 720 (MIPI-DSI) |
| SoC | ESP32-P4, 32 MB PSRAM, 16 MB flash |
| Wireless | Wi-Fi 6 through an ESP32-C6 co-processor |

## Features

A navigation bar on the left switches between four pages:

- **Home**: outdoor temperature and "feels like", today's high and low, rain and wind, a big clock, and a 24-hour forecast in 3-hour steps. If the EV battery is low and the car is not set to charge, a charging warning appears.
- **Indoor air**: temperature and humidity for each room, plus CO₂ where available. CO₂ turns orange above 900 ppm and red above 1200 ppm.
- **EV**: spot electricity price, battery level and range. Pick the charging mode (*Charge now*, *Overnight* or *Price limit*) and adjust its settings (ready time, target level) with +/- buttons.
- **Cameras**: snapshots from five cameras in a grid, plus the latest person and vehicle detections. Tap a snapshot to open it full size.

Also:
- The screen turns off after 90 seconds of inactivity. Touch, the hallway motion sensor or the *Wake display* button in Home Assistant wake it up.
- When the front yard or carport camera detects a person, the display wakes up and opens that camera full size.

## Files

```
esphome/
  tab5-hallway.yaml              # complete ESPHome configuration for the Tab5
  secrets.yaml.example           # template for your secrets
homeassistant/
  weather_sensors.yaml           # weather sensors (today + 24 h forecast, feels like)
  packages/ev_charging.yaml      # EV charging control (go-eCharger + Nord Pool)
```

## Setup

### 1. Prerequisites

- Home Assistant with the ESPHome Builder add-on, or the ESPHome command line. You need a recent ESPHome release with support for the ESP32-P4, the `mipi_dsi` display and the `esp32_hosted` component.
- A USB-C cable for the first install.

### 2. Home Assistant sensors

1. **Weather**: add the contents of `homeassistant/weather_sensors.yaml` to `configuration.yaml` (or your own template file). It expects `weather.forecast_home` (e.g. Met.no) and an outdoor temperature sensor `sensor.ruuvi_outdoor_temperature`.
2. **EV** (optional): copy `homeassistant/packages/ev_charging.yaml` to `config/packages/` and add this to `configuration.yaml`:
   ```yaml
   homeassistant:
     packages: !include_dir_named packages
   ```
   Check the entities listed at the top of the file and set the helper values (input_number etc.) once.
3. Restart Home Assistant.

### 3. Secrets

Copy `esphome/secrets.yaml.example` to your ESPHome folder as `secrets.yaml` and fill in:

- Wi-Fi credentials and a fallback hotspot password
- API encryption key and OTA password (ESPHome Builder generates these for a new device)
- `ha_url`: your Home Assistant address, e.g. `http://homeassistant.local:8123`
- `ha_token`: a long-lived access token for camera snapshots (HA → Profile → Security)

> **Security:** the token is stored in the device's flash and has the same permissions as the user it was created for. Consider creating a dedicated user with limited permissions for it. `secrets.yaml` is listed in `.gitignore`.

### 4. Adapt the entities

Change the entity IDs in `esphome/tab5-hallway.yaml` to match your Home Assistant:

| What | Example ID in the file |
|---|---|
| go-eCharger prefix | `substitutions: charger: go_echarger_000000` |
| Car integration prefix | `substitutions: car: my_car` |
| Outdoor temperature | `sensor.ruuvi_outdoor_temperature` |
| Room sensors | `sensor.ruuvi_<room>_temperature / _humidity / _carbon_dioxide` |
| Motion sensor | `binary_sensor.motion_hallway_occupancy` |
| Cameras | `camera.cam_<name>_high`, `binary_sensor.cam_<name>_person_detected` |
| House power (W) | `sensor.p1_meter_power` |
| Spot price | `sensor.nordpool_kwh_fi_eur_3_095_0255` |

Room and camera names and counts are easy to change. The Indoor air and Cameras page layouts are built for ten rooms and five cameras.

### 5. Flash the device

1. Create a new device in ESPHome Builder and replace its YAML with `tab5-hallway.yaml`.
2. Do the first install over USB (*Install → Plug into this computer*). After that, updates are installed over the air.
3. The first build can take a while, because the fonts and ESP-IDF are downloaded.

### 6. In Home Assistant

1. The device shows up automatically under *Settings → Devices & services → ESPHome*.
2. In the device options, enable **"Allow the device to perform Home Assistant actions"**: the EV page buttons change Home Assistant helpers.

## Tips and known issues

- **Touch**: on the ST7121 version, touch is read by polling (50 ms) with a fixed calibration, because the interrupt line did not work.
- **Orientation**: `rotation: 90` is landscape with USB-C on the right. If your device is the other way round, use `270`.
- **CPU speed**: 360 MHz is stable; 400 MHz is still experimental in ESPHome.
- **Camera snapshots**: Home Assistant scales the images with the `camera_proxy` API's `width`/`height` parameters, and the Tab5 fetches only one image at a time to save memory.

## License

MIT
