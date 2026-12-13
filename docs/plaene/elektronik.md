# Teilplan Elektronik (Hedi)

> Alles hier sind Vorschläge. Hedi entscheidet und begründet selbst.

## Ziel

Peltiers stromgeregelt aus einer sicheren Versorgung betreiben, Pumpe und Lüfter versorgen, Temperaturen sowie Strom und Spannung messen, und einen Schutz bauen, der **auch ohne Software** abschaltet. Grenzwerte gehören nach `docs/SICHERHEIT.md`.

## Vorschläge

- **Netzteil:** Wunsch ist ein fertiges Netzteil mit normalem Netzstecker und 12 V Ausgang. Private Geräte von Michał (Labornetzteil Wanptek DPS3010U, Corsair-PC-Netzteil 350 W) nur als Notlösung, lieber extra bestellen.
- **Stromabschätzung:** Worst Case 2 × Imax 6,4 A = 12,8 A für zwei TEC1-12706 ([Conrad](https://www.conrad.de/de/p/tru-components-tec1-12706-peltier-element-15-v-6-4-a-65-w-l-x-b-x-h-40-x-40-x-3-8-mm-189115.html)), plus Pumpe und Lüfter. Bei 15 bis 25 W Heizlast laufen die Peltiers deutlich darunter. TODO(Hedi): mit Datenblattkurven nachrechnen.
- **Stellglied:** Heizen zuerst. Wenn Kühlen später kommen soll, ein Stellglied wählen, das umpolen kann.
- **Bedienteil am Gerät:** Display (Segment- oder LC-Display) plus Drehregler oder ca. 4 Knöpfe. Abstimmen mit Michał.
- **Schutz ohne Software:** z. B. Thermoschalter an der Heißseite, Sicherung, Ausfallerkennung für Lüfter und Pumpe.
- Lieferant möglichst Reichelt oder Conrad (eine Bestellung).

## Aufgaben

| Bis | Aufgabe |
|---|---|
| 21.12.2026 (M1) | Mit Salars Heizlast: Peltier, Netzteil, Stellglied, Strom- und Temperaturmessung, Schutz auswählen. Teile in die Stückliste. |
| Januar | Schaltplan, Grenzwerte mit Quelle in `docs/SICHERHEIT.md` vorschlagen |
| 01.02.2027 (M2) | Elektronik aufgebaut und ohne Last geprüft, Schutzabschaltung getestet |
| 01.03.2027 (M3) | Im Gesamtsystem in Betrieb |
| danach | Unterstützung bei Firmware, Messungen, Bericht |

## Liefert an

- Firmware: Pinbelegung, Sensortypen und Messbereiche, Stellgröße (z. B. PWM-Frequenz), Schutzkonzept
- Sicherheit: Grenzwerte mit Datenblattquelle

## Braucht von

- Mechanik: Heizlast, Anzahl Fühler, Lage von Pumpe und Lüftern

## Leitfragen

- Wie wird der Peltier-Strom gestellt, und wie glatt muss er sein?
- Welcher Schutz greift bei Ausfall von Lüfter oder Pumpe?
- Wie werden Wasser und Elektronik getrennt?
