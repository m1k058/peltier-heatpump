# Modellhaus mit emulierter Wärmepumpe

Bachelorprojekt an der HAW Hamburg (REE). Ein Modellhaus wird mit Peltier-Elementen geheizt und gekühlt. Ein ESP32 regelt sie so, dass sie sich wie eine echte Wärmepumpe verhalten. Eine PC-App bedient und loggt, eine MATLAB/Simulink-Simulation einer realen Wärmepumpe wird mit den Messungen verglichen.

Status: Planungsphase (Entwurf, Stand 11.12.2026).

## Was liegt wo?

| Ordner | Inhalt |
|---|---|
| `docs/` | Schnittstellen, Sicherheit, Architektur, Projektplan, Entscheidungen, Protokolle |
| `mechanik/` | AP A: Modellhaus, CAD-Exporte, Kenngrößen |
| `leistungsteil/` | AP B: Schaltplan und Layout der Leistungselektronik |
| `firmware/` | AP C: ESP32-Regelung und Sicherheitslogik |
| `pc-app/` | AP D: PC-App (Python, PySide6) |
| `simulation/` | AP F: MATLAB/Simulink-Modelle |
| `messungen/` | AP E: Messprotokolle, Rohdaten, Auswertung |
| `bericht/` | AP E: Bericht und Präsentation |
| `beschaffung/` | Stückliste und Budget (höchstens 50 € pro Person) |
| `ki/` | Wiederverwendbare Prompts für KI-Chats |

## Zuerst lesen

1. `docs/PROJEKTPLAN.md`: Phasen, Arbeitspakete, Meilensteine
2. `docs/ROLLEN.md`: Wer macht was (5 Rollen)
3. `docs/ARBEITSWEISE.md`: Git-Regeln und Teamrhythmus
4. `docs/SCHNITTSTELLEN.md` und `docs/SICHERHEIT.md`: Die Dateien, die alle Bereiche verbinden
5. `docs/KI_NUTZUNG.md`: So nutzt du Claude, ChatGPT oder Gemini mit diesem Repo

## KI-Regeln

Alle KI-Werkzeuge folgen `AGENTS.md`. Das gilt für Claude Code, Codex, Cursor und Copilot automatisch. Für Chats im Browser siehe `docs/KI_NUTZUNG.md`.

## Offene Entscheidungen

Siehe `docs/ENTSCHEIDUNGEN.md`.

## Gemeinsame Links

- Stundenerfassung: TODO
- Gemeinsame Cloud für große Dateien: TODO
- Team-Chat: TODO
