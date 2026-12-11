# Rollen im Team (5 Personen)

Vorschlag für den Kickoff. Die Rollen sind nach Arbeitspaketen geschnitten, nicht nach Personen. Namen werden eingetragen, nachdem das Team seine Stärken besprochen hat. Gesamtaufwand: 5 × 150 h = 750 h.

## Übersicht

| Rolle | Name | Arbeitspaket und Ordner | Zusatzverantwortung | Stellvertretung |
|---|---|---|---|---|
| 1 Mechanik und Organisation | TODO | AP A, `mechanik/` | Beschaffung und Budget (`beschaffung/`), Protokolle, Stundenübersicht, Kontakt zur Betreuung, Bericht zusammenführen | alle (Springer beim Aufbau) |
| 2 Leistungsteil und Sicherheit | TODO | AP B, `leistungsteil/` | Sicherheitsverantwortung: Besitzer von `docs/SICHERHEIT.md`, gibt jede Inbetriebnahme frei | Rolle 3 |
| 3 Firmware und Schnittstellen | TODO | AP C, `firmware/` | Besitzer von `docs/SCHNITTSTELLEN.md` | Rolle 2 |
| 4 PC-App und Messtechnik | TODO | AP D, `pc-app/`, dazu `messungen/` | Messleitung in W8–9: Logging, Messprotokolle | Rolle 5 |
| 5 Simulation | TODO | AP F, `simulation/` | Vergleich Modell und Messung, COP-Auswertung | Rolle 4 |

Zusätzlich: **Repo-Admin** ist, wem das Repo gehört. Diese Person lädt das Team ein, richtet den Schutz für `main` ein und pflegt `.github/`.

## Warum diese Aufteilung?

- **Rollen 2 und 3 sind der kritische Pfad.** Strombegrenzung, Klixon-Abschaltung und Pinbelegung (Meilenstein M2, Ende W5) funktionieren nur, wenn Leistungsteil und Firmware früh zusammen arbeiten. Deshalb sind sie gegenseitige Stellvertretung und setzen sich in W3 zusammen, um `docs/SCHNITTSTELLEN.md` zu füllen.
- **Rollen 4 und 5 können sofort starten**, ohne auf Hardware zu warten (PC-App mit Testdaten, Simulation). Damit die Integration nicht erst in W7 scheitert, liefert die Firmware früh eine Test-Telemetrie nach dem Protokoll aus `SCHNITTSTELLEN.md`.
- **Rolle 1 hat die Spitze beim Aufbau in W3–5** und danach Kapazität für Organisation, Messungen und den Bericht. Die Bestellung muss in W2 angestoßen werden, weil die Beschaffung über die HAW dauert.
- **Sicherheit und Schnittstellen haben je eine Besitzerin oder einen Besitzer.** Änderungen dort laufen immer über deren Zustimmung im Pull Request.

## Gemeinsam

- Aufbau und Messreihen (W8–9) machen alle gemeinsam.
- Jede Person schreibt das Berichtskapitel zu ihrem Arbeitspaket. Rolle 1 führt zusammen.
- Das Protokoll im Team-Termin schreibt reihum eine andere Person.
- Wöchentlich: Stunden abgleichen. Ist die Last ungleich, werden Aufgaben umverteilt, nicht Stunden schöngerechnet.

## Fragen an das Team zur Besetzung

- Wer hat Erfahrung mit Simulink und MATLAB?
- Wer hat Erfahrung mit Python und einer GUI (Qt/PySide)?
- Wer kann löten, kennt Schaltpläne oder hat schon Leistungselektronik gebaut?
- Wer hat Erfahrung mit ESP32 oder Mikrocontrollern in C/C++?
- Wer kennt CAD und Werkstatt (Dämmung, Aufbau)?
- Wer hat Lust auf Organisation und Kontakt zur Betreuung?
- Wer hat in welchen Wochen wenig Zeit (Klausuren, Praktikum)?
