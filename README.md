> **Sprache / Language:** **🇩🇪 Deutsch** | **[🇬🇧 English](README.en.md)**

# Smarte Kellerentlüftung mit Home Assistant (Taupunkt- / Absolutfeuchte-Prinzip)

Nachbau-Dokumentation und Home-Assistant-Konfiguration für eine automatische, feuchtegeführte **Kellerentlüftung ohne Löten** – inspiriert vom bekannten **Taupunkt-Lüftungsprojekt des Heise *Make:*-Magazins**, umgesetzt mit vorhandenen Smart-Home-Sensoren, einer schaltbaren Steckdose mit Leistungsmessung und einem leisen Rohreinschublüfter in einer rückbaubaren Doppel-Acrylglas-Fensterplatte.

| Gesamtansicht im Kellerfensterrahmen | Detailansicht S&P-Einschublüfter & Klemmung |
| :---: | :---: |
| ![Gesamtansicht Kellerentlüftung im Fensterrahmen](docs/images/kellerfenster-gesamtansicht.jpg) | ![Detailansicht Einschublüfter in Doppel-Acrylglasplatte](docs/images/kellerfenster-luefter-detail.jpg) |

---

## 1. Hintergrund & Bezug zum Heise-*Make:*-Projekt

Wer im Sommer tagsüber das Kellerfenster weit aufreißt, um einen feuchten Keller zu trocknen, erreicht oft das genaue Gegenteil: Warme Sommerluft (z. B. `26 °C` bei `55 %` relativer Luftfeuchtigkeit) enthält rund **`13,4 g/m³` Wasser**. Strömt diese Luft in einen `16 °C` kühlen Keller, kühlt sie ab – ihre relative Luftfeuchtigkeit steigt auf fast `100 %`, das Wasser kondensiert an den kalten Kellerwänden und fördert Schimmelbildung.

