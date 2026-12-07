---
name: home-assistant-ups-monitoring
description: "Use when setting up a UPS in Home Assistant via NUT."
version: 1.0.0
author: Ricardo Havranek, Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [home-assistant, ups, nut, power]
    related_skills: [homeassistant-monitoring, service-health-monitoring]
    category: smart-home
---

# Home Assistant UPS Monitoring

Set up a UPS (CyberPower or similar) to report into Home Assistant via Network UPS Tools, with the values stored by HA's recorder. Use this when the user adds an UPS for backup power (e.g. for DGX Sparks) and wants it monitored.

## When to Use

The user adds a UPS/backup-power device to the homelab (e.g. 1500VA for DGX Sparks backup) and wants it monitored in Home Assistant with the readings stored. Also use when asked to "add UPS monitoring", "check NUT for this UPS", or "why is my UPS unmonitored?".

## Procedure

1. **Identify the device class before choosing a driver.**
   - USB/HID-only UPS (no management card) → `usbhid-ups` driver; the device needs a cable into a host. Models: CP1500PFCLCD, CP1500EPFCLCD, CP1500AVRLCD, OR1500ERM1U, PR1500RT2U, Value_1500ELCD-RU.
   - IP-listening management card (e.g. CyberPower RMCARD-class) → `snmp-ups` driver, `mibs=cyberpower` or `auto`. See `references/ups-driver-matrix.md`.
2. **Ask for the exact model/card and SNMP-related settings** (card model, firmware, whether SNMP is enabled, community string) before installing anything. Confirmation from the card's web UI/debug page is better than a guess. Do NOT assume the exact model from the UPS wattage.
3. **Verify driver coverage live before trusting it.** The documented `cyberpower` MIB mapping covers RMCARD100/201/202/301. Newer cards (e.g. RMCARD205/305) are NOT in that mapping — confirm with `upsc`/`snmpwalk` against the card's IP before committing. Never present an unverified SNMP-path claim as working.
4. **Install the NUT server** — prefer the HAOS add-on on the HA VM (e.g. a VM with a static LAN IP such as 10.0.0.222/24), else a nut-server on a nearby host. Wire `ups.conf`/add-on config to the card IP.
5. **Add the NUT integration on HA** and confirm it appears in `ha_list_entities`.
6. **Verify** via `ha_get_state` on the UPS entities (input voltage, charge %, runtime, status), and confirm the entities are stored (recorder-backed). If the user wants graphs/long-term history, note HA's recorder is the store; InfluxDB+Grafana is optional (see `homeassistant-monitoring` Grafana section).
7. If NUT does not support the card, present a fallback (e.g. an HA `rest` sensor scraping the card's JSON/web UI) as a decision to the user — do not silently swap approaches.

## Pitfalls

- Terminal network probes (ping, TCP port probes) to LAN devices may be gated by the user's consent gate. Do not retry the same probe or route around it. State the blocked state, ask the user to run the probe (e.g. ping/`snmpwalk`/`upsc`) from a reachable host, and proceed with docs/web research in the meantime.
- Do not assume a UPS is a plain USB HID unit just because it is a "CyberPower 1500VA". A management card with an IP (per the debug page / card label) is the networked path and a different integration.
- The `cyberpower` SNMP MIB is officially mapped only for RMCARD100/201/202/301. Anything newer (RMCARD205/305/400) is unverified — treat it as unproven until `upsc`/`snmpwalk` actually return UPS variables.
- When the card exposes an MQTT/cloud channel (cloud server, pub/sub logs, broker credentials), do not disable, change, or route it without explicit user consent. Report it as a finding.
- Store data via HA's recorder by default; do not introduce an extra database unless the user asks for long-term trends beyond HA's retention.
- Never present the SNMP/NUT path as verified when it is only documented or assumed. Always label findings as verified vs inferred.

## References

- `references/ups-driver-matrix.md` — USB-HID vs network-card classification, driver choice, MIB coverage caveat, verification pattern, storage options.
