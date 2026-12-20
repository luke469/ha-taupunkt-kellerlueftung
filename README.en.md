> **Language / Sprache:** **[🇩🇪 Deutsch](README.md)** | **🇬🇧 English**

# Smart Basement Ventilation with Home Assistant (Dew-Point / Absolute Humidity Principle)

Build guide and Home Assistant configuration for automatic, humidity-controlled **basement ventilation without soldering** — inspired by the well-known **dew-point ventilation project from Heise *Make:* magazine**, implemented using existing smart-home climate sensors, a power-metering smart plug, and a quiet inline duct fan mounted in a reversible double-pane acrylic window insert.

| Full View Inside Basement Window Frame | Close-Up of S&P Inline Fan & Clamping Blocks |
| :---: | :---: |
| ![Full view of basement window ventilation insert](docs/images/kellerfenster-gesamtansicht.jpg) | ![Close-up of S&P inline duct fan in double acrylic panel](docs/images/kellerfenster-luefter-detail.jpg) |

---

## 1. Background & Reference to the Heise *Make:* Project

Opening basement windows wide on warm summer days to dry out a damp cellar often achieves the exact opposite: Warm summer air (e.g., `26 °C` at `55 %` relative humidity) carries roughly **`13.4 g/m³` of water vapor**. When that air flows into a cool `16 °C` basement, it cools down — its relative humidity spikes toward `100 %`, moisture condenses on the cold masonry walls, and mold growth accelerates.

