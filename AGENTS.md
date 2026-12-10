# AGENTS.md

Guidance for AI coding agents working in this repository.

## Project overview

**SensorCube** is an ESPHome firmware for an ESP32-C3 (`esp32-c3-devkitm-1`, ESP-IDF framework) environmental monitor. It measures temperature, humidity, air quality (eCO2/TVOC/AQI), light level and mmWave presence, and shows air quality on a WS2812 LED ring. It integrates with Home Assistant via the native ESPHome API.

There is no application code in the traditional sense: the project is **modular ESPHome YAML**, with C++ only inside `lambda:` blocks.

## Repository layout

| Path | Purpose |
|---|---|
| `sensorcube.yaml` | Main config. Defines root `substitutions`, `esphome.project.version`, includes every component via `packages:`, and the `update:` (HTTP manifest) entity. |
| `sensorcube.factory.yaml` | Factory/provisioning build. Includes `sensorcube.yaml` as a package and adds `improv_serial`, `dashboard_import`, logger baud `115200`, project version `dev`. This is the file built for releases. |
| `components/sensorcube-base.yaml` | ESP32 board, logger, I2C bus (GPIO6 SDA / GPIO7 SCL), `esp_uptime`, ESPHome version, restart/factory reset/safe mode buttons. |
| `components/network.yaml` | WiFi + AP + captive portal, API, `http_request`, OTA (esphome + http_request), web server v3, time (Home Assistant + SNTP fallback), "Online since" sensor. |
| `components/dht22.yaml` | DHT22/AM2302 temperature & humidity (GPIO5). |
| `components/ens160.yaml` | ENS160 air quality (I2C `0x53`) + AHT20 (I2C `0x38`) used as compensation sensor, plus "Air Quality" and "Air Quality Sensor Status" (warm-up / initial start-up) text sensors. |
| `components/ld2450.yaml` | LD2450 mmWave radar on UART (TX GPIO20 / RX GPIO21, 256000 baud), zones, counts, targets (angles of all 3 targets for the LED tracker), "Zone Preset" select, "Radar Data" text sensor (JSON with all targets, zones and zone type) for the radar map. |
| `components/ldr.yaml` | TEMT6000/LDR on ADC GPIO0 (`attenuation: auto`) → lux (gamma corrected), light percentage, daylight binary sensor with configurable threshold. |
| `components/ledring.yaml` | `led_ring` light (WS2812, GPIO4, `${num_leds}` LEDs) and all effects (incl. "Presence Tracker"); boot animation. |
| `components/led-air-quality.yaml` | Script + interval that drive `led_ring` from eCO2, ambient light and WiFi state; "LED Air Quality Indicator" switch. |
| `components/comfort.yaml` | "Comfort" text sensor (Stuffy / Too Cold / Too Warm / Too Dry / Too Humid / Comfortable) from DHT22 + eCO2. |
| `components/eco2-history.yaml` | 24 h eCO2 history in RAM as the "eCO2 History" text sensor (96 × 15 min, 2 base-36 chars each), drawn as a chart on the web server page by `components/web/sensorcube.js`. |
| `components/web/sensorcube.js` | The single `web_server.js_include` (set in `network.yaml`; ESPHome allows only one): eCO2 chart and radar map (live targets, draw/save zones). Each widget removes itself when its text sensor returns 404. |
| `components/diagnostics.yaml` | WiFi signal, ESP32 internal temperature, status binary sensor. |
| `dist/sensorcube-radar-card.js` | Home Assistant dashboard card (`custom:sensorcube-radar-card`): the radar map from `web/sensorcube.js`, fed by the "Radar Data" entity through `hass`, saving zones with `number.set_value` / `select.select_option`. Hand-written, no build step; it sits in `dist/` because HACS looks there. English + Dutch UI strings (follows the HA language), visual editor via `getConfigForm`. |
| `hacs.json` | Lets HACS install the card (custom repository, type Dashboard). HACS takes `dist/` from the latest release tag. |
| `static/` | Jekyll site for GitHub Pages (ESP Web Tools installer). |
| `.github/workflows/` | CI, firmware release, Pages publishing. |

## Build & test

ESPHome CLI is required (`pip install esphome`).

```bash
# Validate config only (fast, no toolchain build)
esphome config sensorcube.yaml
esphome config sensorcube.factory.yaml

# Full compile - this is what CI runs; both must succeed
esphome compile sensorcube.yaml
esphome compile sensorcube.factory.yaml

# Flash / OTA to a device
esphome run sensorcube.yaml
```

Always run at least `esphome config` on **both** root files after changing anything under `components/`, because the factory build layers on top of the main config.

## CI / release

