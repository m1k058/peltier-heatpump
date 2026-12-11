# AGENTS.md – Regeln für alle KI-Assistenten im Projekt

Gilt für jedes KI-Werkzeug (Claude, ChatGPT, Gemini, Copilot, Cursor …) und für alle im Team. Das ist die **einzige** Quelle für KI-Regeln. Änderungen nur per Pull Request.

## Das Projekt in Kürze

- Bachelorprojekt HAW Hamburg: **Modellhaus mit emulierter Wärmepumpe**. Peltier-Elemente heizen und kühlen das Modellhaus. Ein ESP32 regelt sie so, dass sie sich wie eine echte Wärmepumpe verhalten (Heizkurve, PI-Regler, Modulation, Taktsperre, Abtauen). Eine PC-App bedient, zeigt an und loggt.
- Parallel: Simulation einer **realen** Wärmepumpe in MATLAB/Simulink, später Vergleich mit den Messungen.
- Team 3–5 Personen, je 150 h, höchstens 50 € Budget pro Person, ca. 10 Wochen, unbenotet. Plan und Meilensteine: `docs/PROJEKTPLAN.md`.
- **Die Hardware hat keinen Kältemittelkreislauf.** Verdichter, Verdampfer, Expansionsventil, Überhitzung usw. gehören nur in die Simulation der realen Wärmepumpe. Hardware und Firmware kennen nur Peltier, H-Brücke, Lüfter und Sensoren.

## Grundregeln für KI-Assistenten

1. **Ein Arbeitspaket pro Sitzung.** Frage zu Beginn, in welchem AP die Person arbeitet (Tabelle unten). Ändere nur Dateien im Ordner dieses APs. Fremde Ordner nur lesen.
2. **Geteilte Dateien nur auf ausdrückliche Anweisung ändern:** `docs/SCHNITTSTELLEN.md`, `docs/SICHERHEIT.md`, `AGENTS.md`. Schlage stattdessen den Änderungstext vor und weise darauf hin, dass das Team informiert werden muss.
3. **Nichts erfinden.** Keine Pinnummern, Grenzwerte, Datenblattwerte, Bauteiltypen oder Messwerte raten. Fehlt eine Angabe, schreibe `TODO(Name): …` und frage nach. Jeder Zahlenwert braucht eine Quelle (Datenblatt mit Seite, Messdatei oder Rechnung).
4. **Einheiten immer mitführen** (Konventionen unten). Bei jeder Rechnung eine Einheitenprobe zeigen.
5. **Sicherheit vor Funktion.** Schutzfunktionen (Klixon, Strom- und Temperaturgrenzen, Lüfterüberwachung) nie umgehen, abschwächen oder nur in Software lösen. Grenzwerte stehen ausschließlich in `docs/SICHERHEIT.md`.
6. **Klein und nachvollziehbar.** Lieber kleine Änderungen mit kurzer Erklärung als große Umbauten. Nenne Annahmen ausdrücklich.
7. **Prüfen, bevor du etwas behauptest.** Führe Code und Tests aus, wenn möglich. Sage klar, was du nicht testen konntest.
8. **Keine Geheimnisse im Repo.** WLAN-Passwörter, Zugangsdaten und Tokens gehören in `secrets.h` bzw. `.env` (beide in `.gitignore`).
9. **Keine zerstörerischen Aktionen ohne Rückfrage:** Dateien löschen oder umbenennen, `git push --force`, `git reset --hard`, Branches löschen. Nie direkt auf `main` pushen.

## Konventionen

- **Einheiten:** SI. Temperaturen in °C, Temperaturdifferenzen in K. Spannung V, Strom A, Leistung W, Energie J (im Bericht auch Wh/kWh), Zeit s bzw. ms.
- **Vorzeichen:** Wärmeleistung ins Haus positiv (Heizen), Wärmeentzug negativ (Kühlen). *Vorschlag, im Team bestätigen.*
- **Namen:** `Größe_Ort_Einheit`, z. B. `T_room_C`, `I_peltier_A`, `P_el_W`, `fan_rpm`. Signalnamen stehen verbindlich in `docs/SCHNITTSTELLEN.md`.
- **Sprache:** Dokumentation, Kommentare, Commit-Nachrichten und Issues auf Deutsch. Code-Bezeichner (Variablen, Funktionen, Signalnamen) auf Englisch. Dateinamen ohne Umlaute und Leerzeichen.
- **Zahlenformat in Dateien:** Dezimalpunkt, UTF-8, Zeitstempel nach ISO 8601, CSV mit Komma als Trennzeichen.
- **COP:** Immer mit Definition (`COP_heat = Q_heat / P_el`) und Randbedingungen (Temperaturen) angeben. Der COP des Peltier-Aufbaus ist nicht ohne Hinweis mit dem einer echten Wärmepumpe vergleichbar.

## Ordner und Zuständigkeiten

| Ordner | AP | Inhalt | Verantwortlich |
|---|---|---|---|
| `mechanik/` | A | CAD-Exporte, Zeichnungen, Kenngrößen des Modellhauses | Rolle 1 |
| `leistungsteil/` | B | Schaltplan, Layout (KiCad), Leistungselektronik | Rolle 2 |
| `firmware/` | C | ESP32: Regelung, Zustandsautomat, Sicherheitslogik | Rolle 3 |
| `pc-app/` | D | PC-App (Python, PySide6): Bedienung, Telemetrie, Logging | Rolle 4 |
| `simulation/` | F | MATLAB/Simulink: reale Wärmepumpe, Peltier-Modell, Haus | Rolle 5 |
| `messungen/` | E | Messprotokolle, Rohdaten, Auswertung | Rolle 4 (Messleitung), alle messen |
| `bericht/` | E | Bericht und Präsentation (Abbildungen, Quellen) | Rolle 1 führt zusammen, Kapitel je AP |
| `beschaffung/` | alle | Stückliste und Budget | Rolle 1 |
| `docs/` | alle | Schnittstellen (Rolle 3), Sicherheit (Rolle 2), Architektur, Plan, Protokolle | alle |
| `ki/` | alle | Wiederverwendbare Prompts für KI-Chats | alle |

## Arbeitsweise im Repo (Kurzfassung)

- Eigener Branch pro Aufgabe: `<ordner>/<kurzbeschreibung>`, z. B. `firmware/pi-regler`. Änderung über Pull Request nach `main`.
- Commit-Nachricht: `[ordner] Was geändert wurde`, z. B. `[firmware] PI-Regler: Anti-Windup ergänzt`.
- Änderungen an `docs/SCHNITTSTELLEN.md` oder `docs/SICHERHEIT.md` brauchen die Zustimmung der betroffenen APs im Pull Request.
- Details: `docs/ARBEITSWEISE.md`. Nutzung der KI-Werkzeuge: `docs/KI_NUTZUNG.md`.

## Befehle

Build-, Test- und Startbefehle werden nach den Entscheidungen in `docs/ENTSCHEIDUNGEN.md` im README des jeweiligen Ordners eingetragen. Bis dahin: nicht raten, nachfragen.
