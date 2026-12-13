# Modellhaus mit emulierter Wärmepumpe

Bachelorprojekt an der HAW Hamburg (REE). Ein Modellhaus wird mit Peltier-Elementen geheizt und gekühlt. Ein Mikrocontroller regelt sie so, dass sie sich wie eine echte Wärmepumpe verhalten. Eine PC-App bedient und loggt. Parallel wird eine reale Wärmepumpe in MATLAB/Simulink simuliert und später mit den Messungen verglichen.

Status: Recherche (Stand 13.12.2026) · Abgabeziel: 01.04.2027

## Team und Ordner

| Bereich | Ordner | Wer |
|---|---|---|
| Projektsteuerung | – | Felix, Michał |
| Modellhaus und Hydraulik | `mechanik/` | Salar |
| Elektronik | `elektronik/` | Hedi |
| Firmware (Mikrocontroller) | `firmware/` | Michał |
| PC-App und Steuerung | `pc-app/` | Jalal |
| Simulation (MATLAB/Simulink) | `simulation/` | Felix |
| Stückliste und Budget | `beschaffung/` | alle |

Die Grundidee pro Bereich steht in `docs/IDEE.md`. Sicherheitsregeln stehen in `docs/SICHERHEIT.md`.

Wöchentliche Besprechung: montags 20:00 Uhr, 30 min. Erledigtes wird im gemeinsamen Protokoll (Google Doc) pro Person notiert.

## Git in fünf Regeln

1. Vor dem Arbeiten `git pull`.
2. Eigener Branch pro Aufgabe: `<ordner>/<kurzbeschreibung>`, z. B. `firmware/sensor-test`.
3. Commit-Nachricht: `[ordner] Was geändert wurde`.
4. Nie direkt auf `main` pushen, immer über einen Pull Request.
5. Nur im eigenen Ordner arbeiten. Dateien über 10 MB und native CAD-Dateien gehören nicht ins Repo.

## KI-Werkzeuge

Alle KI-Werkzeuge folgen `AGENTS.md`. Wer im Browser chattet (ChatGPT, Gemini, Claude), lädt `AGENTS.md` und `docs/IDEE.md` als Wissen hoch.
