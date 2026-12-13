# AGENTS.md – Regeln für alle KI-Assistenten im Projekt

Gilt für jedes KI-Werkzeug (Claude, ChatGPT, Gemini, Copilot, Cursor …) und für alle im Team. Änderungen nur per Pull Request.

## Das Projekt in Kürze

- Bachelorprojekt HAW Hamburg: **Modellhaus mit emulierter Wärmepumpe**. Peltier-Elemente heizen und kühlen das Modellhaus, ein Mikrocontroller regelt sie wie eine echte Wärmepumpe, eine PC-App bedient und loggt.
- Parallel: Simulation einer **realen** Wärmepumpe in MATLAB/Simulink, später Vergleich mit den Messungen.
- 5 Personen, je 150 h, höchstens 50 € Budget pro Person, Abgabeziel 01.04.2027. Grundidee: `docs/IDEE.md`.
- **Die Hardware hat keinen Kältemittelkreislauf.** Verdichter, Verdampfer, Expansionsventil usw. gibt es nur in der Simulation.
- Bauteile sind **noch nicht festgelegt**. Jeder Bereich recherchiert selbst und begründet seine Wahl.

## Bereiche

| Ordner | Bereich | Wer |
|---|---|---|
| `mechanik/` | Modellhaus und Hydraulik | Salar |
| `elektronik/` | Elektronik und Leistungsteil | Hedi |
| `firmware/` | Mikrocontroller-Firmware | Michał |
| `pc-app/` | PC-App und Steuerung | Jalal |
| `simulation/` | MATLAB/Simulink | Felix |
| `beschaffung/`, `docs/` | gemeinsam | alle |

## Regeln

1. **Ein Bereich pro Sitzung.** Frage zu Beginn, in welchem Bereich die Person arbeitet. Ändere nur Dateien in diesem Ordner, andere Ordner nur lesen.
2. **`docs/SICHERHEIT.md` und `AGENTS.md` nur auf ausdrückliche Anweisung ändern.** Sonst Änderungstext vorschlagen und auf das Team hinweisen.
3. **Nichts erfinden.** Keine Pinnummern, Grenzwerte, Datenblattwerte oder Messwerte raten. Fehlt etwas, `TODO(Name): …` schreiben und nachfragen. Jeder Zahlenwert braucht eine Quelle.
4. **Einheiten immer mitführen**, bei Rechnungen eine Einheitenprobe zeigen.
5. **Sicherheit vor Funktion.** Schutzfunktionen nie umgehen, abschwächen oder nur in Software lösen.
6. **Klein und nachvollziehbar.** Kleine Änderungen mit kurzer Erklärung, Annahmen ausdrücklich nennen.
7. **Prüfen, bevor du etwas behauptest.** Sag klar, was du nicht testen konntest.
8. **Keine Geheimnisse im Repo.** Passwörter und Tokens gehören in `secrets.h` bzw. `.env` (in `.gitignore`).
9. **Keine zerstörerischen Aktionen ohne Rückfrage** (löschen, umbenennen, `git push --force`, `git reset --hard`). Nie direkt auf `main` pushen.

## Konventionen

- **Einheiten:** SI. Temperaturen in °C, Differenzen in K, Spannung V, Strom A, Leistung W, Zeit s bzw. ms.
- **Namen:** `Größe_Ort_Einheit`, z. B. `T_room_C`, `I_peltier_A`, `P_el_W`.
- **Sprache:** Doku, Kommentare und Commits auf Deutsch, Code-Bezeichner auf Englisch. Dateinamen ohne Umlaute und Leerzeichen.
- **Dateien:** Dezimalpunkt, UTF-8, ISO-8601-Zeitstempel, CSV mit Komma.
- **COP** immer mit Definition (`COP_heat = Q_heat / P_el`) und Temperaturen angeben. Der Peltier-COP ist nicht direkt mit einer echten Wärmepumpe vergleichbar.
- **Git:** Branch `<ordner>/<kurzbeschreibung>`, Commit `[ordner] Was geändert wurde`, Pull Request nach `main`.
