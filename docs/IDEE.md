# Grundidee pro Bereich

Autor: Michał (technische Projektleitung) · Stand: 13.12.2026

Dieses Dokument beschreibt, **was** jeder Bereich erreichen soll, nicht **womit**. Alle genannten Bauteile, Werkzeuge und Zahlen sind **Vorschläge, keine Vorgaben**. Jede Person recherchiert selbst, entscheidet für ihren Bereich und begründet die Wahl in `beschaffung/STUECKLISTE.md`. Zeitplan und Meilensteine stehen in `docs/PROJEKTPLAN.md`, die Teilpläne pro Bereich in `docs/plaene/`.

## Gesamtidee

Das Modell **tut so, als wäre es eine Wärmepumpe**, ohne eine zu sein.

- Der Mikrocontroller rechnet ein Wärmepumpenmodell (Kältekreis, COP, Stromaufnahme). Er gibt aus, wie viel Strom eine echte Wärmepumpe verbrauchen würde, und steuert die Peltier-Elemente so, dass die Temperaturen so verlaufen wie bei einer echten Wärmepumpe.
- Die PC-App bedient „eine Wärmepumpe“ und zeigt deren Live-Daten. In Wahrheit spricht sie mit dem Modell auf dem Controller, das alles in Peltier-Ansteuerung übersetzt.
- Am Gerät selbst gibt es ein kleines Bedienteil (Display, Drehregler oder Knöpfe), damit es wie ein echter Wärmepumpenregler aussieht.
- Parallel simuliert Felix eine **reale** Wärmepumpe in einer Simulationssoftware. Damit wird die Emulation eingestellt und am Ende validiert: Läuft unser Emulationsmodell so wie eine richtige Simulation?

**Fokus ist Heizen.** Kühlen kommt nur dazu, wenn das Heizen gut funktioniert.

### Aufbau (Vorschlag)

```
 Außenluft                         Haus (gedämmte Box)
 ┌──────────────┐  Wasserkreis    ┌──────────────────────┐
 │ CPU-Kühler   │                 │  Radiator + Lüfter   │
 │ (Kaltseite)  │  ── Vorlauf ──> │                      │
 │ Peltiers     │                 │  Temperaturfühler    │
 │ Wasserblock  │  <─ Rücklauf ── │  Speichermasse       │
 │ (Heißseite)  │     Pumpe mit   │                      │
 └──────────────┘     Reservoir   └──────────────────────┘
```

- Peltier-Kaltseite mit (wahrscheinlich zwei) CPU-Kühlern entspricht der **Außeneinheit** einer Luft-Wasser-Wärmepumpe.
- Peltier-Heißseite am **Wasserblock**, Wasser fließt in einen **Radiator mit PC-Lüfter** im Haus und über eine **Pumpe mit Reservoir** zurück. Das ist der Heizkreis.
- Das Haus ist eine geschlossene, gedämmte Box. Die Pumpe bleibt außen.

### Regelprinzip

- Die **Heizkurve** macht aus der Außentemperatur eine Soll-Vorlauftemperatur. Die Peltiers regeln den Wasservorlauf darauf.
- Das Wärmepumpenmodell rechnet daraus die virtuelle Stromaufnahme `P_el_W` und den COP.
- **Außentemperatur = echte Umgebungsluft** an der Kaltseite. Für einen echten Wintertest stellen wir das Modell nach draußen (z. B. bei 3 °C).
- Erweiterung: **virtuelle Außentemperatur**, in der App umschaltbar. Dann rechnet der Controller mit einer vorgegebenen statt der gemessenen Außentemperatur.

### Zwei Darstellungsmodi

- **Modellhaus:** Werte im Maßstab des Modells (Watt).
- **Virtuell:** dieselben Werte hochskaliert auf eine echte Haus-Wärmepumpe (Kilowatt).

### Scope

| Priorität | Inhalt |
|---|---|
| Muss | Heizkurve mit Vorlaufregelung, Temperaturmessung, Hardware-Schutz, Bedienung über App, Live-Anzeige, CSV-Logging |
| Soll | Taktsperre bzw. Mindestlaufzeit, Modulation, Bedienteil am Gerät, beide Darstellungsmodi |
| Kann | Abtauen, SG-Ready, Warmwasser, virtuelle Außentemperatur, Wärmesimulationsmodus, mehrere Räume, WLAN, Kühlen |

Bei Zeitdruck wird zuerst „Kann“ gestrichen, nie „Muss“.

## Modellhaus und Hydraulik (Salar)

Ziel: ein geschlossenes, gut gedämmtes Haus mit definierter Heizlast und ein dichter Wasserkreis, der die Wärme vom Peltier-Wasserblock ins Haus bringt. Salar legt als Erstes Größe und Heizlast fest, davon hängen Peltier-, Radiator- und Elektronikauswahl ab.

