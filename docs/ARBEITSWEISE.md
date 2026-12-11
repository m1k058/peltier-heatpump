# Arbeitsweise im Team

## Rhythmus

- Wöchentlicher Team-Termin. Danach steht ein kurzes Protokoll in `docs/protokolle/` (Vorlage: `_vorlage.md`, Dateiname `JJJJ-MM-TT_team.md`).
- Termine mit der Betreuerin bzw. dem Betreuer werden genauso protokolliert (`JJJJ-MM-TT_betreuung.md`).
- Stunden trägt jede Person selbst in die gemeinsame Tabelle ein (Link im README). Wöchentlicher Abgleich gegen die 150 h pro Person.

## Git in Kurzform

```
git clone <URL>
cd modellhaus-waermepumpe
git pull                                    # vor jeder Arbeitssitzung
git switch -c firmware/pi-regler            # eigener Branch pro Aufgabe
# ... arbeiten ...
git add firmware/src/regler.cpp             # gezielt hinzufügen, nicht blind alles
git commit -m "[firmware] PI-Regler: Anti-Windup ergänzt"
git push -u origin firmware/pi-regler       # danach Pull Request öffnen
```

## Regeln

1. **`main` läuft immer.** Niemand pusht direkt auf `main`, alles geht über einen Pull Request.
2. **Branch-Name** `<ordner>/<kurzbeschreibung>`, **Commit-Nachricht** `[ordner] Was geändert wurde`.
3. **Eigener Ordner:** Im eigenen Bereich darfst du deinen Pull Request selbst zusammenführen. Bei Änderungen an `docs/SCHNITTSTELLEN.md`, `docs/SICHERHEIT.md` oder `AGENTS.md` müssen die betroffenen APs im Pull Request zustimmen.
4. **Klein committen.** Lieber oft und klein als einmal pro Woche alles.
5. **Gesperrt für Fremde:** Fremde Ordner nicht ändern. Fehler dort als Issue oder im Chat melden.

## Dateien, die sich nicht zusammenführen lassen

Simulink-Modelle (`.slx`), CAD-Dateien und Office-Dokumente sind Binärdateien. Git kann Änderungen daran nicht verschmelzen.

- Pro Modell oder Datei bearbeitet immer nur **eine** Person. Sag es kurz im Chat („ich bearbeite `haus.slx`“), bevor du anfängst.
- CAD: nur Exporte (STEP, STL, PDF) ins Repo, keine nativen Cloud-Dateien.
- Dateien über 10 MB gehören nicht ins Repo. Sie liegen in der gemeinsamen Cloud, der Link steht im README des Ordners.
- Kleine, lokale Dateien, die niemand sonst braucht: in einen Ordner `_lokal/` legen (wird von Git ignoriert).

## Definition von „fertig“ für eine Aufgabe

- Läuft oder ist getestet, und im Pull Request steht, wie getestet wurde.
- Schnittstellen und Sicherheitsdokument passen zum Stand.
- Offene Punkte sind als `TODO(Name)` oder als Issue sichtbar.
