# Firmware (AP C)

ESP32: Heizkurve, PI-Regler, Modulation, Taktsperre, Abtauen, Sicherheitslogik.

## Struktur

- `src/`: Zustandsautomat, Sensortreiber, Regler
- `include/`: gemeinsame Header, Skalierungen, Grenzwerte
- `test/`: Tests und Mock-Skripte (z. B. serielle Telemetrie ohne Hardware)

## Regeln

- Signalnamen, Einheiten, Pins und Protokoll kommen aus `docs/SCHNITTSTELLEN.md`.
- Alle Grenzwerte in einer Header-Datei (`include/limits.h`), jeder Wert mit Verweis auf `docs/SICHERHEIT.md`. Keine festen Zahlen im Code verteilen.
- WLAN-Zugangsdaten und Ähnliches in `include/secrets.h` (in `.gitignore`). Vorlage `secrets.h.example` ohne echte Werte einchecken.
- Die Sicherheitslogik hat Vorrang vor Regler und PC-Befehlen.

## Bauen und testen

TODO: Befehle eintragen, sobald die Toolchain entschieden ist (`docs/ENTSCHEIDUNGEN.md`, Nr. 4).
