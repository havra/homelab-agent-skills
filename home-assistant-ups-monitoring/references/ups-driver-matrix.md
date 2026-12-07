# CyberPower UPS — driver matrix and verification

## Device classes and drivers

| Device | Driver | How it works |
|--------|--------|--------------|
| USB/HID UPS (no management card) | `usbhid-ups` | Cable into a host; variables: battery.charge, battery.voltage, battery.runtime, ups.load, input.voltage, ups.status |
| IP-listening management card (RMCARD-class) | `snmp-ups` | SNMP over port 161 (v1/v3); variables mirror the MIB |

USB-HID models documented on the NUT Cyber Power Systems page: CP1500PFCLCD, CP1500EPFCLCD, CP1500AVRLCD, OR1500ERM1U, PR1500RT2U, Value_1500ELCD-RU. Note that reported values vary in quality (e.g. battery.voltage or input voltage may report nominal/garbage).

Network cards: RMCARD201, RMCARD100, RMCARD202, RMCARD301 have a documented `cyberpower` MIB mapping in NUT's snmp-ups. RMCARD205/305/newer families expose Web Interface + CLI + SNMP (per the card manual) but are NOT documented in that mapping — treat as unverified.

## Verification pattern (required before trusting the path)

1. On the machine/route that can reach the card (often the host with the NUT server, or the user's own terminal), run `snmpbulkwalk`/`snmpwalk` with the card's community and check that UPS-flavored variables return values.
2. With NUT installed, `upsc <upsname>` should print input/output voltage, load %, charge %, runtime, and status flags.
3. Only then add the HA NUT integration; confirm entities via ha_list_entities and state via ha_get_state.

A green `snmpget` on a required OID does not prove the card supports the driver; the full `upsc`/integration check is the real gate.

## Storage

- HA's recorder (built-in) stores every entity state — this is the default store.
- For graphs beyond HA's retention, connect HA to InfluxDB (`influxdb:` recorder) and/or Prometheus (`prometheus:` endpoint) and visualize in Grafana — see the Grafana section of `homeassistant-monitoring`.

## MQTT/cloud channels

Modern cards (e.g. RMCARD305/400-class) expose Web/CLI/SNMP **plus** an MQTT/cloud channel (cloud server, broker, pub logs — check the card's debug page). Do not disable, change, or route this without explicit user consent; report it as a finding.
