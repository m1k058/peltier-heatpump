# Messungen und Auswertung (AP E)

Messreihen aus dem Projektplan: Heizen und Kühlen, Kennlinie, COP, Wärmeverlust UA, Vergleich mit dem Modell.

## Struktur

- `protokolle/`: ein Messprotokoll pro Versuch (Vorlage: `protokolle/_vorlage.md`)
- `rohdaten/`: Messdateien als CSV (klein halten). Große Dateien in die Cloud, Link im Protokoll.
- `auswertung/`: Skripte und Ergebnisse (Python oder MATLAB)

## Regeln

- Dateiname: `JJJJ-MM-TT_<versuch>_<nr>.csv`, z. B. `2026-12-20_heizen-kennlinie_01.csv`.
- Spaltennamen mit Einheit nach `docs/SCHNITTSTELLEN.md` (z. B. `T_room_C`), Dezimalpunkt, UTF-8.
- Zu jeder Rohdatei gehört ein Protokoll mit Aufbau, Randbedingungen und Firmware-Stand (Git-Commit).
- COP immer mit Definition und Randbedingungen angeben (siehe `AGENTS.md`).
- Rohdaten nie nachträglich ändern. Bereinigte Daten als neue Datei in `auswertung/`.
