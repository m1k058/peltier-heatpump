# Sicherheit – Schutzkonzept und Grenzwerte

Alle Grenzwerte stehen **nur hier**. Firmware, PC-App und Simulation übernehmen sie von hier. Kein Wert wird geraten: Er kommt aus dem Datenblatt (Quelle mit Seite eintragen) oder aus einer Messung.

## 1. Schutzebenen

Die Schutzfunktionen sind mehrstufig. Jede Ebene muss auch ohne die darüberliegende funktionieren.

| Ebene | Schutzmaßnahme | Zuständig |
|---|---|---|
| Hardware | Klixon (thermischer Schutzschalter) im Leistungspfad, Sicherungen im Netzteilkreis, Strombegrenzung | AP B |
| Firmware | Grenzwerte für Strom und Temperatur, Lüfterüberwachung, Watchdog, Fehlerzustand `FAULT` | AP C |
| PC-App | Zeigt Warnungen an und sendet nur Sollwerte. Sie kann keine Grenzwerte verändern. | AP D |

Regel: Die Hardware-Ebene schützt auch dann, wenn die Firmware hängt oder falsch programmiert ist.

## 2. Grenzwerte

| Größe | Wert | Quelle (Datenblatt mit Seite oder Messung) | Wirkung bei Überschreitung |
|---|---|---|---|
| `I_peltier_max_A` (Dauerstrom) | TODO | TODO | Strom begrenzen, bei Dauer `FAULT` |
| `V_peltier_max_V` | TODO | TODO | `FAULT` |
| `T_peltier_hot_max_C` | TODO | TODO | Peltier aus, `FAULT` |
| `T_peltier_cold_min_C` | TODO | TODO | Peltier aus |
| `T_klixon_C` (Auslösetemperatur) | TODO | Datenblatt Klixon | Hardware trennt den Leistungspfad |
| `fan_rpm_min` bei Betrieb | TODO | TODO | Peltier aus, `FAULT` (Lüfterausfall) |
| Taktsperre, Mindestpause | TODO s | TODO | Neustart erst nach Ablauf |
| Timeout PC-Verbindung | TODO s | TODO | Sicherer Zustand |

## 3. Inbetriebnahme-Reihenfolge

Aus dem Projektplan (Meilenstein M2): Das Leistungsteil wird zuerst ohne Last getestet, bevor Peltier-Elemente angeschlossen werden.

1. Netzteil und Sicherungen prüfen, noch ohne Last.
2. H-Brücke und LC-Filter ohne Peltier testen.
3. Strombegrenzung und Klixon-Abschaltung gezielt auslösen und beobachten.
4. Peltier mit Lüfter und Kühlkörper anschließen, zuerst mit niedrigem Strom.
5. Erst danach Regelung und PC-App im Zusammenspiel.

## 4. Weitere Risiken

- **Lüfterausfall:** Peltier überhitzt. Gegenmaßnahme: Klixon in Hardware, Drehzahlüberwachung, erster Test ohne Last.
- **Kondensation im Modellhaus:** Dämmung, Auffangwanne, Feuchtesensor oder Taupunkt-Prüfung (Entscheidung offen).
- **Netzspannung:** Arbeiten an Netzteil und Netzanschluss nur nach den Laborregeln der HAW und mit Freigabe durch die Laboraufsicht.

## 5. Regeln für KI-Assistenten

- Nie einen Grenzwert in Code oder Doku höher setzen, als er hier steht.
- Keine Schutzfunktion auskommentieren oder „zum Testen“ deaktivieren.
- Änderungen an dieser Datei nur nach ausdrücklicher Anweisung und mit Hinweis ans Team.