- **`ci.yml`** (pull requests touching root `*.yaml` or `components/**`): builds `sensorcube.yaml` and `sensorcube.factory.yaml` with ESPHome `stable` via `esphome/build-action`.
- **`publish-firmware.yml`** (on GitHub Release published): builds `sensorcube.factory.yaml` with a pinned ESPHome version via `esphome/workflows`, uploads binaries + `SensorCube.manifest.json` (named after `combined-name`) to the release. The workflow replaces `version: dev` in the factory file with the release tag, so the published firmware reports the tag as its version. Keep the factory file's `version: dev` line as-is.
- **`publish-pages.yml`**: builds `static/` with Jekyll, downloads the latest release assets into `firmware/`, deploys to GitHub Pages (also triggered after Publish Firmware completes).
- Devices update via the `update:` http_request entity pointing at `releases/latest/download/SensorCube.manifest.json`; the web installer in `static/index.md` loads `firmware/SensorCube.manifest.json`. GitHub Pages is case-sensitive, so keep these names in sync with `combined-name`.
- `http_request.buffer_size_tx: 2048` is required: GitHub redirects release downloads to a ~1.5 kB signed URL.
- Releasing: bump `esphome.project.version` in `sensorcube.yaml` (used for local builds), then publish a GitHub Release with a matching tag (e.g. `v1.2.0`).
- When bumping the ESPHome version in `publish-firmware.yml`, also bump the `esphome/workflows` tag and test locally with the same ESPHome version.
- Dependabot keeps GitHub Actions versions up to date; keep actions pinned to explicit versions.

## Conventions

### Configuration style
- **One feature per file** in `components/`; wire it up with a `packages:` entry in `sensorcube.yaml` (`<name>: !include components/<file>.yaml`).
- **Substitutions over hardcoding**: put tunables (pins, intervals, offsets, thresholds, I2C addresses) in a `substitutions:` block at the top of the component, with an inline comment explaining the value. Prefix them with the component name (e.g. `dht22_temp_offset`, `ens160_eco2_window_size`).
- Root-level substitutions defined in `sensorcube.yaml` and used by components: `name`, `friendly_name`, `num_leds`, `log_level`, `logger_baud_rate`. Do not redefine these in components.
- Each component file starts with a short `#` comment describing what it does.
- File names use kebab-case (`led-air-quality.yaml`, `sensorcube-base.yaml`).

### Naming
- Entity `name:` values are **English**, title-ish case (e.g. `"Air Quality Index"`, `"Light Level"`, `"Restart device"`).
- Internal `id:` values are **snake_case English**, typically prefixed with the sensor (e.g. `ens160_eco2`, `dht22_temperature`, `led_ring`).
- Code comments and `ESP_LOG*` messages are in English. The `README.md` is written in Dutch; keep it Dutch when updating it.

### Sensor filtering pattern
Sensors follow this filter chain:
1. `offset:` for calibration (via substitution),
2. `sliding_window_moving_average:` for smoothing,
3. `lambda:` sanity check that logs with `ESP_LOGW("<component>", ...)` and returns `{}` (drop) or a clamped value.

Current calibration values (keep the explaining comments when changing them):
- DHT22 temperature: offset `-1`, window 5 / send every 5; valid range -40..80 °C; humidity 0..100 % (no offset: matches a reference humidity sensor).
- ENS160 eCO2: offset `-100` ppm (calibrated against a Sensirion SCD40), window 10 / send every 5; clamped to 400..65000 (the ENS160 never reports below 400 ppm, so the minimum stays 400 after the offset).
- AHT20: temperature offset `-7`, humidity offset `+12` (matched to the DHT22) to compensate for ENS160 self-heating.

### Entity categorisation
- `entity_category: diagnostic` for WiFi signal, status, uptime/"Online since", restart/factory reset/safe mode buttons.
- `entity_category: config` for user-tunable numbers (e.g. "Daylight Threshold").
- No `entity_category` for primary measurements and for "Ventilation Needed" (ON at ≥ "Ventilation Threshold", OFF below threshold − `ventilation_hysteresis`).
- `entity_category: config` also for the "LED Air Quality Indicator" switch.
- `disabled_by_default: true` for advanced or risky entities (factory reset, safe mode, ESP32 temperature, LD2450 firmware/BT MAC, LD2450 Bluetooth).
- `internal: true` for helper sensors that should not be exposed (AHT20 compensation sensors).

### Hardware / GPIO map
Pins are defined in the component that uses them, not centrally:

