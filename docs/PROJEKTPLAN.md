# Projektplan

Stand: 13.12.2026 · Abgabeziel: 01.04.2027 · Jour fixe: montags 20:00 Uhr

Was gebaut wird, steht in `docs/IDEE.md`. Die Teilpläne pro Bereich stehen in `docs/plaene/`. Alle Bauteil- und Werkzeugnennungen sind Vorschläge, jeder Bereich entscheidet selbst.

## Rahmen

- 5 Personen, je ca. 150 h, also ca. 750 h im Team
- Budget 250 € (5 × 50 €), Beschaffung nur über die HAW
- Klausurphase Anfang Februar 2027, in der Zeit wenig Projektarbeit

## Ablauf

Die Auswahl läuft als Kette: Erst steht die Größe des Hauses, daraus folgt die Heizlast, daraus Peltiers, Wasserkreis und Leistungsteil, zuletzt die Steuerelektronik. Firmware, App und Simulation starten parallel ohne Hardware.

```
Mechanik: Größe, Heizlast ─┬─> Peltier, Wasserblock, Radiator, Pumpe ─> Leistungsteil, Netzteil ─> Steuerelektronik
                           └─> Simulation: Kennlinien ─> Firmware: WP-Modell ─> App
```

## Meilensteine

| Meilenstein | Datum (Jour fixe) | Ergebnis |
|---|---|---|
| M0 Konzept | Mo 14.12.2026 | Gesamtidee und Teilpläne im Team besprochen |
| M1 Bestellung | Mo 21.12.2026 | Größe und Heizlast fest, Bauteile gewählt, Stückliste mit Preisen fertig, Bestellung an die HAW weitergegeben (wenn möglich schon früher) |
| – | Feiertage, Januar | Firmware, App und Simulation am Schreibtisch ohne Hardware; Felix liefert erste Kennlinien |
| M2 Aufgebaut | Mo 01.02.2027 | Vor der Klausurphase: Haus und Wasserkreis gebaut, Elektronik aufgebaut und ohne Last geprüft. Muss noch nicht zusammen funktionieren. |
| – | Februar | Klausurphase, Puffer |
| M3 Funktionsfähig | Mo 01.03.2027 | Heizkurve regelt den Vorlauf, App zeigt Live-Daten und loggt, Hardware-Schutz getestet |
| M4 Erweitert und gemessen | Mo 15.03.2027 | Erweiterungen (Soll/Kann), Messreihen, Vergleich mit der Simulation |
| M5 Bericht | Mo 22.03.2027 | Auswertung fertig, Bericht im Entwurf |
| Abgabe | Do 01.04.2027 | Abgabe und Vorführung |

Hinweis: Der Test draußen bei Kälte braucht Winterwetter. Wenn es bis Anfang März nicht kalt genug ist, nutzen wir die virtuelle Außentemperatur.

## Verantwortung und Unterstützung

Jede Person ist für ihren Bereich verantwortlich. Geholfen wird übergreifend, vor allem wenn ein Bereich früh fertig ist.

| Bereich | Verantwortlich | Unterstützt von |
|---|---|---|
| Projektsteuerung | Felix, Michał | – |
| Modellhaus und Hydraulik | Salar | – |
| Elektronik | Hedi | Salar, Michał |
| Firmware | Michał | Hedi, Jalal, Felix |
| PC-App | Jalal | Michał, Felix |
| Simulation | Felix | – |

Mechanik und Elektronik sind voraussichtlich früh fertig. Danach helfen Salar und Hedi bei Inbetriebnahme, Messungen und Bericht.

## Beschaffung

- Elektronik möglichst bei **einem** Lieferanten (Vorschlag: Reichelt oder Conrad), damit es eine Bestellung über die HAW ist.
- Dämmplatten, Holz, Klebeband aus dem Baumarkt.
- Wasserkühlungsteile (Wasserblock, Radiator, Pumpe) gibt es bei Reichelt und Conrad vermutlich kaum. TODO(Michał): bei der HAW klären, welche Shops sonst erlaubt sind.
- Private Teile (Labornetzteil, PC-Netzteil, Display) sind nur Notlösung. Lieber extra bestellen.
- Budget gut ausschöpfen, aber nicht überschreiten. Jeder Preis mit Link in `beschaffung/STUECKLISTE.md`.

## Risiken

| Risiko | Gegenmaßnahme |
|---|---|
| Bestellung dauert über die Feiertage | Bestellung bis spätestens 21.12., Software-Arbeit ohne Hardware vorziehen |
| Wasserkühlungsteile nicht beim Hauptlieferanten | Früh klären, welche Shops die HAW akzeptiert |
| Peltier überhitzt bei Ausfall von Lüfter oder Pumpe | Hardware-Schutz, Ausfallerkennung, erste Inbetriebnahme ohne Last (`docs/SICHERHEIT.md`) |
| Undichter Wasserkreis | Dichtheitsprüfung vor dem Einschalten, Elektronik getrennt und oberhalb vom Wasser |
| Kondenswasser oder Eis an der Kaltseite beim Test draußen | Auffangwanne, Elektronik geschützt, ggf. Abtauen als Funktion |
| Kein Winterwetter für den Außentest | Virtuelle Außentemperatur als Ersatz |
| Klausurphase bremst | Bauen vor Februar, Funktionsfähigkeit erst Anfang März |
| Scope wächst | Muss/Soll/Kann-Liste in `docs/IDEE.md`, „Kann“ zuerst streichen |
| Ungleiche Mitarbeit | Wöchentliches Protokoll pro Person, gegenseitige Unterstützung |

## Offene Punkte

1. TODO(Michał): Betreuung und Präsentationstermin bestätigen.
2. TODO(Michał): Welche Shops akzeptiert die HAW-Beschaffung?
3. TODO(Felix, Michał): Modelltiefe des WP-Modells auf dem Controller abstimmen.
4. TODO(alle): Was ist im Labor oder MakerSpace schon vorhanden?
