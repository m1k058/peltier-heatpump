# Entscheidungen

Was das Team entschieden hat, steht hier mit Datum. Offene Punkte zuerst klären, am besten im Kickoff. Ein Eintrag ist erst `fest`, wenn alle im Team zugestimmt haben.

## Offen: für den Kickoff

| Nr | Thema | Optionen | Vorschlag | Status | Entschieden am |
|---|---|---|---|---|---|
| 1 | Wo liegt das Repo? | GitHub (privat) oder ein GitLab der HAW, falls verfügbar | Was Betreuer/in und HAW erlauben; Betreuer/in bekommt Lesezugriff | offen | |
| 2 | Wer macht die Simulation (AP F)? | eigenes AP, oder Teil von E | Eigenes AP F mit Rolle 5, weil Simulink-Dateien nicht zusammenführbar sind | Vorschlag | |
| 3 | Rollen 1 bis 5 besetzen | Namen eintragen in `ROLLEN.md` | Rollen aus `docs/ROLLEN.md`, Namen nach Stärken im Team | Vorschlag | |
| 4 | Firmware-Toolchain | PlatformIO, Arduino IDE oder ESP-IDF | PlatformIO (textbasiert, gut für Git und KI). Vorher prüfen, dass das gewählte ESP32-Board in der Version unterstützt wird | offen | |
| 5 | Kommunikation ESP32 und PC | USB-Seriell oder WLAN | USB-Seriell zuerst, WLAN nur als Could | offen | |
| 6 | Sprache im Code | Deutsch oder Englisch | Bezeichner Englisch, Kommentare und Doku Deutsch | Vorschlag | |
| 7 | CAD-Programm und Exportformat | z. B. Fusion, FreeCAD, SolidWorks | Nur Exporte (STEP, STL, PDF) ins Repo, keine nativen Cloud-Dateien | offen | |
| 8 | Schaltplan-Programm | KiCad, EasyEDA, Fusion | KiCad (textbasiert, gut für Git) | offen | |
| 9 | Bericht-Format | Word, Google Docs, LaTeX/Overleaf, Markdown | Gemeinsames Dokument außerhalb von Git; Abbildungen im Repo | offen | |
| 10 | Aufgabenverwaltung | Issues und Board der Plattform, oder Chat-Liste | Issues mit einem einfachen Board (offen, in Arbeit, erledigt) | offen | |
| 11 | Stundenerfassung | Gemeinsame Tabelle außerhalb von Git | Eine Tabelle, Link im README | offen | |
| 12 | KI-Nutzung im Bericht | Vorgaben von HAW und Betreuer/in zur Kennzeichnung | Klären und hier festhalten | offen | |
| 13 | Taupunkt und Kondensation | Feuchtesensor oder nur Dämmung und Wanne | Im Konzept (M1) entscheiden | offen | |

## Entschieden

| Datum | Entscheidung | Begründung | Beteiligte |
|---|---|---|---|
| 2026-12-11 | `AGENTS.md` ist die einzige Quelle für KI-Regeln; `CLAUDE.md` bindet sie nur ein | Alle Werkzeuge lesen dieselbe Datei, keine Symlinks (Probleme unter Windows) | Entwurf, noch zu bestätigen |
