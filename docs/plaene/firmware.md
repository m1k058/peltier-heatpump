# Teilplan Firmware (Michał)

> Alles hier sind Vorschläge.

## Ziel

Der Mikrocontroller misst, rechnet ein Wärmepumpenmodell, regelt den Vorlauf nach Heizkurve und gibt die Werte einer virtuellen Wärmepumpe aus. Er arbeitet **autark**: Ohne App regelt er mit den letzten Sollwerten weiter. Die Sicherheitslogik hat Vorrang vor Regler, Bedienteil und PC-Befehlen.

## Vorschläge

- Mikrocontroller: ESP32 (frei wählbar).
- **Regelung:** Heizkurve macht aus der Außentemperatur die Soll-Vorlauftemperatur, ein Regler stellt den Peltier-Strom.
- **WP-Modell:** rechnet aus Außen- und Vorlauftemperatur und Wärmeleistung den COP und die virtuelle Stromaufnahme `P_el_W`. Modelltiefe (Gütegrad × Carnot oder Kennfeld aus Datenblatt) mit Felix abstimmen, eingestellt nach seinen Simulationsergebnissen.
- **Außentemperatur:** gemessen an der Kaltseite. Erweiterung: virtuelle Außentemperatur, per App umschaltbar.
- **Skalierung:** Werte im Modellmaßstab und hochskaliert auf eine echte Wärmepumpe.
- **Funktionen:** Muss = Heizkurve und Vorlaufregelung. Soll = Taktsperre bzw. Mindestlaufzeit, Modulation. Kann = Abtauen, SG-Ready, Warmwasser.
- **Bedienteil:** Segment-Display (ca. 2 × 8 Zeichen) plus Drehregler oder Knöpfe, damit es wie ein WP-Regler aussieht. TODO(Michał): Displaytyp festlegen, privates Display nur als Notlösung.
- **Verbindung:** erst USB-Seriell, später WLAN.

## Aufgaben

| Bis | Aufgabe |
|---|---|
| 21.12.2026 (M1) | Mikrocontroller, Display, Bedienelemente wählen und in die Stückliste. Protokoll-Entwurf mit Jalal. |
| Januar | Firmware am Schreibtisch: Heizkurve, WP-Modell mit simulierten Messwerten, Protokoll, Bedienteil |
| 01.02.2027 (M2) | Sensoren und Stellglied auf der echten Hardware angesprochen |
| 01.03.2027 (M3) | Vorlauf wird nach Heizkurve geregelt, Sicherheitslogik getestet, App verbunden |
| 15.03.2027 (M4) | Soll- und Kann-Funktionen, virtuelle Außentemperatur, WLAN |

## Liefert an

- PC-App: Protokoll (Befehle, Telemetrie, Takt) und Liste der Größen mit Einheiten
- Simulation: Messdaten für den Vergleich

## Braucht von

- Elektronik: Pinbelegung, Sensoren, Stellglied, Grenzwerte
- Simulation: Kennlinien für das WP-Modell und die Skalierung
