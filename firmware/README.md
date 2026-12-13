# Firmware (Michał)

Mikrocontroller: Messen, Regeln wie eine Wärmepumpe (Heizkurve, Regler, Taktsperre, Abtauen), Sicherheitslogik, Daten an die PC-App.

## Regeln

- Grenzwerte nur aus `docs/SICHERHEIT.md`, gesammelt in einer Header-Datei, keine festen Zahlen im Code verteilt.
- Zugangsdaten in `secrets.h` (in `.gitignore`), dazu eine `secrets.h.example` ohne echte Werte.
- Die Sicherheitslogik hat Vorrang vor Regler und PC-Befehlen.

## Bauen und testen

TODO(Michał): nach Wahl von Mikrocontroller und Toolchain eintragen.
