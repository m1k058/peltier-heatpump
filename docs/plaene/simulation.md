# Teilplan Simulation (Felix)

> Alles hier sind Vorschläge. Vorbild-Wärmepumpe, Software und Modelltiefe wählt Felix frei.

## Ziel

Eine **reale** Wärmepumpe simulieren und damit zwei Dinge liefern:

1. **Früh:** Kennlinien und Verläufe, nach denen die Emulation auf dem Controller eingestellt wird.
2. **Am Ende:** Validierung, ob das Emulationsmodell so läuft wie die Simulation.

## Vorschläge

- Vorbild: eine Luft-Wasser-Wärmepumpe mit öffentlich verfügbarem Datenblatt.
- Software: frei (MATLAB/Simulink oder die Software, die Felix von der Arbeit kennt).
- Kennlinien für die Firmware, z. B. COP und `P_el_W` über Außen- und Vorlauftemperatur, Heizkurve, Takt- und Anlaufverhalten.
- Skalierung echtes Haus ↔ Modellhaus gemeinsam mit Michał festlegen.
- Vergleich (Arbeitshypothese): gleiches Szenario (Außentemperaturverlauf, Heizkurve) in Simulation und Modell, Verläufe von Vorlauftemperatur, `P_el_W` und COP vergleichen. Wenn Felix eine bessere Idee hat, gern.
- Wichtig: Kalibrieren und Validieren mit **unterschiedlichen** Szenarien, sonst bestätigt der Vergleich nur die eigene Einstellung.

## Aufgaben

| Bis | Aufgabe |
|---|---|
| 21.12.2026 (M1) | Vorbild-WP und Software wählen, Modelltiefe mit Michał abstimmen |
| Januar | Erste Kennlinien für die Firmware liefern |
| 01.03.2027 (M3) | Vergleichsszenario festgelegt, Simulation läuft damit |
| 15.03.2027 (M4) | Vergleich mit Messungen ausgewertet |

## Liefert an

- Firmware: Kennlinien und Parameter für das WP-Modell
- Mechanik (optional): Abschätzung von Aufheizzeit und Heizlast des Modellhauses
- Bericht: Vergleich Simulation ↔ Emulation

## Braucht von

- Mechanik: UA und Wärmekapazität des Hauses
- PC-App bzw. Firmware: Messdaten als CSV
