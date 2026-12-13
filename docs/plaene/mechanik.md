# Teilplan Modellhaus und Hydraulik (Salar)

> Alles hier sind Vorschläge. Salar entscheidet und begründet selbst.

## Ziel

Ein geschlossenes, gut gedämmtes Haus mit bekannter Heizlast und ein dichter Wasserkreis, der die Wärme vom Peltier-Wasserblock zum Radiator im Haus bringt. **Dieser Bereich steht am Anfang der Kette:** Aus Größe und Heizlast folgt die Auswahl von Peltiers, Radiator und Elektronik.

## Vorschlag Aufbau

- Holzbrett als Grundplatte.
- Darauf ein vollständig geschlossenes Haus aus Dämmplatten (XPS oder Styropor), mit Isolierband verklebt, ggf. mit Stiften oder Nägeln verstärkt.
- **Eine Durchführung** („Interface-Loch“) für: 2 Schläuche (Vor- und Rücklauf zum Radiator), Versorgungskabel für den Radiatorlüfter, 1 bis mehrere Temperaturfühler.
- Im Haus: Radiator mit PC-Lüfter, Speichermasse (z. B. Wasserflaschen), damit das Haus träge reagiert wie ein echtes Haus.
- Außen: Peltiers zwischen Wasserblock (Heißseite) und CPU-Kühlern (Kaltseite), Pumpe mit Reservoir.
- Mehrere Räume sind optional, Salar entscheidet.

## Vorschlag Größe (zum Gegenrechnen)

Annahmen: Innenmaß ca. 50 × 40 × 30 cm (60 l), XPS-Platten 1250 × 600 mm mit λ = 0,034 W/(m·K) ([Quelle: Hornbach, WLS 034](https://www.hornbach.de/p/precit-300-g-xps-hartschaumplatte-glatte-kante-wls-034-1250-mm-x-600-mm-x-30-mm-pack-10-5-m/5097832/)), Temperaturdifferenz innen–außen ΔT = 15 K.

- Fläche innen: A = 2 · (0,5 · 0,4 + 0,5 · 0,3 + 0,4 · 0,3) m² ≈ 0,94 m²
- Wand 30 mm: U = λ/d = 0,034 W/(m·K) / 0,03 m ≈ 1,13 W/(m²·K)
- Wärmeverlust: Q = U · A · ΔT ≈ 1,13 · 0,94 · 15 W ≈ 16 W (bei 50 mm Wand ca. 10 W)
- Einheitenprobe: W/(m²·K) · m² · K = W ✓
- Annahme: 30 bis 50 % Zuschlag für Durchführung und Fugen, also **Heizlast ca. 15 bis 25 W**.

Das passt zu zwei Peltier-Elementen im Teillastbetrieb (z. B. TEC1-12706, Qmax 65 W laut [Conrad](https://www.conrad.de/de/p/tru-components-tec1-12706-peltier-element-15-v-6-4-a-65-w-l-x-b-x-h-40-x-40-x-3-8-mm-189115.html)). Die Größe ist so gewählt, dass 1 bis 2 Platten reichen. TODO(Salar): Preise mit Link prüfen und Größe ans Budget anpassen.

## Aufgaben

| Bis | Aufgabe |
|---|---|
| 21.12.2026 (M1) | Größe, Wandaufbau, Anzahl Räume festlegen. Heizlast UA in W/K und Wärmekapazität abschätzen. Mit Hedi Peltiers, Wasserblock, Radiator, Pumpe auswählen. Teile in die Stückliste. |
| 01.02.2027 (M2) | Haus und Wasserkreis gebaut, Dichtheit geprüft, Fühlerpositionen festgelegt |
| 01.03.2027 (M3) | Haus im Betrieb, UA durch Abkühlversuch gemessen |
| danach | Unterstützung bei Elektronik, Messungen, Außentest, Bericht |

## Liefert an

- Elektronik, Simulation, Firmware: Innenvolumen, Wandaufbau, UA in W/K, Wärmekapazität in J/K (Tabelle in `mechanik/README.md`)
- Firmware: Positionen und Anzahl der Temperaturfühler

## Leitfragen

- Wie viel Speichermasse, damit das Aufheizen Stunden statt Minuten dauert?
- Wie wird Kondenswasser bzw. Eis an der Kaltseite beim Test draußen (ca. 3 °C) aufgefangen?
- Wo sitzen Pumpe und Reservoir, damit Wasser nie auf die Elektronik tropfen kann?