```
GPIO0  - LDR / TEMT6000 (ADC)         components/ldr.yaml (substitution ldr_pin)
GPIO4  - WS2812 LED ring              components/ledring.yaml
GPIO5  - DHT22 data                   components/dht22.yaml (substitution dht22_pin)
GPIO6  - I2C SDA (ENS160, AHT20)      components/sensorcube-base.yaml
GPIO7  - I2C SCL (ENS160, AHT20)      components/sensorcube-base.yaml
GPIO20 - LD2450 UART TX               components/ld2450.yaml
GPIO21 - LD2450 UART RX               components/ld2450.yaml
```

Do not reassign pins without being asked: they reflect the physical PCB.

## Cross-component dependencies

Check these before removing or renaming IDs or packages:

- `led-air-quality.yaml` needs `ens160_eco2` (ens160; a device config can point the colour at another CO2 sensor with the `led_aq_co2_sensor` substitution), `illuminance` (ldr), `led_ring` and its "No WiFi Indicator" effect (ledring), and the `wifi` component.
- `ens160.yaml` is self-contained: compensation uses `id_temperature_sensor` / `id_humidity_sensor` from the AHT20 defined in the same file (not the DHT22).
- `network.yaml` leaves the `esphome` OTA without `password:` on purpose: device configs that load this repo as a package add their own password or encryption, and ESPHome refuses to merge two blocks with different passwords.
- `network.yaml`'s `uptime_timestamp` ("Online since") is updated from the `on_time_sync` of both `time_homeassistant` and `time_sntp`, and computed once per boot.
- `ledring.yaml` needs the root substitution `num_leds`.
- `sensorcube-base.yaml` needs root substitutions `friendly_name`, `log_level`, `logger_baud_rate`.
- `led-air-quality.yaml` also needs `ld2450_presence` (ld2450) and the `ldr_lux_now` global (ldr, latest unsmoothed lux) for night mode.
- `ens160.yaml`'s "Ventilation Needed" uses `ens160_eco2` and the `ventilation_threshold` number from the same file.
- `led-air-quality.yaml` needs the `led_presence_tracker` switch (same file) and the "Presence Tracker" effect; that effect in `ledring.yaml` needs `ld2450_target1_angle`/`ld2450_target2_angle`/`ld2450_target3_angle` (ld2450).
- `comfort.yaml` needs `dht22_temperature`, `dht22_humidity` (dht22) and `ens160_eco2` (ens160).
- `eco2-history.yaml` needs `ens160_eco2` (ens160) and the `web_server` (network); its JS reads `/text_sensor/eCO2 History`, so keep that entity name.
- The radar map in `web/sensorcube.js` reads `/text_sensor/Radar Data` and saves zones by POSTing to the `Zone N X1/Y1/X2/Y2` numbers, `Zone Type` and `Zone Preset` selects, so keep those entity names. Each zone value sends a command to the radar: posting them too fast loses values (tested), hence the 300 ms pause and the check afterwards.
- The dashboard card `dist/sensorcube-radar-card.js` reads the "Radar Data" entity (disabled by default, the user enables it) and finds the other entities of the same device in the HA entity registry by entity id suffix: `number.*zone_N_x1/y1/x2/y2`, `select.*zone_type`, `select.*zone_preset`. HA derives these ids from the ESPHome entity names, so keep those names. Its drawing code is a copy of the radar map in `web/sensorcube.js`: change both together. Both maps show the room as seen when facing the front of the cube (user's choice): cube at the top, Y downwards, negative X on the left (verified live with a person to the left of the cube). It can't be tested by CI; test it in a browser with a mocked `hass` object (headless Edge `--screenshot` works on Windows) and on a real dashboard.
- The "Zone Preset" select in `ld2450.yaml` calls `ld2450_radar->set_radar_zone()`; the radar answers with the new zones and updates the zone numbers itself.
- `ld2450.yaml` and `diagnostics.yaml` don't depend on other components (the radar map JS needs `web_server` from network).

## LED air quality behaviour

`led-air-quality.yaml` runs the `led_aq_update` script every `led_aq_check_interval` (2 s). It works out a state and only calls `led_ring` when the state or brightness changes. That way a manual change from Home Assistant stays until the air quality changes.
- eCO2 unavailable → "Rainbow Spinner" (online) or dim yellow "Pulse" (offline).
- No WiFi but valid eCO2 → air quality colour with the first and last LED blinking yellow ("No WiFi Indicator" effect).
- `< eco2_excellent` (600) blue, `< eco2_good` (800) green, `< eco2_fair` (1000) yellow, `< eco2_poor` (1500) orange, otherwise red. All colours are steady: no pulsing/blinking for bad air (user's choice).
- Brightness = `illuminance / lux_scale_factor * brightness_max + brightness_min`, clamped to `[brightness_min, brightness_max]` (falls back to `brightness_min` if illuminance is unavailable).
- The `led_aq_enabled` switch ("LED Air Quality Indicator", restored, default on) turns the automation off and switches the ring off. After that the ring is fully under manual control.
- eCO2 thresholds and min/max brightness are template `number` entities ("LED Threshold …", "LED Brightness Min/Max", category config, restored); the substitutions are only their initial values. Changing one forces a refresh.
- Night mode ("LED Night Mode" switch, default on): ring off when illuminance < "LED Night Light Level" (back on above it + `led_night_lux_hysteresis`), or when `ld2450_presence` has been off for "LED Off Without Presence" minutes (0 = disabled). The LED ring does not measurably affect the LDR reading (tested).
  - "Light Level" is a moving average (window 15 × 10 s, published every 90 s), so it lags minutes behind a light being switched on; with only that reading the ring stayed off for 1.5–4 minutes after someone walked in and switched the light on. Night mode therefore also reads `ldr_lux_now` (the latest sample, set in the lux conversion filter of `ldr.yaml`): it leaves dark mode when either reading is above the "back on" level, and only goes dark when both are below the threshold (so the ring doesn't flip back while the average catches up).
- On boot `ledring.yaml` shows a blue "Scan" effect; the interval has a `startup_delay` (10 s), and its first run always applies the state. Don't call `led_aq_update` from the switch's `on_turn_on`: that also fires on restore during setup, before `on_boot`.
- Presence tracker ("LED Presence Tracker" switch, default on): for every air quality level while online, the "Presence Tracker" effect shows the air quality colour plus a white light pointing at each LD2450 target (LED = `ledring_front_led` + `ledring_direction` × angle × num_leds / 360, smoothed). The ring's start/end is at the back of the cube, so the front is LED 6. The No WiFi indicator takes priority. Verified live: the light follows the person.
- Note: eCO2 (window 10, send every 5 × 60 s) and DHT22 temperature (send every 5 × 60 s) publish roughly every 5 minutes.

Effect names used in logic (`"Rainbow Spinner"`, `"Pulse"`, `"Scan"`, `"No WiFi Indicator"`, `"Presence Tracker"`, `"None"`) must exist in `ledring.yaml`; keep them in sync when renaming effects.

## Logging & debugging

- Log level comes from the `log_level` substitution (default `INFO`) in `sensorcube.yaml`.
- UART logging is disabled (`logger_baud_rate: "0"`) in the main build; the factory build sets `115200` (needed for `improv_serial`). Use the API/web logs for the main build.
- Useful IDs to watch: `ens160_eco2`, `illuminance`, `dht22_temperature`, `led_ring`.
- `ldr.yaml` logs voltage → lux conversion at `ESP_LOGD` level.
- Since ESPHome 2026.x, sensor state changes are only logged at `VERBOSE`. Build a test firmware with `esphome -s log_level VERBOSE run ...` instead of changing the YAML. **VERBOSE logs print the WiFi password**, so don't share or commit them.

## Live testing on a device

- **Windows:** run ESPHome from PowerShell or cmd, not Git Bash/MSYS. ESP-IDF refuses to build under MSYS (`MSys/Mingw is not supported`).
- The ESP32-C3 uses native USB (VID 303A). Flash with `esphome run sensorcube.factory.yaml --device COMx`. The factory build logs over USB at 115200; the main build doesn't log over USB at all.
- Opening the serial port can reset the C3. Repeated quick resets count towards safe mode (10 boots shorter than 1 minute), so let the device run at least a minute between resets.
- The web server REST API addresses entities **by name**, e.g. `GET http://<ip>/sensor/eCO2`, `GET http://<ip>/light/LED%20ring`. POSTs need a body/Content-Length: `curl -X POST -d '' "http://<ip>/switch/LED%20Air%20Quality%20Indicator/turn_off"`.
- The ENS160 needs a few minutes of warm-up after boot before eCO2/TVOC/AQI have values (the LED shows the rainbow until then).
- Restored states (e.g. switches) are written to flash only every `flash_write_interval` (120 min) or on a clean restart (Restart button). A hard reset or power cut can lose recent changes.

## Adding a new component

1. Create `components/<feature>.yaml` with a header comment and a `substitutions:` block for its tunables.
2. Add the platform configs following the naming, filtering and categorisation conventions above.
3. Add a `packages:` entry in `sensorcube.yaml`.
4. Run `esphome config` (and ideally `esphome compile`) for both `sensorcube.yaml` and `sensorcube.factory.yaml`.
5. Update the component list / GPIO map in `README.md` (Dutch) and in this file.

## Safety

- Keep `safe_mode`, the restart/factory reset buttons and OTA configured; removing them can brick field devices that update via OTA.
- `preferences.flash_write_interval` is intentionally `120min` to limit flash wear; don't lower it without reason.
- Never commit WiFi credentials or API/OTA secrets; provisioning happens via captive portal / improv.