The classic DIY project **[Taupunktlüfter by Heise *Make:*](https://github.com/MakeMagazinDE/Taupunktluefter)** (*Make: 1/2022 — "Keller trockenlegen mit dem Taupunkt-Lüftungssystem"*) solves this by continuously comparing indoor and outdoor air and running an exhaust fan *only* when outdoor air is physically drier than basement air.

### How This Setup Differs from the Original *Make:* Hardware Build

Whereas the original *Make:* article builds a standalone Arduino / ESP32 controller box with wired DHT22 sensors, an LCD display, and a relay board, this project moves all control logic into **Home Assistant**:

- **Zero soldering & no custom PCB:** Reuses climate sensors and smart plugs already integrated into Home Assistant.
- **Direct comparison of absolute humidity (`g/m³`):** Using the Magnus approximation, Home Assistant calculates the actual water vapor mass in grams per cubic meter indoors and outdoors (`Δ = Basement − Outdoor`), making the real drying potential immediately visible on your dashboard.
- **Hysteresis, minimum runtime, frost protection & sensor fail-safe:** Prevents relay/motor short-cycling, protects pipes and walls from freezing in winter, and safely powers down if any sensor goes offline.
- **Daily runtime counter & fan fault / overload detection:** Tracks daily ventilation hours (`history_stats`) and alerts you if the smart plug is switched on while the fan draws no power (`< 2 W`, unplugged/faulty) or stalls (`> 35 W`, emergency shutoff).

---

## 2. Critical Safety Warnings

> [!CAUTION]
> **Carbon Monoxide (`CO`) Hazard with Combustion Appliances!**
> An exhaust fan creates **negative pressure** inside the basement. If the same room or any air-connected basement area contains an **open-flue / room-air-dependent combustion appliance** (gas boiler, oil furnace, pellet/wood stove, fireplace, or gas water heater), negative pressure can pull lethal flue gases (**carbon monoxide / `CO`**) back down the chimney into the house!
> - **Never** operate an exhaust fan in an air zone shared with a combustion appliance without prior approval from a certified **chimney sweep / HVAC inspector** (*Bezirksschornsteinfeger*).

> [!WARNING]
> **230 V Mains Voltage Warning:**
> Inline duct fans are typically sold without a pre-wired mains plug. Connecting a flexible mains cord (including proper strain relief) must only be performed with mains power disconnected and in compliance with local electrical codes. When in doubt, have a qualified electrician wire the fan!

---

## 3. Hardware Used & Supported Alternatives

### My Reference Hardware Setup

| Component | Model Used | Role in the System |
| :--- | :--- | :--- |
| **Exhaust Fan** | **[Soler & Palau (S&P) Inline Duct Fan](https://www.amazon.de/dp/B01EKRDVWC)** (`SILENTUB` series) | Quiet axial duct-insert fan (~12–16 W, elastic *Silent-Block* motor mounts, Class II double-insulated, built-in backdraft shutter) |
| **Smart Plug** | **Shelly Plug M Gen3** | Switches 230 V mains power to the fan and reports live power draw (`W`) |
| **Basement Sensor (Indoor)** | **Shelly H&T Gen3** | Measures basement temperature (`°C`) and relative humidity (`%`) over local Wi-Fi |
| **Outdoor Sensor** | **Netatmo Weather Station (Outdoor Module)** | Measures outdoor temperature and relative humidity (integrated locally via `HomeKit Controller`) |
| **Window Insert (DIY)** | 2× acrylic glass sheets, silicone, rubber window seal, scrap wood blocks | Reversible custom insert replacing the unhinged basement window sash |

### Alternative Sensor & Actuator Sources

The Home Assistant configuration is **completely vendor-agnostic**. Any entity reporting temperature in `°C` and relative humidity in `%` works out of the box:

- **Alternative Climate Sensors:**
  - **Zigbee** (e.g., Aqara, Sonoff `SNZB-02D` / `SNZB-02P`, Tuya) via *ZHA* or *Zigbee2MQTT*
  - **Bluetooth / BTHome** (e.g., Shelly BLU H&T, Xiaomi `LYWSD03MMC` via ESPHome Bluetooth Proxy)
  - **Matter / Thread** temperature & humidity sensors
  - **DIY ESPHome nodes** with `SHT31` / `SHT4x` or `BME280` sensors
  - *Note on weather forecast integrations (Met.no, DWD, OpenWeatherMap):* Usable as an outdoor fallback, though a **real, shaded local outdoor sensor** mounted on your building is far more accurate for dew-point / absolute-humidity math than regional forecast data.
- **Alternative Smart Plugs / Relays:** Any switched outlet or relay (`Shelly Plug S`, `Shelly 1PM`, Zigbee plug, Matter plug, FRITZ!DECT 200/210). If your plug includes power metering (`W`), you also gain automatic no-load and overload fault detection.

---

## 4. Mechanical Basement Window Installation

> [!IMPORTANT]
> **Adapt to Your Local Environment:**
> Every basement window differs in frame geometry, reveal depth, light-well design, weather exposure, burglary resistance, and pest protection. The mounting method shown here is a practical example from my basement and **must be adapted individually to your own building environment**.

### How My Window Panel Is Built

1. **Reversible Window Sash Removal:** The original basement window sash was unhinged and stored intact. No holes were drilled into masonry or critical frame seals, so the original window can be reinstalled at any time.
2. **Double-Layer Acrylic Glass Panel:** Instead of a single thin sheet, the insert is made from **two acrylic glass sheets bonded together with silicone**. This significantly increases structural stiffness around the circular fan cutout and reduces winter condensation on the indoor surface compared to a single thin pane.
3. **Fan Cutout & Mounting:**
   - Circular cutout sized to the S&P inline fan collar *(tip: cut or rout acrylic glass without hammer action and at moderate RPM to prevent cracking)*.
   - Installed in **exhaust orientation (blowing indoor air outdoors)** so the fan's integrated **backdraft shutter** closes automatically when off, blocking cold winter drafts.
   - Joint between fan housing and acrylic panel sealed cleanly with silicone (which also damps residual vibration).
4. **Perimeter Sealing & Wooden Clamping Blocks:**
   - A **standard hardware-store rubber window gasket** runs around the panel perimeter to prevent air short-circuits around the edges.
   - The panel is pressed firmly against the window frame and rubber seal using **four scrap-wood clamping blocks** (top, bottom, left, right).
   - Outside the panel, the existing light-well grate protects against leaves and rodents *(for exposed facade windows, add an exterior weather louver with an insect screen)*.

---

## 5. Make-Up Air (Cross-Ventilation) & Planned Upgrade

### Why Make-Up Air Is Essential

An axial inline fan can only exhaust humid air if dry outdoor air is able to enter elsewhere (**pressure & airflow balance**). In a tightly sealed basement without an intake opening, the fan simply works against static negative pressure and actual air exchange drops dramatically.

Ideally, the make-up air opening is placed **in an adjacent basement room** (with an open or undercut connecting door) rather than right next to the exhaust fan. This creates true **cross-ventilation** that flushes the entire basement zone instead of short-circuiting locally.

- **Current Setup:** A basement window in the **adjacent room** is left **slightly cracked open**, allowing dry outdoor air to flow smoothly across the rooms whenever the exhaust fan turns on.

### Roadmap / Planned Upgrade: Motorized Intake Window Actuator

Leaving the intake window permanently cracked open can still allow minor passive air exchange during windy summer afternoons or freezing winter nights while the fan is in standby. Planned next step:

- Install an **electric window chain/spindle actuator** on the adjacent room's basement window.
- Extend the Home Assistant automation sequence:
  1. On drying demand: **Open intake window actuator** -> wait ~15–30 s -> **turn on exhaust fan**.
  2. When drying completes: **Turn off exhaust fan** -> **close intake window tightly**.
- Optional addition: Pair with a **window contact sensor** to verify that the make-up air path is physically open before running the fan.

---

## 6. Home Assistant Configuration

```text
ha-taupunkt-kellerlueftung/
├── README.md                                          # German documentation
├── README.en.md                                       # English documentation
├── LICENSE
├── docs/
│   └── images/
│       ├── kellerfenster-gesamtansicht.jpg
│       └── kellerfenster-luefter-detail.jpg
└── homeassistant/
    ├── automations/
    │   ├── keller_entlueftung_absolutfeuchte.yaml     # Main control (hysteresis & fail-safe)
    │   └── keller_entlueftung_defekterkennung.yaml    # No-load (< 2 W) & overload (> 35 W) guard
    ├── dashboards/
    │   ├── keller_standard_cards.yaml                 # 100 % core cards (no HACS plugins needed)
    │   ├── keller_status_button_card.yaml             # Compact status card (German)
    │   └── keller_status_button_card_en.yaml          # Compact status card (English)
    └── helpers/
        ├── history_stats.yaml                         # Daily runtime counter (hours today)
        └── template_sensors.yaml                      # 3 Magnus sensors (g/m³)
```

> [!TIP]
> Always create a manual Home Assistant backup first under **Settings → System → Backups** before applying configuration changes.

### 6.1 Entity Mapping Reference

Replace these generic placeholder entity IDs in the YAML files with your own Home Assistant entities:

| Placeholder Entity ID | Description | Example Hardware / Source |
| :--- | :--- | :--- |
| `switch.keller_entlueftung` | Smart plug / relay switching the exhaust fan | Shelly Plug M Gen3 |
| `sensor.keller_entlueftung_leistung` | *(Optional)* Live power draw in `W` | Shelly Plug M Gen3 |
| `sensor.keller_entlueftung_laufzeit_heute` | Daily fan runtime in hours (`h`) | `History Stats` helper |
| `sensor.keller_temperatur` | Basement temperature in `°C` | Shelly H&T Gen3 |
| `sensor.keller_luftfeuchtigkeit` | Basement relative humidity in `%` | Shelly H&T Gen3 |
| `sensor.aussen_temperatur` | Outdoor temperature in `°C` | Netatmo Outdoor Module |
| `sensor.aussen_luftfeuchtigkeit` | Outdoor relative humidity in `%` | Netatmo Outdoor Module |
| `sensor.aussen_absolute_luftfeuchtigkeit` | Calculated outdoor absolute humidity (`g/m³`) | Template Helper 1 |
| `sensor.keller_absolute_luftfeuchtigkeit` | Calculated basement absolute humidity (`g/m³`) | Template Helper 2 |
| `sensor.keller_feuchtigkeitsdifferenz_absolut` | Humidity delta `Basement − Outdoor` (`g/m³`) | Template Helper 3 |
| `notify.mobile_app_smartphone` | *(Optional)* Mobile push target for fault alerts | Home Assistant Companion App |

### 6.2 Step 1: Create the Three Absolute Humidity Template Sensors (`g/m³`)

Add the three sensors from [`homeassistant/helpers/template_sensors.yaml`](homeassistant/helpers/template_sensors.yaml) to `configuration.yaml`, or (recommended) create them in the UI under **Settings → Devices & Services → Helpers → Create Helper → Template → Sensor**:

1. **`Außen Absolute Luftfeuchtigkeit`** (`Unit: g/m³`, `State class: Measurement`):
   ```jinja2
   {% set T = states('sensor.aussen_temperatur') | float(0) %}
   {% set RH = states('sensor.aussen_luftfeuchtigkeit') | float(0) %}
   {% set sVP = 6.1078 * (10 ** ((7.5 * T) / (237.3 + T))) %}
   {% set VP = sVP * (RH / 100) %}
   {{ ((216.7 * VP) / (273.15 + T)) | round(2) }}
   ```
2. **`Keller Absolute Luftfeuchtigkeit`** (`Unit: g/m³`, `State class: Measurement`):
   ```jinja2
   {% set T = states('sensor.keller_temperatur') | float(0) %}
   {% set RH = states('sensor.keller_luftfeuchtigkeit') | float(0) %}
   {% set sVP = 6.1078 * (10 ** ((7.5 * T) / (237.3 + T))) %}
   {% set VP = sVP * (RH / 100) %}
   {{ ((216.7 * VP) / (273.15 + T)) | round(2) }}
   ```
3. **`Keller Feuchtigkeitsdifferenz Absolut`** (`Unit: g/m³`, `State class: Measurement`):
   ```jinja2
   {% if has_value('sensor.keller_absolute_luftfeuchtigkeit')
      and has_value('sensor.aussen_absolute_luftfeuchtigkeit') %}
     {{ (states('sensor.keller_absolute_luftfeuchtigkeit') | float
         - states('sensor.aussen_absolute_luftfeuchtigkeit') | float) | round(2) }}
   {% else %}
     unavailable
   {% endif %}
   ```

### 6.3 Step 2: Create the Daily Runtime Counter (`history_stats`)

Go to **Settings → Devices & Services → Helpers → Create Helper → History Stats** and fill out the 3-step wizard (or use [`homeassistant/helpers/history_stats.yaml`](homeassistant/helpers/history_stats.yaml)):

1. **Name:** `Keller Entlüftung Laufzeit heute` | **Entity:** `switch.keller_entlueftung` | **Type:** `Time` (`time`)
2. **State:** `On` (`on`)
3. **Start:** `{{ today_at() }}` | **End:** `{{ now() }}` | **State class:** `Measurement` (`measurement`)

### 6.4 Step 3: Set Up the Automations

Open **Settings → Automations & Scenes → Create Automation → `⋮` → Edit in YAML**:

1. **Main Dew-Point / Absolute-Humidity Control ([`keller_entlueftung_absolutfeuchte.yaml`](homeassistant/automations/keller_entlueftung_absolutfeuchte.yaml)):**

   | Criterion | Turn ON (`all` required) | Turn OFF (`any` after 15 min runtime) | Purpose |
   | :--- | :--- | :--- | :--- |
   | **Humidity Delta (`Δ`)** | `> +1.5 g/m³` | `< +0.5 g/m³` | `1.0 g/m³` hysteresis ensures genuine drying without cycling |
   | **Basement Relative Humidity** | `> 60 %` | `< 55 %` | `5 %` hysteresis avoids over-drying an already healthy basement |
   | **Outdoor Temperature** | `> 3.0 °C` | `< 2.0 °C` | Frost protection for masonry and water pipes |
   | **Minimum Runtime** | – | `> 900 s` (`15 min`) | Protects smart-plug relay and fan motor |
   | **Sensor Fail-Safe** | – | Sensor `unavailable` / `unknown` | Prevents unattended continuous run if a sensor drops offline |

2. **Fan Fault & Overload Detection ([`keller_entlueftung_defekterkennung.yaml`](homeassistant/automations/keller_entlueftung_defekterkennung.yaml)):**
   - **No-Load (`< 2 W` for 2 min while `switch == on`):** Detects an unplugged cord, broken wire, or tripped thermal fuse and sends a single push + persistent HA alert *(deliberately leaves the switch ON so the 5-minute main automation does not enter an endless on/off notification loop)*.
   - **Overload (`> 35 W` for 30 s):** Immediately cuts power and sends an emergency alert if the motor stalls or shorts.
   - **Auto-Recovery (`> 5 W` for 15 s):** Automatically dismisses the persistent Home Assistant fault notification once normal fan draw resumes.

### 6.5 Step 4: Add Dashboard Cards

Choose either option under [`homeassistant/dashboards/`](homeassistant/dashboards/):

1. **Compact Status Card with Root-Cause Analysis** ([English](homeassistant/dashboards/keller_status_button_card_en.yaml) / [German](homeassistant/dashboards/keller_status_button_card.yaml), requires HACS [`custom:button-card`](https://github.com/custom-cards/button-card)): Color-coded status badge (`FAN ON`, `STANDBY`, or red `⚠️ FAULT` when `< 2 W`), live wattage, temperature, relative & absolute humidity, delta `Δ g/m³`, **today's runtime**, and a plain-text explanation of why the fan is currently active or paused.
2. **Built-In Core Cards Only** ([`keller_standard_cards.yaml`](homeassistant/dashboards/keller_standard_cards.yaml)): Standard `entities` card (including daily runtime) paired with a 24-hour `history-graph` comparing basement and outdoor absolute humidity.

---

## 7. License & Credits

- Inspired by the **[Taupunktlüfter](https://github.com/MakeMagazinDE/Taupunktluefter)** project published by Heise *Make:* (*Make: 1/2022*).
- Released under the [MIT License](LICENSE). Build and operate at your own risk.