Vorschlag (siehe `docs/plaene/mechanik.md`): Holzbrett als Grundplatte, darauf eine Box aus Dämmplatten (XPS oder Styropor), mit Isolierband verklebt und ggf. mit Stiften verstärkt. Eine Durchführung für zwei Schläuche, Lüfterkabel und Temperaturfühler.

Leitfragen für die Recherche:
- Welche Größe und welcher Wandaufbau ergeben eine sinnvolle Heizlast für das Budget?
- Wie viel Speichermasse braucht das Haus, damit es sich träge wie ein echtes Haus verhält?
- Ein Raum oder mehrere?
- Wie werden Kondenswasser und Vereisung an der Kaltseite beherrscht, vor allem beim Test draußen?

## Elektronik (Hedi)

Ziel: die Peltiers stromgeregelt aus einer sicheren Versorgung betreiben, Pumpe und Lüfter versorgen, Temperaturen, Strom und Spannung messen und einen Überhitzungsschutz bauen, der auch ohne Software abschaltet.

Leitfragen für die Recherche:
- Welche Versorgung? Wunsch: fertiges Netzteil mit normalem Netzstecker und 12 V Ausgang. Ein privates Labor- oder PC-Netzteil ist nur Notlösung.
- Wie wird der Peltier-Strom gestellt (und später ggf. umgepolt für Kühlen)?
- Welcher Schutz funktioniert ohne Software (Übertemperatur, Überstrom, Ausfall von Lüfter oder Pumpe)?
- Wie werden Wasser und Elektronik räumlich getrennt?

## Firmware (Michał)

Ziel: Der Mikrocontroller misst, rechnet das Wärmepumpenmodell, regelt den Vorlauf nach Heizkurve und arbeitet **autark**. Die App ist nur ein Bedienteil, ohne App regelt er mit den letzten Sollwerten weiter. Sicherheitslogik hat Vorrang vor allem anderen.

Leitfragen für die Recherche:
- Welcher Mikrocontroller und welche Toolchain? (Vorschlag: ESP32)
- Wie genau wird das Wärmepumpenmodell (einfach über Gütegrad und Carnot oder Kennfeld aus einem Datenblatt)? Abstimmen mit Felix.
- Welche WP-Funktionen über die Heizkurve hinaus (Taktsperre, Modulation, Abtauen)?
- Welches Display und welche Bedienelemente für das Bedienteil am Gerät?
- Welches Protokoll zur App? Erst USB, später WLAN.

## PC-App und Steuerung (Jalal)

Ziel: eine grafische App, die sich anfühlt wie die Bedienung einer echten Wärmepumpe, dazu getrennt die Einstellungen, die nur das Modell betreffen, Temperaturverläufe und Logging. Sprache und Framework sind frei.

Leitfragen für die Recherche:
- Welche Sprache und welches GUI-Framework passen zu Live-Plots und serieller Schnittstelle?
- Wie sieht das Datenformat zwischen Controller und App aus (gemeinsam mit Michał)?
- Wie werden die Bedienmodi umgesetzt: nur Sollwert senden, Heizkurve und Parameter überschreiben, reale bzw. virtuelle Außentemperatur?

## Simulation (Felix)

Ziel: eine reale Wärmepumpe simulieren, **früh** Kennlinien und Verläufe liefern, nach denen die Emulation eingestellt wird, und am Ende die Emulation gegen die Simulation validieren. Vorbild-Wärmepumpe und Software wählt Felix frei.

Leitfragen für die Recherche:
- Welche reale Wärmepumpe dient als Vorbild, und welche Datenblattwerte gibt es?
- Welche Software und welche Modelltiefe (Kennfeld oder Kältekreis)?
- Welche Kurven braucht die Firmware (z. B. COP und P_el über Außen- und Vorlauftemperatur, Heizkurve, Taktverhalten)?
- Welche Szenarien und Größen werden am Ende verglichen?

## Schnittstellen zwischen den Bereichen

| Von | An | Was | Bis |
|---|---|---|---|
| Mechanik | Elektronik, Simulation, Firmware | Größe, Heizlast UA in W/K, Wärmekapazität, Anzahl Räume | 21.12.2026 |
| Elektronik | Firmware | Pinbelegung, Sensoren, Stellglied, Schutzkonzept | TODO |
| Simulation | Firmware | Kennlinien für das WP-Modell, Skalierung Modell ↔ echtes Haus | TODO |
| Firmware | PC-App | Protokoll (Befehle, Telemetrie, Takt) | TODO |
| PC-App | Simulation | CSV-Logformat | TODO |

Details werden nach der Recherche in den Teilplänen festgelegt.
