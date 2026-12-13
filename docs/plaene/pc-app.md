# Teilplan PC-App und Steuerung (Jalal)

> Alles hier sind Vorschläge. Sprache, Framework und Gestaltung wählt Jalal frei und stellt seine Ideen im Team vor.

## Ziel

Eine grafische App, die sich anfühlt wie die Bedienung einer echten Wärmepumpe. Die App ist nur ein Bedienteil: Sie sendet Sollwerte und Betriebsarten, umgeht keine Schutzfunktionen, und der Controller regelt auch ohne sie.

## Vorschläge zur Oberfläche

- **Links oben:** Bedienfeld wie bei Home Assistant für die „echte Wärmepumpe“: Soll-Raumtemperatur, Betriebsart, aktuelle Werte.
- **Links darunter, deutlich abgetrennt:** Funktionen, die nur das Modell betreffen (Modi, Skalierung, Testfunktionen).
- **Rechts:** Temperaturverläufe aller Fühler, Leistung, COP.
- Optional: kleine Skizze des Modells mit Messpunkten, an denen die aktuellen Temperaturen stehen, evtl. mit Darstellung des Wasserflusses.

## Bedienmodi

1. App schickt nur einen anderen Sollwert, der Controller macht den Rest.
2. App überschreibt Heizkurve und Parameter im Controller.
3. Umschalten zwischen realer und virtueller Außentemperatur.
4. Darstellung im Modellmaßstab oder hochskaliert auf eine echte Wärmepumpe.

## Anzeige

Vorlauf, Rücklauf, Raum- und Außentemperatur, virtuelle Stromaufnahme `P_el_W`, Wärmeleistung, COP mit Definition (`COP_heat = Q_heat / P_el`), Betriebsmodus.

## Aufgaben

| Bis | Aufgabe |
|---|---|
| 21.12.2026 (M1) | Sprache und Framework wählen, Protokoll-Entwurf mit Michał |
| Januar | App mit simulierten Daten (ohne Controller), Ideen im Team vorstellen |
| 01.03.2027 (M3) | App am echten Controller über USB, Live-Anzeige und CSV-Logging laufen |
| 15.03.2027 (M4) | Alle Modi, Modellskizze, ggf. WLAN |

## Liefert an

- Simulation: CSV-Logs nach den Konventionen in `AGENTS.md`

## Braucht von

- Firmware: Protokoll und Liste der Größen
- Simulation: Hinweise, welche Größen für den Vergleich geloggt werden müssen
