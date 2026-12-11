# Simulation (AP F, Rolle 5)

MATLAB/Simulink. Die Simulation bildet eine **reale** Wärmepumpe nach (mit Kältekreis) und wird später mit den Messungen am Peltier-Aufbau verglichen. Begriffe wie Verdichter oder Verdampfer gehören hierher, nicht in Hardware oder Firmware.

## Struktur

- `modelle/`: Simulink-Modelle (`.slx`)
- `skripte/`: MATLAB-Skripte zum Starten, Auswerten und für Energiebilanz-Checks
- `parameter/`: Parameterdateien (Quelle zu jedem Wert dokumentieren)
- `ergebnisse/`: Zusammenfassungen und Abbildungen. Riesige Rohdaten nicht committen.

## Mögliche Modelle (Vorschlag, im Team abstimmen)

1. Reale Wärmepumpe (Referenz)
2. Peltier-Emulator (Gegenstück zum Aufbau)
3. Modellhaus (Wärmekapazität und Wärmeverlust aus `mechanik/README.md`)

## Regeln

- `.slx` lässt sich nicht zusammenführen: pro Modell bearbeitet immer nur eine Person (siehe `docs/ARBEITSWEISE.md`).
- Jedes Modell bekommt ein Skript, das es startet und die Energiebilanz prüft.
- Parameter mit Quelle, Einheiten in Variablennamen (`T_room_C`).
- Der Vergleich mit den Messungen nutzt die Dateien aus `messungen/`.
