# EEBUS Bridge → Home Assistant

[![HACS Custom](https://img.shields.io/badge/HACS-Custom-41BDF5.svg?style=for-the-badge)](https://github.com/hacs/integration) [![GitHub Release](https://img.shields.io/github/v/release/volschin/eebus-ha-bridge?style=for-the-badge)](https://github.com/volschin/eebus-ha-bridge/releases) [![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE) [![Quality Scale](https://img.shields.io/badge/Quality%20Scale-Platinum-E5E4E2?style=for-the-badge)](https://www.home-assistant.io/docs/quality_scale/)

[![Go Coverage](docs/badges/go-coverage.svg)](eebus-bridge/docs/go-test-coverage.md) [![Tests](https://img.shields.io/github/actions/workflow/status/volschin/eebus-ha-bridge/ci.yml?branch=main&style=for-the-badge&label=Tests)](https://github.com/volschin/eebus-ha-bridge/actions/workflows/ci.yml) [![HACS Validation](https://img.shields.io/github/actions/workflow/status/volschin/eebus-ha-bridge/hacs.yml?branch=main&style=for-the-badge&label=HACS)](https://github.com/volschin/eebus-ha-bridge/actions/workflows/hacs.yml) [![Hassfest](https://img.shields.io/github/actions/workflow/status/volschin/eebus-ha-bridge/hassfest.yml?branch=main&style=for-the-badge&label=Hassfest)](https://github.com/volschin/eebus-ha-bridge/actions/workflows/hassfest.yml)

Lokale Integration von EEBUS-faehigen Waermepumpen in Home Assistant ueber das **EEBUS-Protokoll** (SHIP + SPINE) -- ohne Cloud, ohne mypyllant-Abhaengigkeit fuer Lastmanagement.

## Features

- **Leistungsbegrenzung (LPC)** -- Paragraph-14a-konforme Laststeuerung via EEBUS
- **Leistungsmessung** -- Elektrische Verbrauchsdaten der Waermepumpe in Echtzeit
- **Discovery & Pairing** -- mDNS-Erkennung und SKI-basiertes Pairing ueber den HA Config Flow
- **Heartbeat-Ueberwachung** -- Sicherheitsrelevanter EEBUS-Heartbeat mit Failsafe-Fallback
- **Warmwasser-Entitaet** -- Home-Assistant-`water_heater` mit Ist- und
  Solltemperatur, dynamischen Min/Max/Schritt-Grenzen und Betriebsart
- **Warmwasser-Isttemperatur** -- Lokales Push-Monitoring ueber den EEBUS
  `monitoringOfDhwTemperature`-Use-Case
- **Warmwasser-Boost und Betriebsart** -- Lokales Aktivieren der Einmalladung
  und Auswahl der vom Geraet angebotenen DHW-Betriebsarten
- **Raumheizung** -- Home-Assistant-`climate` mit Ist-/Solltemperatur,
  dynamischen Geraetegrenzen und den angebotenen Modi `auto`/`on`/`off`
- **Geraete-Betriebszustand** -- Read-only Diagnose des standardisierten EEBUS
  `DeviceDiagnosis.operatingState`, inklusive unbekannter zukuenftiger Werte
- **Energy Dashboard** -- Volle Integration mit dem HA Energy Dashboard
- **Erweiterbar** -- Architektur vorbereitet fuer zukuenftige EEBUS-HVAC-Use-Cases

## Architektur

```
Home Assistant                    eebus-bridge (Go)         Vaillant VR940f
+----------------+    gRPC    +------------------+   SHIP   +--------------+
| eebus custom   |<---------->| gRPC Server      |<-------->| aroTHERM plus|
| integration    |            | eebus-go (SHIP/  |          | (EEBUS CS)   |
| (Python)       |            | SPINE embedded)  |          |              |
+----------------+            +------------------+          +--------------+
```

## Installation

Ab Version **0.18.0** benötigt die Integration Home Assistant **2026.11.0 oder neuer**.
Heizung und Warmwasser verwenden dessen native Temperatur-API; die gRPC- und
Protobuf-Versionen müssen zu den generierten Schnittstellen passen.

### HACS (empfohlen)

1. HACS in Home Assistant oeffnen
2. **Integrations** > drei Punkte oben rechts > **Custom repositories**
3. Repository-URL einfuegen: `https://github.com/volschin/eebus-ha-bridge`
4. Kategorie: **Integration** > **Add**
5. Nach "EEBUS" suchen und **Download** klicken
6. Home Assistant neustarten

### Manuelle Installation

1. Neuestes Release von der [Releases-Seite](https://github.com/volschin/eebus-ha-bridge/releases) herunterladen
2. Den Ordner `eebus` nach `custom_components/eebus/` kopieren
3. Home Assistant neustarten

### Bridge-Setup

Der Go-basierte Bridge-Dienst laeuft als eigener Prozess neben Home Assistant.
Welcher Weg passt, haengt von der HA-Installationsart ab.

#### Home Assistant OS / Supervised: App (früher Add-on)

1. **Settings** > **Apps** > **App Store** > Drei-Punkte-Menue oben
   rechts > **Repositories**
2. Repository-URL einfuegen: `https://github.com/volschin/eebus-ha-bridge` >
   **Add**
3. Store schliessen und neu oeffnen, **EEBUS Bridge** auswaehlen > **Install**
4. **Start** waehlen und mit der [Einrichtung](#einrichtung) fortfahren. Die
   vollstaendige SKI der Bridge steht im [Zeroconf-Browser](#bridge-ski-im-gateway-abgleichen).

Fuer die Integration `localhost` und Port `50051` verwenden, sofern `grpc_port`
in der App-Konfiguration unveraendert ist. Optionen und Fehlersuche stehen in
der [App-Dokumentation](eebus-bridge-addon/DOCS.md).

#### Home Assistant Core / Container: Docker

```bash
docker-compose up -d eebus-bridge
```

Alternativ als Binary:

```bash
./eebus-bridge --config config.yaml
```

Bestehende Installationen, die gRPC auf `127.0.0.1` oder `::1` binden,
benoetigen keine Migration: Ohne weitere Konfiguration bleibt der Modus
`loopback` aktiv und verwendet lokal weiterhin Plaintext. Ein Bind auf
`0.0.0.0`, `::` oder eine LAN-Adresse wird dagegen ohne `tls_token` abgelehnt.
Die Bridge liest `config.yaml` strikt: unbekannte YAML-Schluessel oder falsch
geschriebene Feldnamen stoppen den Start mit einem Parse-Fehler, statt
stillschweigend ignoriert zu werden.

### Migration: Bridge auf einem entfernten Host

Remote-gRPC verwendet ein Serverzertifikat und ein Token. Zertifikat,
Private Key und Token liegen als Dateien auf dem Bridge-Host; Home Assistant
erhaelt nur das CA-Zertifikat und das Token. Der Private Key darf den
Bridge-Host nie verlassen.

1. Eine eigene CA und ein Serverzertifikat erstellen. Der Hostname oder die
   IP-Adresse, die spaeter in Home Assistant eingetragen wird, muss als SAN im
   Serverzertifikat stehen. Beispiel mit OpenSSL (Hostname/IP anpassen):

   ```bash
   install -d -m 700 grpc-secrets
   openssl genrsa -out grpc-secrets/ca.key 4096
   openssl req -x509 -new -sha256 -days 3650 \
     -key grpc-secrets/ca.key -out grpc-secrets/ca.crt \
     -subj "/CN=EEBUS Bridge CA"
   openssl genrsa -out grpc-secrets/server.key 3072
   openssl req -new -key grpc-secrets/server.key \
     -out grpc-secrets/server.csr -subj "/CN=eebus-bridge" \
     -addext "subjectAltName=DNS:eebus-bridge,IP:192.168.1.50"
   openssl x509 -req -sha256 -days 825 \
     -in grpc-secrets/server.csr -CA grpc-secrets/ca.crt \
     -CAkey grpc-secrets/ca.key -CAcreateserial \
     -copy_extensions copy -out grpc-secrets/server.crt
   openssl rand -hex 32 > grpc-secrets/token
   chmod 600 grpc-secrets/ca.key grpc-secrets/server.key grpc-secrets/token
   ```

2. Die Dateien read-only in den Bridge-Container mounten und `grpc` in
   `config.yaml` konfigurieren:

   ```yaml
   grpc:
     bind: "0.0.0.0"
     port: 50051
     enable_reflection: false
     security:
       mode: "tls_token"
       tls_cert_file: "/etc/eebus-bridge/grpc/server.crt"
       tls_key_file: "/etc/eebus-bridge/grpc/server.key"
       token_file: "/etc/eebus-bridge/grpc/token"
   ```

   Fuer Docker Compose beispielsweise zusaetzlich:

   ```yaml
   volumes:
     - ./grpc-secrets:/etc/eebus-bridge/grpc:ro
   ```

3. TCP-Port 50051 nur fuer den Home-Assistant-Host in der Firewall freigeben
   und die Bridge neu starten. Bei fehlenden/unlesbaren Dateien oder einem
   leeren Token verweigert die Bridge den Start.

4. In Home Assistant die EEBUS-Integration neu einrichten oder ueber
   **Configure** rekonfigurieren:

   - **Bridge Host:** exakt der DNS-Name oder die IP aus dem Zertifikat-SAN
   - **Security mode:** `TLS + token`
   - **TLS CA certificate:** kompletter PEM-Inhalt von `ca.crt`
   - **Authentication token:** Inhalt der Datei `token`

   Nach einer Token-Rotation startet ein `UNAUTHENTICATED`-Fehler automatisch
   den Reauthentication Flow. Alternativ koennen CA und Token ueber
   **Configure** ersetzt werden; ein leeres Tokenfeld behaelt dort das bisherige
   Token.

### Diagnose: Live-Watcher

Zum schnellen Pruefen, welche Daten die Bridge aktuell liefert, gibt es jetzt
einen Live-Watcher im Stil eines Terminal-Dashboards:

```bash
cd eebus-bridge
go run ./cmd/eebus-watch --host 127.0.0.1 --port 50051 --ski <REMOTE-SKI>
```

Ohne `--ski` nimmt das Tool automatisch das erste gepaarte Geraet. Mit
`--register --ski <REMOTE-SKI>` registriert es den SKI bei der laufenden Bridge,
damit der SHIP/EEBUS-Verbindungsaufbau angestossen wird. Mit `--once` gibt es
nur einen Snapshot aus, mit `--debug` werden auch `NotFound`-/`Unavailable`-
Fehler angezeigt, und mit `--no-clear` bleibt der Verlauf im Terminal sichtbar.
Fuer eine entfernte Bridge dieselben Dateien verwenden wie der sichere Kanal:

```bash
go run ./cmd/eebus-watch --host eebus-bridge --port 50051 \
  --security-mode tls_token --tls-ca-file ./grpc-secrets/ca.crt \
  --token-file ./grpc-secrets/token --ski <REMOTE-SKI>
```

Der Home-Assistant-Diagnosedownload enthaelt zusaetzlich eine getypte,
geraetebezogene Betriebsprojektion: Readiness und Recovery-Versuche,
Eventrevisionen mit Drop-/Resync-Zaehlern, Stream-Reconnects,
Snapshot-Laufzeit sowie Provider-Freshness. Vollstaendige SKIs, Tokens,
PEM-Inhalte und private Pfade werden dabei nicht ausgegeben.

## Einrichtung

1. **Settings** > **Devices & Services** > **Add Integration**
2. Nach **EEBUS** suchen
3. **Bridge-Host** und **Bridge-Port** eingeben (Standard: `localhost:50051`)
4. Sicherheitsmodus waehlen. Fuer eine lokale Loopback-Verbindung ist keine
   weitere Eingabe noetig; fuer Remote-Verbindungen CA-Zertifikat und Token
   eingeben.
5. Unter **Geraete-SKI** das gefundene **Gateway** aus der Liste auswaehlen.
   Home Assistant zeigt Name und SKI an, sofern das Gateway seinen Namen meldet.
   Ist es nicht in der Liste, EEBUS in der Hersteller-App aktivieren und die
   Auswahl erneut oeffnen. Alternativ die vollstaendige Gateway-SKI manuell
   eingeben. Bei Vaillant steht sie in **myVAILLANT > Einstellungen >
   Netzwerkeinstellungen > EEBUS > Gateway-Info** oder auf der ID-Karte des
   Gateways. Das Feld erwartet die SKI des Gateways, das Home Assistant steuern
   soll.
6. In der Hersteller-App der Bridge vertrauen. Bei Vaillant unter
   **EEBUS > Verfuegbare Geraete** den Bridge-Eintrag oeffnen, die lokale
   Bridge-SKI wie unten beschrieben abgleichen und **Vertrauen** waehlen.

### Bridge-SKI im Gateway abgleichen

Mit laufender Bridge kann ein Home-Assistant-Administrator die vollstaendige
lokale SKI direkt in der Oberflaeche nachsehen:

1. **Einstellungen > System > Netzwerk > Zeroconf-Browser** oeffnen.
2. Unter `_ship._tcp.local.` den Eintrag der Bridge oeffnen. Bei der HA-App
   gehoert er zur LAN-IP des Home-Assistant-Hosts und zum SHIP-Port (`4712`,
   sofern `eebus_port` unveraendert ist). Die Standardwerte der Eigenschaften
   `brand` und `model` sind `Home Assistant` und `eebus-bridge`. Falls sie in
   der App-Konfiguration angepasst wurden, gelten die dort eingestellten Werte.
3. Unter **Eigenschaften** den Wert `ski` mit der vollstaendigen SKI des
   Bridge-Eintrags in myVAILLANT vergleichen. Bei mehreren aehnlichen Eintraegen
   nur dem Eintrag mit uebereinstimmender vollstaendiger SKI vertrauen.

Bridge- und Integrationslogs zeigen SKIs absichtlich gekuerzt (zum Beispiel
`…ABCDEF`). Die letzten sechs Zeichen helfen bei der Fehlersuche. Fuer die
Identitaetspruefung den vollstaendigen Wert aus dem Zeroconf-Browser verwenden.
Vollstaendige SKIs nur lokal abgleichen und aus Support-Anfragen und Screenshots
heraushalten. Auch der HA-Diagnosedownload gibt keine vollstaendige SKI aus.

Fuer eine lokale Bridge mit Shell-Zugriff im selben Host-Netzwerk kann ein
gRPC-Client die Bridge-SKI auch ueber `DeviceService.GetServerInfo` oder bei
aelteren Versionen ueber `DeviceService.GetStatus` aus dem Feld `local_ski`
lesen. Den folgenden `grpcurl`-Aufruf im Repository-Hauptverzeichnis ausfuehren:

```bash
grpcurl -plaintext -import-path eebus-bridge/proto \
  -proto eebus/v1/device_service.proto \
  127.0.0.1:50051 eebus.v1.DeviceService/GetServerInfo
```

In der JSON-Ausgabe heisst das Feld `localSki`. Die Protobuf-Datei macht den
Aufruf auch ohne gRPC-Reflection moeglich. Bei der HA-App bleibt gRPC auf
Loopback. Fuer den Zeroconf-Browser ist keine gRPC-Portfreigabe erforderlich.

### Rekonfiguration

Bridge-Adresse, Sicherheitsmodus, CA-Zertifikat oder Token aendern:
**Settings** > **Devices & Services** > **EEBUS** > **Configure**

### Entfernen

**Settings** > **Devices & Services** > **EEBUS** > **Delete**

## Daten-Aktualisierung

Die Integration nutzt **gRPC Streaming** fuer Echtzeit-Updates. Bei Stream-Abbruch wechselt sie automatisch auf **Polling** (5-Minuten-Intervall) und verbindet den Stream im Hintergrund neu.

- **Leistungsmessung:** Bei neuen Werten vom Gateway. Beim VR940 wurde ein Abstand von etwa einer Minute beobachtet.
- **LPC-Limits:** Event-basiert (bei Aenderung)
- **Warmwasser-Solltemperatur:** Event-basiert (bei Aenderung)
- **Warmwasser-Boost/Betriebsart:** Event-basiert (bei Aenderung)
- **Heartbeat:** Alle 4 Sekunden (im Bridge, nicht in HA)

## Verfuegbare Entities

### Sensoren

| Entity | Typ | Beschreibung |
|--------|-----|-------------|
| `sensor.eebus_power_consumption` | sensor | Aktuelle elektr. Leistung (W) |
| `sensor.eebus_consumption_limit` | sensor | Aktuell gesetztes LPC-Limit (W), readonly |
| `binary_sensor.eebus_heat_pump_active` | binary_sensor | Aktivitaet der Waermepumpe, abgeleitet aus Leistungsaufnahme > 100 W |

### Steuerung

| Entity | Typ | Beschreibung |
|--------|-----|-------------|
| `number.eebus_lpc_limit` | number | LPC-Limit setzen (W) |
| `number.eebus_failsafe_limit` | number | Failsafe-Grenze (W), standardmaessig deaktiviert |
| `water_heater.eebus_domestic_hot_water` | water_heater | Warmwasser mit Ist-/Solltemperatur und Betriebsart; Grenzen und Optionen kommen vom Geraet |
| `climate.eebus_room_heating` | climate | Raumheizung mit Ist-/Solltemperatur und `auto`/`on`/`off`; Grenzen und Optionen kommen vom Geraet |
| `switch.eebus_lpc_active` | switch | Limit aktivieren/deaktivieren |
| `switch.eebus_dhw_boost` | switch | Warmwasser-Einmalladung aktivieren/deaktivieren |
| `select.eebus_compressor_flexibility` | select | [Optionalen Verdichterlauf steuern](#verdichter-flexibilität-ohpcf) |

### Diagnose

| Entity | Typ | Beschreibung |
|--------|-----|-------------|
| `binary_sensor.eebus_connected` | binary_sensor | EEBUS-Verbindungsstatus |
| `binary_sensor.eebus_heartbeat_ok` | binary_sensor | Heartbeat-Problem: `on` bedeutet fehlender Heartbeat, `off` bedeutet gesund; standardmaessig deaktiviert |
| `sensor.eebus_device_operating_state` | sensor | EEBUS-Geraete-Betriebszustand, z. B. `normalOperation` |
| `sensor.eebus_compressor_flexibility_status` | sensor | [Status des optionalen Verdichterlaufs](#verdichter-flexibilität-ohpcf) |
| `sensor.eebus_compressor_flexibility_power_estimate` | sensor | OHPCF geschaetzte Leistung des Angebots (W), standardmaessig deaktiviert |
| `sensor.eebus_compressor_flexibility_power_max` | sensor | OHPCF maximale Leistung des Angebots (W), standardmaessig deaktiviert |

Bei Geraeten, die LPC-Heartbeat-Unterstuetzung melden, prueft der Watchdog
empfangene SPINE-Heartbeat-Benachrichtigungen anhand der lokalen Empfangszeit.
Nach zwei Minuten ohne Heartbeat (zuzueglich maximal 30 Sekunden bis zum
naechsten Watchdog-Lauf) startet die bestehende geraetebezogene Wiederherstellung.
gRPC-Abfragen alter SPINE-Cachewerte setzen diese Pruefung nicht zurueck.
Nach einem Reconnect muessen Monitoring und ein neuer Heartbeat die Verbindung
bestaetigen, bevor die Wiederherstellung erfolgreich ist. Die bestehende
Backoff- und Neustartbegrenzung bleibt aktiv; SHIP-Identitaet und Konfiguration
werden nicht neu erzeugt. Geraete ohne LPC-Heartbeat behalten die bisherige
Monitoring-Pruefung.

### Verdichter-Flexibilität (OHPCF)

Über EEBUS kann die Wärmepumpe einen **optionalen Verdichterlauf** anbieten.
Home Assistant kann dieses Angebot zum Beispiel bei PV-Überschuss nutzen, um
Wärme auf Vorrat zu erzeugen. Die Wärmepumpe entscheidet, wann sie ein Angebot
macht und welche Eingriffe sie erlaubt. Der normale Heiz- und Warmwasserbetrieb
läuft weiterhin nach den Einstellungen der Wärmepumpe.

Der Sensor **Verdichter-Flexibilität Status** zeigt, was mit diesem Angebot
passiert. Die Werte in Klammern sind die Zustände für Automatisierungen.

| Anzeige in Home Assistant | Bedeutung |
|---------------------------|-----------|
| Verfügbar (`available`) | Die Wärmepumpe bietet einen optionalen Lauf an. Er ist noch nicht eingeplant. |
| Geplant (`scheduled`) | Der optionale Lauf ist eingeplant und hat noch nicht begonnen. |
| Läuft (`running`) | Der optionale Lauf ist aktiv. |
| Pausiert (`paused`) | Der optionale Lauf ist unterbrochen und kann fortgesetzt werden. |
| Abgeschlossen (`completed`) | Der optionale Lauf ist regulär beendet. |
| Gestoppt (`stopped`) | Der optionale Lauf wurde abgebrochen. |

Die Auswahl **Verdichter-Flexibilität** steuert diesen Lauf. **Ein** (`on`)
plant ein verfügbares Angebot ein oder setzt einen pausierten Lauf fort.
**Pausiert** (`paused`) unterbricht einen laufenden Prozess, wenn die
Wärmepumpe eine Pause erlaubt. **Aus** (`off`) bricht einen geplanten,
laufenden oder pausierten Prozess ab, wenn die Wärmepumpe das erlaubt.
Die Auswahl zeigt die aktuelle Einstellung und die im jeweiligen Zustand
erlaubten Aktionen. Bei **Geplant** und **Läuft** zeigt sie **Ein**.
Bei **Verfügbar**, **Abgeschlossen** und **Gestoppt** zeigt sie **Aus**.
Die Steuerung setzt voraus, dass das Gerät OHPCF unterstützt und aktuelle
OHPCF-Daten liefert.

Steht der Status beispielsweise auf **Verfügbar** und die Auswahl auf **Aus**,
wartet das Angebot auf eine Einplanung. Der Verdichter kann zu diesem
Zeitpunkt bereits für die normale Raumheizung laufen.
`binary_sensor.eebus_heat_pump_active` zeigt die aus der elektrischen
Leistungsaufnahme abgeleitete Aktivität der Wärmepumpe an.

Die beiden Diagnosesensoren **Geschätzte Leistung** und **Maximale Leistung**
zeigen die von der Wärmepumpe gemeldeten Leistungswerte des optionalen Laufs in
Watt. Beide sind standardmäßig deaktiviert und können in Home Assistant bei
den Entitäten des Geräts aktiviert werden. Einen Wert zeigen sie, sobald die
Wärmepumpe die jeweilige Leistungsangabe meldet. Den tatsächlichen Verbrauch
siehst du in der Leistungsmessung. Eine Leistungsgrenze setzt du über LPC.

## Unterstuetzte Geraete

### Kompatible Modelle

| Hersteller | Modell | Gateway | Getestet |
|-----------|--------|---------|----------|
| Vaillant | aroTHERM plus | VR940f | Primaeres Ziel |
| Vaillant | aroTHERM plus | VR920/VR921 | Kompatibel |

### Voraussetzungen

- Vaillant Gateway (VR920/VR921/VR940f) mit aktiviertem EEBUS
- Gateway und eebus-bridge im selben Netzwerk
- Docker oder Go 1.22+ fuer den Bridge-Dienst

### Nicht unterstuetzt

- Geraete ohne EEBUS-Schnittstelle

## Energiemanagement mit EEBUS verstehen

EEBUS ist mehr als die §14a-Notbremse. Mit den richtigen Hebeln wird die
Waermepumpe zu einem steuerbaren Baustein im Hausenergie-Optimum: PV-Ueberschuss
in den Warmwasser- und Pufferspeicher schieben, teure Netzbezugsspitzen kappen,
guenstige Strompreisfenster nutzen. Wichtig ist zu verstehen, **wer was
entscheidet** -- die Bridge, die Waermepumpe und ein Optimierer wie HAEO teilen
sich die Arbeit.

### Die zwei Steuerungs-Hebel

**1. Direkte Begrenzung (LPC)** -- Du (bzw. eine HA-Automatisierung) setzt eine
harte Leistungs-Obergrenze in Watt (`number.eebus_lpc_limit` + `switch.eebus_lpc_active`).
Der Wert ist frei variabel, nicht nur die §14a-Stufe von 4,2 kW.

> **Wichtig:** LPC ist eine *Decke*, kein *Boden*. Es begrenzt, was die
> Waermepumpe maximal ziehen darf -- es **zwingt sie nicht** zum Verbrauch.
> Bei Ueberschuss kann die Waermepumpe auf das unten beschriebene Netzsignal
> reagieren. Wenn sie einen [optionalen Verdichterlauf](#verdichter-flexibilität-ohpcf)
> anbietet, kann Home Assistant diesen auch direkt einplanen.

**2. Kooperatives Netzsignal (MGCP-Grid-Provider, experimentell)** -- Die Bridge
meldet der Waermepumpe die Bilanz am Hausanschluss (negativ = Einspeisung =
Ueberschuss). Die Waermepumpe entscheidet dann mit ihrem **eigenen internen
Optimierer** (Vaillant §1.3.1, "Energiemanagement"), ob sie Warmwasser- und
Pufferspeicher mit dem Ueberschuss vorlaedt. Die Komfort- und Sicherheitslogik
bleibt komplett in der WP.

Die **+/- Grad-Einstellung in der myVAILLANT-App** ist dabei der eigentliche
Aggressivitaets-Regler: Sie legt fest, wie weit die WP bei Ueberschuss die
Soll-Temperaturen von Warmwasser und Heizung anhebt. Mehr Grad = mehr
Speicherkapazitaet fuer Solarstrom, aber auch hoehere Bereitschaftsverluste.
Diese Einstellung wird **in der App** vorgenommen, nicht ueber die Bridge --
die Bridge liefert nur das Netzsignal, das den Optimierer ueberhaupt erst
ausloest.

### Voraussetzung: das Commissioning-Gate in der App

Der §1.3.1-Pfad (Hebel 2) funktioniert erst, wenn die WP den Energiemanager
app-seitig akzeptiert hat. Das ist ein **manueller Nutzerschritt**, der nicht
von der Bridge erledigt werden kann:

1. **myVAILLANT-App → Einstellungen → Netzwerk → EEBUS → Verfuegbare Geraete:**
   die Bridge (`HomeAssistant_eebus-bridge`) auf **Vertrauenswuerdig** setzen,
   sodass sie unter *Trusted devices* erscheint. (Das ist zusaetzlich zum
   SHIP-/SKI-Vertrauen, das HA bereits herstellt -- beide Seiten muessen
   vertrauen.)
2. **Einstellungen → Regler → Energiemanagement:** die Schieber fuer **Heizung
   UND Warmwasser** aktivieren. Erst dieser Schalter laesst die WP an ein
   externes Netzsignal binden und das PV-Ueberschuss-Laden ausfuehren.
3. **+/- Grad** fuer Warmwasser und Heizung nach Wunsch einstellen (s.o.).

Ohne diese Schritte ignoriert die WP das Netzsignal, auch wenn die Bridge es
korrekt sendet.

> **Status:** Der MGCP-Grid-Provider ist experimentell
> (`experimental.mgcp_provider`). Dass der VR940 das gesendete Netzsignal nach
> korrektem Commissioning tatsaechlich konsumiert, ist noch nicht hardware-final
> bestaetigt; einzelne evcc-Nutzer berichten von Firmware-Grenzen bei den
> Energie-Use-Cases. LPC (Hebel 1) ist dagegen produktiv.

### Wo HAEO ins Spiel kommt

HAEO (Home Assistant Energy Optimization) bzw. ein gleichwertiger
Home-Assistant-seitiger Energie-Optimierer (z. B. EMHASS) ist das **Gehirn**
ueber den beiden Hebeln. Er nimmt
Prognosen (PV-Ertrag, Strompreis/Tarif, Hauslast) und rechnet per
Optimierung einen Fahrplan ueber einen Zeithorizont: *wann* und *wie viel*
jeder steuerbare Verbraucher laufen soll. Die Bridge ist der **Aktor**, der
diesen Plan in die WP uebersetzt.

Arbeitsteilung im Gesamtsystem:

| Komponente | Rolle | Entscheidet |
|-----------|-------|-------------|
| HAEO (Optimierer) | Planer | *Wann* und *wie viel* -- aus Prognose, Preis, Optimierung |
| WP-interner Optimierer (§1.3.1) | Komfort | Speicher-Lade-Logik, +/- Grad, Vorlauf |
| Bridge / LPC | Aktor / Schranke | Harte Grenzen, §14a, Plan-Umsetzung |

Zwei typische Kopplungen:

- **Fahrplan → LPC:** HAEO plant "WP zieht 12-14 Uhr X kW" → Automatisierung
  schreibt `number.eebus_lpc_limit = X` und schaltet das Limit ein. Direkte,
  vorhersehbare Steuerung.
- **Ueberschuss-Fahrplan → Netzsignal + LPC-Deckel:** HAEO bestimmt das
  Ueberschussfenster → die Bridge pusht das MGCP-Netzsignal, der WP-Optimierer
  laedt den Speicher, und LPC dient als Deckel gegen ungewollte
  Netzbezugsspitzen. Kooperativ, ueberlaesst der WP die Komfortlogik.

## Anwendungsbeispiele

### HAEO-Fahrplan auf LPC mappen

```yaml
automation:
  - alias: "HAEO-Plan an Waermepumpe"
    trigger:
      - platform: state
        entity_id: sensor.haeo_wp_plan_power   # geplante WP-Leistung (W)
    action:
      - service: number.set_value
        target:
          entity_id: number.eebus_lpc_limit
        data:
          value: "{{ states('sensor.haeo_wp_plan_power') | float(0) }}"
      - service: switch.turn_on
        target:
          entity_id: switch.eebus_lpc_active
```

### PV-gefuehrte Lastbegrenzung

```yaml
automation:
  - alias: "PV-Ueberschuss an Waermepumpe"
    trigger:
      - platform: numeric_state
        entity_id: sensor.pv_ueberschuss
        above: 2000
    action:
      - service: number.set_value
        target:
          entity_id: number.eebus_lpc_limit
        data:
          value: "{{ states('sensor.pv_ueberschuss') | float }}"
      - service: switch.turn_on
        target:
          entity_id: switch.eebus_lpc_active
```

### Paragraph-14a-Notbremse

```yaml
automation:
  - alias: "Paragraph 14a Leistungsbegrenzung"
    trigger:
      - platform: state
        entity_id: binary_sensor.netzbetreiber_signal
        to: "on"
    action:
      - service: number.set_value
        target:
          entity_id: number.eebus_lpc_limit
        data:
          value: 4200
      - service: switch.turn_on
        target:
          entity_id: switch.eebus_lpc_active
```

## Bekannte Einschraenkungen

- **HVAC-Steuerung:** Raumheizung wird als `climate.eebus_room_heating` exponiert (Ist-/Solltemperatur, Modi `auto`/`on`/`off`). Kuehlung, Zeitprogramme und ein belastbarer Heizaktivitaetsstatus (`hvac_action`) werden vom VR940 nicht angeboten.
- **Bridge-Adresse:** Bei der HA-App `localhost` manuell eintragen. Der
  Zeroconf-Browser zeigt die SHIP-Adresse, waehrend die Integration gRPC auf
  Loopback verwendet.
- **Re-Pairing bei Zertifikatsverlust:** Wird das Bridge-Zertifikat geloescht, aendert sich der SKI. Erneutes Pairing in der myVaillant-App noetig.
- **Heartbeat bei Bridge-Ausfall:** Die Waermepumpe erkennt den Heartbeat-Timeout (max 2 min) und faellt auf den Failsafe-Wert zurueck.

## Troubleshooting

<details>
<summary>Bridge nicht erreichbar</summary>

1. Bei HA OS unter **Einstellungen > Apps > EEBUS Bridge** pruefen, ob die App
   laeuft. Das Startprotokoll steht unter **Log**. Im Config Flow `localhost`,
   den konfigurierten `grpc_port` und **Loopback (Klartext)** waehlen.
2. Bei Docker den Containerstatus und das Bridge-Log mit `docker ps` und
   `docker logs eebus-bridge` pruefen. Fuer eine lokale Loopback-Bridge kann
   der [gRPC-Aufruf oben](#bridge-ski-im-gateway-abgleichen) die Erreichbarkeit
   pruefen.
3. Bei Startfehlern nach `parsing config file` suchen. `config.yaml` akzeptiert
   nur bekannte Schluessel; Tippfehler muessen korrigiert oder entfernt werden.

</details>

<details>
<summary>Pairing schlaegt fehl</summary>

1. Pruefen, ob unter **Geraete-SKI** in Home Assistant das richtige Gateway
   ausgewaehlt ist. Bei Vaillant hilft der Vergleich mit **EEBUS > Gateway-Info**.
2. In myVAILLANT den [Bridge-Eintrag per SKI abgleichen](#bridge-ski-im-gateway-abgleichen)
   und ihm vertrauen. Fehlt der Bridge-Eintrag im Zeroconf-Browser, pruefen,
   ob die App laeuft und die LAN-Schnittstelle unter **Einstellungen > System >
   Netzwerk** fuer die Erkennung verwendet wird.
3. Sicherstellen, dass beide Geraete im selben Netzwerk sind
4. Vaillant-Gateways erlauben nur **eine** EEBUS-Verbindung -- pruefen, dass kein
   anderer Energiemanager (z. B. sensoNET-Cloud) den Slot belegt
5. Bleibt die Verbindung in einer Reconnect-Schleife (Status erreicht nie
   `Trusted`), das SHIP-Logging aktivieren (siehe unten), um den Abbruchgrund
   zu sehen

</details>

<details>
<summary>SHIP-Handshake debuggen</summary>

Die internen ship-go/eebus-go-Logs sind standardmaessig stumm. Zum Anzeigen der
SHIP-Handshake-Fehler und Abbruchgruende:

```yaml
logging:
  ship_log: true     # Debug/Info/Error -- enthaelt den Abbruchgrund
  # ship_trace: true # rohe Nachrichten pro Paket, sehr ausfuehrlich
```

Oder per Umgebungsvariable (z. B. in `docker-compose.yml`):

```
EEBUS_SHIP_LOG=true
```

Anschliessend im Bridge-Log nach `[SHIP DEBUG]`/`[SHIP ERROR]` suchen, z. B.:

- `SHIP handshake error: ... handshake timeout` -- Geraet antwortet nicht /
  Pairing geraeteseitig nicht bestaetigt
- `Node rejected by application` -- Geraet hat den Bridge-SKI aktiv abgelehnt
- TLS/Zertifikatsfehler -- SKI stimmt nicht ueberein

</details>

<details>
<summary>Die Gesamtleistung wird angezeigt, einzelne Sensoren bleiben nicht verfuegbar</summary>

In der HA-Diagnose zeigt `data.coordinator_data.measurements` die Messwerte.
Steht dort fuer einen Sensor `null` und fehlt das Feld in `data.fresh_fields`,
liegt kein aktueller Wert vor. Auch bei `monitoring: available` bleibt dieser
Sensor dann nicht verfuegbar. Ein Messwert von 0 W oder 0 kWh waere dagegen
ein gueltiger Wert.

Im [VR940-Mitschnitt im Leerlauf](docs/vr940-extended-capture-2026-07-13-idle.txt)
beschreibt das Gateway fuer Waermepumpe und Verdichter jeweils 16 elektrische
Messpunkte (`measurementDescriptionListData`). Es liefert pro Geraeteteil
nur die jeweilige Gesamtwirkleistung (`acPowerTotal`) in `measurementListData`.
Fuer Phasenleistungen, Stroeme, Spannungen, Netzfrequenz und Energiezaehler
fehlen die Werte. Fuer Vorlauf-, Ruecklauf- und Verdichtertemperatur sowie
den getrennten Stromverbrauch fuer Heizung und Warmwasser fehlen in diesem
Mitschnitt bereits die Messpunktbeschreibungen.

Eine Neuinstallation erzeugt keine fehlenden Messwerte. Falls das Gateway
weitere Werte liefert, die in HA fehlen, helfen bei der Analyse eine
anonymisierte HA-Diagnose und die beiden Listen derselben EEBUS-Entity
mit Firmwarestand und Betriebszustand (siehe [#214](https://github.com/volschin/eebus-ha-bridge/issues/214)).

Wenn Warmwasser- und Raumtemperatur angezeigt werden, aber nur in groben
Schritten, siehe [#137](https://github.com/volschin/eebus-ha-bridge/issues/137).
Dort verfolgen wir die Temperaturaufloesung des VR940 nach Firmware-Updates.

</details>

<details>
<summary>Keine Messwerte</summary>

- Pruefen ob `binary_sensor.eebus_connected` "on" ist
- Bridge-Log auf Fehlermeldungen pruefen
- Ein eingebauter Watchdog erkennt selbststaendig, wenn nach einem SHIP-Reconnect
  die SPINE-Entity-Bindung haengen bleibt (Symptom: `no compatible entity` /
  `no remote entity found` im Log trotz getrustetem Geraet). Bleiben laenger als
  10 Minuten keine erfolgreichen Messwert-Reads aus, meldet der Docker
  `HEALTHCHECK` den Container als unhealthy und die Bridge beendet sich selbst
  fuer einen Neustart (`restart: unless-stopped` in `docker-compose.yml` startet
  sie automatisch neu). Kein manuelles Eingreifen noetig; bei Bedarf laesst sich
  der Status vorab pruefen mit `docker inspect --format='{{.State.Health.Status}}' eebus-bridge`.

</details>

## Lizenz

MIT License -- siehe [LICENSE](LICENSE).
