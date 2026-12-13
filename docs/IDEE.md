# Grundidee pro Bereich

Autor: Michał (technische Projektleitung) · Stand: TODO

Dieses Dokument beschreibt, **was** jeder Bereich erreichen soll, nicht **womit**. Bauteile sind bewusst nicht vorgegeben. Nach dem Lesen recherchiert jede Person, wie sie ihren Teil umsetzen will, und trägt Kandidaten mit Begründung in `beschaffung/STUECKLISTE.md` ein.

## Gesamtidee

TODO(Michał): Worum geht es, was soll am Ende vorgeführt werden?

## Modellhaus und Hydraulik (Salar)

TODO(Michał): Ziel des Bereichs.

Leitfragen für die Recherche:
- Welche Größe und welcher Wandaufbau ergeben eine sinnvolle Heizlast?
- Wie kommt die Wärme vom Peltier ins Haus und nach draußen (Luft oder Wasserkreis)?
- Wie wird Kondenswasser vermieden bzw. aufgefangen?

## Elektronik (Hedi)

TODO(Michał): Ziel des Bereichs.

Leitfragen für die Recherche:
- Wie werden Heizen und Kühlen umgeschaltet und der Strom gestellt?
- Welche Versorgung braucht es für alle Verbraucher (Peltier, Pumpe, Lüfter)?
- Welcher Schutz funktioniert auch ohne Software?

## Firmware (Michał)

TODO(Michał): Ziel des Bereichs.

Leitfragen für die Recherche:
- Welcher Mikrocontroller und welche Toolchain?
- Welches Wärmepumpenverhalten wird nachgebildet (Heizkurve, Regler, Taktsperre, Abtauen)?
- Wie sieht die Sicherheitslogik aus?

## PC-App und Steuerung (Jalal)

TODO(Michał): Ziel des Bereichs.

Leitfragen für die Recherche:
- Welche Sprache und welches Framework?
- Wie kommen die Daten vom Mikrocontroller zum PC?
- Was muss angezeigt, bedient und geloggt werden?

## Simulation (Felix)

TODO(Michał): Ziel des Bereichs.

Leitfragen für die Recherche:
- Welches Modell einer realen Wärmepumpe reicht, und welche Referenzdaten gibt es?
- Wie werden Haus und Peltier modelliert?
- Welche Auslegungswerte kann die Simulation früh an Modellhaus und Elektronik liefern?

## Schnittstellen zwischen den Bereichen

TODO: Nach der Recherche festlegen (Signale, Pins, Protokoll).