Das klassische DIY-Projekt **[Taupunktlüfter von Heise *Make:*](https://github.com/MakeMagazinDE/Taupunktluefter)** (*Make: 1/2022 – „Keller trockenlegen mit dem Taupunkt-Lüftungssystem“*) löst dieses Problem, indem Innen- und Außenluft kontinuierlich gemessen werden und ein Lüfter nur dann läuft, wenn die Außenluft physikalisch trockener ist als die Kellerluft.

### Unterschied dieser Umsetzung zum *Make:*-Bauvorschlag

Während das Originalprojekt auf einem dedizierten Mikrocontroller (Arduino / ESP32) mit kabelgebundenen DHT22-Sensoren, Display und Relaisplatine basiert, verlagert dieses Setup die komplette Steuerungslogik in **Home Assistant**:

- **Kein Löten & keine Spezialplatine:** Vorhandene Temperatur-/Feuchtesensoren im Haus und Garten werden direkt wiederverwendet.
- **Vergleich der absoluten Luftfeuchtigkeit (`g/m³`):** Über die Magnus-Formel berechnet Home Assistant, wie viele Gramm Wasserdampf pro Kubikmeter Luft innen und außen tatsächlich vorhanden sind (`Δ = Keller − Außen`). Im Dashboard sieht man dadurch sofort anschaulich den realen Trocknungseffekt.
- **Hysterese, Mindestlaufzeit, Frostschutz & Failsafe:** Verhindert ständiges Takten des Lüfters, schützt den Keller vor Auskühlung im Winter und schaltet bei einem Sensorausfall sicher ab.
- **Tageslaufzeit-Tracking & Defekt-/Überlasterkennung:** Zählt die täglichen Lüftungsstunden (`history_stats`) und warnt automatisch, falls die Steckdose eingeschaltet ist, der Lüfter aber keinen Strom zieht (`< 2 W`, ausgesteckt/defekt) oder blockiert (`> 35 W`, Notabschaltung).

---

## 2. Wichtige Sicherheitshinweise

> [!CAUTION]
> **Lebensgefahr durch Unterdruck bei Feuerstätten im Keller!**
> Ein Abluftventilator erzeugt im Keller einen Unterdruck. Befindet sich im selben Raum oder im verbundenen Kellerbereich eine **raumluftabhängige Feuerstätte** (z. B. Gastherme, Ölheizung, Pellet-/Holzkessel, Kaminofen oder Warmwasser-Gasboiler), kann der Unterdruck giftige Abgase (**Kohlenmonoxid / CO**) aus dem Schornstein in den Raum zurücksaugen!
> - Betreibe eine Abluftanlage **niemals** ohne Rücksprache mit deinem zuständigen **Bezirksschornsteinfeger**, wenn im Luftverbund eine Feuerstätte vorhanden ist.

> [!WARNING]
> **Arbeiten an 230 V Netzspannung:**
> Rohreinschublüfter werden in der Regel ohne steckerfertige Zuleitung ausgeliefert. Der elektrische Anschluss einer flexiblen Netzleitung (inkl. Zugentlastung) darf nur im spannungsfreien Zustand und fachgerecht erfolgen. Im Zweifel durch eine Elektrofachkraft anschließen lassen!

---

## 3. Verwendete Hardware & mögliche Alternativen

### Mein konkretes Setup

| Komponente | Eingesetztes Modell | Rolle im System |
| :--- | :--- | :--- |
| **Abluftventilator** | **[Soler & Palau (S&P) Rohreinschublüfter](https://www.amazon.de/dp/B01EKRDVWC)** (`SILENTUB`-Serie) | Leiser Axial-Einschublüfter (~12–16 W, *Silent-Block*-Motorlagerung, Schutzklasse II, integrierte Rückstauklappe) |
| **Schaltsteckdose** | **Shelly Plug M Gen3** | Schaltet die 230-V-Versorgung des Lüfters und misst die Live-Leistungsaufnahme (`W`) |
| **Kellersensor (Innen)** | **Shelly H&T Gen3** | Misst Temperatur (`°C`) und relative Luftfeuchtigkeit (`%`) im Keller über lokales WLAN |
| **Außensensor** | **Netatmo Wetterstation (Außenmodul)** | Misst Außentemperatur und Außenluftfeuchtigkeit (lokal über `HomeKit Controller` eingebunden) |
| **Fenstereinsatz (DIY)** | 2× Acrylglasplatte, Silikon, Fenstergummidichtung, Holzreste | Rückbaubarer Einsatz anstelle des ausgehängten Kellerfensterflügels |

### Alternative Sensor- und Aktor-Quellen

Die Home-Assistant-Konfiguration ist **vollständig unabhängig vom Hersteller**. Jede Entität, die Temperatur in `°C` und relative Luftfeuchtigkeit in `%` liefert, kann genutzt werden:

- **Alternative Sensoren:**
  - **Zigbee** (z. B. Aqara, Sonoff `SNZB-02D` / `SNZB-02P`, Tuya) über *ZHA* oder *Zigbee2MQTT*
  - **Bluetooth / BTHome** (z. B. Shelly BLU H&T, Xiaomi `LYWSD03MMC` via ESPHome Bluetooth Proxy)
  - **Matter / Thread** Klimasensoren
  - **ESPHome-Eigenbau** mit `SHT31` / `SHT4x` oder `BME280`
  - *Hinweis zu Wetter-Integrationen (DWD, Met.no):* Grundsätzlich als Außen-Fallback nutzbar, ein **echter, beschatteter lokaler Außensensor** am Haus ist für die Feuchteberechnung aber deutlich genauer als regionale Vorhersagewerte.
- **Alternative Schaltaktoren:** Jede smarte Steckdose oder jedes Relais (z. B. Shelly Plug S / Shelly 1PM, Zigbee-Steckdose, Matter-Plug, FRITZ!DECT 200/210). Mit Leistungsmessung (`W`) steht zusätzlich die automatische Defekt- und Überlasterkennung zur Verfügung.

---

## 4. Mechanischer Einbau im Kellerfenster

> [!IMPORTANT]
> **Individuelle Anpassung erforderlich:**
> Jedes Kellerfenster unterscheidet sich bei Rahmenprofil, Laibungstiefe, Lichtschacht, Witterungs-, Einbruch- und Nagetierschutz. Die hier gezeigte Befestigung dient als Praxisbeispiel und **muss von jedem individuell an die eigene bauliche Umgebung angepasst werden**.

### Aufbau meiner Fensterplatte

1. **Kellerfenster rückbaubar aushängen:** Der vorhandene Fensterflügel wurde komplett ausgebaut und eingelagert. Der bestehende Fensterrahmen bleibt unbeschädigt, sodass der Originalzustand jederzeit wiederhergestellt werden kann.
2. **Doppelte Acrylglasplatte:** Statt einer einzelnen dünnen Scheibe besteht die Trägerplatte aus **zwei mit Silikon verklebten Acrylglasplatten**. Das erhöht die mechanische Steifigkeit rund um den Lüfterausschnitt deutlich und reduziert im Winter die Kondenswasserbildung an der Scheibeninnenseite.
3. **Ausschnitt & Montage des Lüfters:**
   - Kreisrunder Ausschnitt passend zum Stutzendurchmesser des S&P-Einschublüfters *(Tipp: Acrylglas ohne Schlag und mit moderater Drehzahl sägen/fräsen, damit es nicht reißt)*.
   - Einbaurichtung auf **Abluft (von innen nach außen blasend)** achten, sodass die rückseitige **Rückstauklappe** des Lüfters im ausgeschalteten Zustand schließt und kalte Zugluft verhindert.
   - Fuge zwischen Lüftergehäuse und Acrylglas sauber mit Silikon abdichten (entkoppelt zugleich leichte Vibrationen).
4. **Abdichtung & Klemmbefestigung im Rahmen:**
   - Umlaufend wurde eine **einfache Fenstergummidichtung aus dem Baumarkt** aufgeklebt, damit keine Nebenluft am Plattenrand vorbeiströmt (Luftkurzschluss).
   - Die Platte wird mit **vier zurechtgesägten Holzresten** (oben, unten, links, rechts) flächig gegen den Rahmen und die Dichtung gepresst.
   - Außenseitig schützt das vorhandene Lichtschacht-/Schutzgitter vor Laub und Tieren *(bei offenen Fassadenfenstern empfiehlt sich zusätzlich ein wetterfestes Außengitter mit Insektenschutz)*.

---

## 5. Luftausgleich (Nachströmung) & geplante Erweiterung

### Warum eine Nachströmöffnung zwingend nötig ist

Ein Axial-Einschublüfter kann feuchte Kellerluft nur dann nach außen befördern, wenn an anderer Stelle trockene Außenluft nachströmen kann (**Druck- und Luftausgleich**). Ohne Zuluftöffnung arbeitet der Lüfter lediglich gegen Unterdruck im geschlossenen Raum und der reale Luftwechsel bricht ein.

Optimal liegt die Nachströmöffnung **nicht direkt neben dem Abluftfenster**, sondern in einem **angrenzenden Nebenraum** (bei geöffneter oder unterschnittener Verbindungstür). Dadurch entsteht eine echte **Querlüftung**, die den gesamten Kellerbereich durchspült.

- **Aktuelle Lösung:** Im Nebenraum ist ein Kellerfenster **ganz leicht geöffnet (Spaltlüftung)**, sodass bei aktivem Lüfter trockene Außenluft durch den Nebenraum in den Hauptkeller nachströmen kann.

### Roadmap / Geplante Projekterweiterung: Motorisiertes Zuluftfenster

Bei dauerhaft leicht geöffnetem Nebenraumfenster kann im Hochsommer (bei Wind) oder im tiefen Winter auch während der Standby-Phasen langsam Luft einströmen. Als nächste Ausbaustufe ist daher geplant:

- Montage eines **elektrischen Fenster-Stellmotors (Ketten-/Spindelantrieb)** am Kellerfenster im Nebenraum.
- Erweiterung der Home-Assistant-Automation:
  1. Bei Einschaltbedarf zuerst **Stellmotor auffahren** -> kurze Wartezeit (~15–30 s) -> **Abluftventilator einschalten**.
  2. Nach Ende des Lüftungszyklus **Abluftventilator ausschalten** -> **Stellmotor dicht schließen**.
- Optional zusätzlich: Verknüpfung mit einem **Fensterkontaktschalter** als Rückmeldung, dass der Luftweg tatsächlich frei ist.

---

## 6. Home-Assistant-Konfiguration

```text
ha-taupunkt-kellerlueftung/
├── README.md                                          # Deutsche Dokumentation
├── README.en.md                                       # Englische Dokumentation
├── LICENSE
├── docs/
│   └── images/
│       ├── kellerfenster-gesamtansicht.jpg
│       └── kellerfenster-luefter-detail.jpg
└── homeassistant/
    ├── automations/
    │   ├── keller_entlueftung_absolutfeuchte.yaml     # Hauptsteuerung (Hysterese & Failsafe)
    │   └── keller_entlueftung_defekterkennung.yaml    # Leerlauf- (< 2 W) & Überlastschutz (> 35 W)
    ├── dashboards/
    │   ├── keller_standard_cards.yaml                 # Standard-Karten ohne HACS-Plugins
    │   ├── keller_status_button_card.yaml             # Kompakte Status-Kachel (Deutsch)
    │   └── keller_status_button_card_en.yaml          # Kompakte Status-Kachel (Englisch)
    └── helpers/
        ├── history_stats.yaml                         # Tageslaufzeit-Zähler (Stunden heute)
        └── template_sensors.yaml                      # 3 Magnus-Sensoren (g/m³)
```

> [!TIP]
> Erstelle vor Konfigurationsänderungen in Home Assistant immer zuerst ein manuelles Backup unter **Einstellungen → System → Backups**.

### 6.1 Entitäts-Zuordnung (Platzhalter anpassen)

| Platzhalter-Entity-ID | Beschreibung | Beispiel-Hardware / Quelle |
| :--- | :--- | :--- |
| `switch.keller_entlueftung` | Schaltsteckdose / Relais des Abluftventilators | Shelly Plug M Gen3 |
| `sensor.keller_entlueftung_leistung` | *(Optional)* Aktuelle Leistungsaufnahme in `W` | Shelly Plug M Gen3 |
| `sensor.keller_entlueftung_laufzeit_heute` | Tägliche Einschaltdauer in Stunden (`h`) | Helfer *Verlaufsstatistik* (`history_stats`) |
| `sensor.keller_temperatur` | Kellertemperatur in `°C` | Shelly H&T Gen3 |
| `sensor.keller_luftfeuchtigkeit` | Relative Luftfeuchtigkeit im Keller in `%` | Shelly H&T Gen3 |
| `sensor.aussen_temperatur` | Außentemperatur in `°C` | Netatmo Außenmodul |
| `sensor.aussen_luftfeuchtigkeit` | Relative Außenluftfeuchtigkeit in `%` | Netatmo Außenmodul |
| `sensor.aussen_absolute_luftfeuchtigkeit` | Berechnete absolute Feuchte Außen (`g/m³`) | Template-Helfer 1 |
| `sensor.keller_absolute_luftfeuchtigkeit` | Berechnete absolute Feuchte Keller (`g/m³`) | Template-Helfer 2 |
| `sensor.keller_feuchtigkeitsdifferenz_absolut` | Differenz `Keller − Außen` (`g/m³`) | Template-Helfer 3 |
| `notify.mobile_app_smartphone` | *(Optional)* Push-Ziel für Störungsmeldungen | Home Assistant Companion App |

### 6.2 Schritt 1: Drei Template-Sensoren (`g/m³`) anlegen

Lege die drei Sensoren aus [`homeassistant/helpers/template_sensors.yaml`](homeassistant/helpers/template_sensors.yaml) entweder in `configuration.yaml` oder empfohlen direkt über die UI unter **Einstellungen → Geräte & Dienste → Helfer → Helfer erstellen → Template → Sensor** an:

1. **`Außen Absolute Luftfeuchtigkeit`** (`Einheit: g/m³`, `Zustandsklasse: Messwert`):
   ```jinja2
   {% set T = states('sensor.aussen_temperatur') | float(0) %}
   {% set RH = states('sensor.aussen_luftfeuchtigkeit') | float(0) %}
   {% set sVP = 6.1078 * (10 ** ((7.5 * T) / (237.3 + T))) %}
   {% set VP = sVP * (RH / 100) %}
   {{ ((216.7 * VP) / (273.15 + T)) | round(2) }}
   ```
2. **`Keller Absolute Luftfeuchtigkeit`** (`Einheit: g/m³`, `Zustandsklasse: Messwert`):
   ```jinja2
   {% set T = states('sensor.keller_temperatur') | float(0) %}
   {% set RH = states('sensor.keller_luftfeuchtigkeit') | float(0) %}
   {% set sVP = 6.1078 * (10 ** ((7.5 * T) / (237.3 + T))) %}
   {% set VP = sVP * (RH / 100) %}
   {{ ((216.7 * VP) / (273.15 + T)) | round(2) }}
   ```
3. **`Keller Feuchtigkeitsdifferenz Absolut`** (`Einheit: g/m³`, `Zustandsklasse: Messwert`):
   ```jinja2
   {% if has_value('sensor.keller_absolute_luftfeuchtigkeit')
      and has_value('sensor.aussen_absolute_luftfeuchtigkeit') %}
     {{ (states('sensor.keller_absolute_luftfeuchtigkeit') | float
         - states('sensor.aussen_absolute_luftfeuchtigkeit') | float) | round(2) }}
   {% else %}
     unavailable
   {% endif %}
   ```

### 6.3 Schritt 2: Tageslaufzeit-Zähler (`history_stats`) anlegen

Lege unter **Einstellungen → Geräte & Dienste → Helfer → Helfer erstellen → Verlaufsstatistik (`History Stats`)** in drei Schritten den Laufzeitzähler an (oder nutze [`homeassistant/helpers/history_stats.yaml`](homeassistant/helpers/history_stats.yaml)):

1. **Name:** `Keller Entlüftung Laufzeit heute` | **Entität:** `switch.keller_entlueftung` | **Typ:** `Zeit` (`time`)
2. **Zustand:** `An` (`on`)
3. **Start:** `{{ today_at() }}` | **Ende:** `{{ now() }}` | **Zustandsklasse:** `Messwert` (`measurement`)

### 6.4 Schritt 3: Hauptautomation & Defekterkennung einrichten

Öffne jeweils **Einstellungen → Automationen & Szenen → Automation erstellen → `⋮` → Als YAML bearbeiten**:

1. **Hauptsteuerung ([`keller_entlueftung_absolutfeuchte.yaml`](homeassistant/automations/keller_entlueftung_absolutfeuchte.yaml)):**

   | Kriterium | Einschalten (`alle` erfüllt) | Ausschalten (`mind. eines` nach 15 min Laufzeit) | Zweck |
   | :--- | :--- | :--- | :--- |
   | **Feuchtedifferenz (`Δ`)** | `> +1,5 g/m³` | `< +0,5 g/m³` | `1,0 g/m³` Hysterese für echten Trocknungseffekt ohne Takten |
   | **Relative Kellerfeuchte** | `> 60 %` | `< 55 %` | `5 %` Hysterese – trocknet den Keller nicht unnötig weiter herunter |
   | **Außentemperatur** | `> 3,0 °C` | `< 2,0 °C` | Frostschutz gegen Auskühlung von Keller und Wasserleitungen |
   | **Mindestlaufzeit** | – | `> 900 s` (`15 min`) | Schont Schaltrelais und Lüftermotor bei schwankenden Messwerten |
   | **Sensor-Failsafe** | – | Sensor `unavailable` / `unknown` | Verhindert unkontrollierten Dauerlauf bei Sensorausfall |

2. **Defekt- und Überlasterkennung ([`keller_entlueftung_defekterkennung.yaml`](homeassistant/automations/keller_entlueftung_defekterkennung.yaml)):**
   - **Unterlast (`< 2 W` für 2 Min. bei `switch == on`):** Erkennt abgestecktes Netzkabel, Kabelbruch oder ausgelösten Thermoschutz und sendet einmalig eine Push- & HA-Warnung *(lässt die Steckdose bewusst eingeschaltet, damit die 5-Minuten-Hauptautomation keine Endlos-Benachrichtigungsschleife auslöst)*.
   - **Überlast (`> 35 W` für 30 Sek.):** Schaltet bei blockiertem Rotor oder Kurzschluss sofort stromlos und alarmiert.
   - **Auto-Entwarnung (`> 5 W` für 15 Sek.):** Schließt die persistente Störungsmeldung in Home Assistant automatisch, sobald der Lüfter wieder normal läuft.

### 6.5 Schritt 4: Dashboard-Karten hinzufügen

Unter [`homeassistant/dashboards/`](homeassistant/dashboards/) stehen zwei Varianten bereit:

1. **Status-Kachel mit Live-Ursachenanalyse** ([Deutsch](homeassistant/dashboards/keller_status_button_card.yaml) / [Englisch](homeassistant/dashboards/keller_status_button_card_en.yaml), mit HACS [`custom:button-card`](https://github.com/custom-cards/button-card)): Zeigt Farbcodierung (`LÜFTER AN`, `STANDBY` oder rot `⚠️ STÖRUNG` bei `< 2 W`), Live-Wattzahl, Temperatur, relative & absolute Feuchte, Differenz `Δ g/m³`, **heutige Laufzeit** sowie den exakten Grund für den aktuellen Schaltzustand.
2. **Standard-Karten ohne Custom-Plugins** ([`keller_standard_cards.yaml`](homeassistant/dashboards/keller_standard_cards.yaml)): `entities`-Karte inkl. Tageslaufzeit kombiniert mit einem 24-Stunden-Verlaufsdiagramm (`history-graph`).

---

## 7. Lizenz & Danksagung

- Inspiriert vom Projekt **[Taupunktlüfter](https://github.com/MakeMagazinDE/Taupunktluefter)** der Heise *Make:*-Redaktion (*Make: 1/2022*).
- Veröffentlicht unter der [MIT-Lizenz](LICENSE). Nachbau und Betrieb erfolgen auf eigene Gefahr.
