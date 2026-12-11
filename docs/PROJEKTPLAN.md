# Projektplan: Modellhaus mit emulierter Wärmepumpe (Basis-Version)

Stand: 11.11.2026 · Basis: Info-Veranstaltung Bachelorprojekte (EuI/REE, Prof. Hensel)

Diese Datei ist die Repo-Fassung des Projektplans. Änderungen am Plan hier machen und im Pull Request begründen.

## Rahmenbedingungen (aus HAW-Info)

- Teamgröße 3–5 Studierende (Ziel: 4), nie weniger als 3
- Aufwand 150 h pro Person (ca. 1 Monat Vollzeit)
- Budget höchstens 50 € pro Person, Beschaffung nur über die HAW (keine Kostenerstattung)
- Bewertung unbenotet (bestanden / nicht bestanden)
- Keine feste Abgabefrist nach Anmeldung, Termine werden mit Betreuer/in abgestimmt
- Anmeldung über das Formular des Prüfungsamts an die Betreuerin bzw. den Betreuer

Gesamtaufwand im Team: ca. 600 h bei 4 Personen.

## Phasen (ca. 10 Wochen, Wochen ab Anmeldung)

| Phase | Wochen | Inhalt | Ergebnis |
|---|---|---|---|
| 0 Start | W1 | Team bilden, Thema festlegen, Betreuer/in finden, Anmeldung | Angemeldetes Projekt |
| 1 Konzept | W2–3 | Anforderungen, Systemskizze, Stückliste mit Preisen, Budgetcheck, Rollen, Risiken | Freigegebenes Konzept (M1) |
| 2 Aufbau | W3–7 | Arbeitspakete parallel (siehe unten) | Funktionstest Leistungsteil (M2), integrierter Betrieb (M3) |
| 3 Test | W8–9 | Messreihen: Heizen/Kühlen, Kennlinie, COP, Wärmeverlust UA, Vergleich mit Modell | Messdaten und Auswertung |
| 4 Abschluss | W9–10 | Dokumentation, Präsentation, Demo, Abgabe nach Absprache | Abgeschlossenes Projekt |

## Arbeitspakete

| AP | Ordner im Repo | Inhalt | Vorschlag Verantwortung |
|---|---|---|---|
| A Mechanik | `mechanik/` | Modellhaus, Dämmung, Kühlerstand, Lüfter und Auffangwanne, CAD | Rolle 1 |
| B Leistungsteil | `leistungsteil/` | Peltiers, H-Brücke, LC-Filter, INA226, Klixon, Netzteil, Sicherungen | Rolle 2 |
| C Firmware | `firmware/` | ESP32: Heizkurve, PI-Regler, Modulation, Taktsperre, Abtauen, Sicherheitslogik | Rolle 3 |
| D Software | `pc-app/` | PC-App (Python, PySide6), Telemetrie, Steuerung, Logging | Rolle 4 |
| E Doku und Test | `messungen/`, `bericht/` | Messprotokolle, Bericht, Präsentation, Projektmanagement | Alle; Messleitung Rolle 4, Berichtszusammenführung und Organisation Rolle 1 |
| F Simulation | `simulation/` | MATLAB/Simulink: reale Wärmepumpe, Peltier-Modell, Haus, Vergleich mit Messungen | Rolle 5 |

Hinweis: Die Rollen und ihre Begründung stehen in `docs/ROLLEN.md`. Die Zuordnung ist nur ein Vorschlag und hängt davon ab, wer welche Stärken hat.

Hinweis zur Repo-Fassung: Die Simulation in MATLAB/Simulink ist im Basisplan noch kein eigenes Arbeitspaket. Hier ist sie als AP F mit eigener Rolle vorgeschlagen (Bestätigung in `docs/ENTSCHEIDUNGEN.md`, Nr. 2).

## Scope-Priorisierung

- **Must:** Peltier heizt und kühlt mit Stromregelung, Klixon-Schutz, Temperaturmessung, Bedienung und Anzeige, Heizkurve mit PI-Regler
- **Should:** Taktsperre, Abtauen, Telemetrie in der PC-App, COP-Auswertung
- **Could:** Solarthermie, §14a und SG-Ready-Simulation, Klimakammer, Außenkühler-Abtauung

Bei Zeitdruck wird das Could zuerst gestrichen, nicht das Must.

## Meilensteine

- **M1 (Ende W3):** Konzept und Stückliste freigegeben, Betreuer/in hat zugestimmt
- **M2 (Ende W5):** Leistungsteil ohne Last getestet, Strombegrenzung und Klixon-Abschaltung funktionieren
- **M3 (Ende W7):** Modell heizt und kühlt im Betrieb, Regelung läuft über ESP32 und PC-App
- **M4 (Ende W9):** Messreihen abgeschlossen
- **M5 (W10):** Abgabe und Präsentation

## Risiken

| Risiko | Gegenmaßnahme |
|---|---|
| Peltier überhitzt bei Lüfterausfall | Klixon in Hardware, Drehzahlüberwachung, Test zuerst ohne Last |
| Budget über 50 € pro Person | Stückliste früh prüfen, Labor-Bestand nutzen, mit Betreuer klären |
| Beschaffung über HAW dauert zu lange | Bestellung in W2 anstoßen, Alternativen für Netzteil und Sensorik vorhalten |
| Kondensation im Modell | Dämmung, Feuchtesensor oder Taupunkt-Prüfung, Auffangwanne |
| Scope wächst (Solar, Klimakammer) | Could-Liste, Entscheidung im M1 festhalten |
| Teamausfall oder ungleiche Mitarbeit | Wöchentlicher Team-Termin, Stundenerfassung, klare APs |
| Zeitaufwand 150 h pro Person wird überschritten | Wöchentliche Stundenkontrolle, Puffer in W9 |

## Offene Punkte zur Klärung

1. Betreuer/in finden und Konzept absprechen
2. Budget prüfen: Peltier, H-Brücke, Netzteil, Drossel, Elko, Sensorik, Lüfter, Kühler, Dämmung gegen 50 € pro Person (siehe `beschaffung/STUECKLISTE.md`)
3. Welche Teile sind im HAW-Labor oder MakerSpace schon vorhanden?
4. Abgabetermin und Präsentationstermin mit Betreuer/in abstimmen
