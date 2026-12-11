# PC-App (AP D)

Python mit PySide6: Bedienung, Anzeige, Telemetrie, Steuerung, Logging.

## Struktur

- `src/`: Anwendung
- `tests/`: Tests (pytest), auch für das Parsen des Telemetrie-Protokolls ohne Hardware

## Regeln

- Das Protokoll mit der Firmware steht in `docs/SCHNITTSTELLEN.md`, Abschnitt 5. Ändert sich das Protokoll, wird die Versionsnummer erhöht.
- Die App sendet nur Sollwerte und Betriebsarten. Sie umgeht keine Schutzfunktionen und ändert keine Grenzwerte.
- Logdateien: CSV nach den Konventionen in `AGENTS.md`, Ablage nach `messungen/rohdaten/` (große Dateien in die Cloud).
- Abhängigkeiten in einer `requirements.txt`, Python-Version dort dokumentieren.

## Starten und testen

TODO: Befehle eintragen, sobald die Struktur steht.
