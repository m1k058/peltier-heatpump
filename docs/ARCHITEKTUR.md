# Architektur

Entwurf zum Abstimmen. Signale und Einheiten stehen in `SCHNITTSTELLEN.md`, Grenzwerte in `SICHERHEIT.md`.

## Blockdiagramm

```mermaid
flowchart LR
  PC["PC-App<br/>Bedienung, Anzeige, Logging"] <-->|"Telemetrie und Sollwerte"| ESP["ESP32<br/>Regelung und Sicherheitslogik"]
  SENS["Sensoren<br/>INA226, Temperaturen"] --> ESP
  ESP -->|"Sollstrom und Richtung"| HB["H-Brücke mit LC-Filter"]
  ESP -->|"PWM"| FAN["Lüfter"]
  NT["Netzteil mit Sicherung"] --> KLX["Klixon<br/>Hardware-Schutz"]
  KLX --> HB
  HB --> PE["Peltier-Elemente"]
  PE <-->|"Wärme"| HAUS["Modellhaus"]
  PE <-->|"Wärme"| KUE["Kühlerstand mit Lüfter<br/>als Außeneinheit"]
```

## Regelkonzept (Entwurf)

Aus dem Projektplan: Heizkurve, PI-Regler, Modulation, Taktsperre, Abtauen, Sicherheitslogik.

1. **Heizkurve:** Außentemperatur (`T_ambient_C`) bestimmt den Sollwert. TODO: Kurvenform und Parameter.
2. **PI-Regler:** Regelt die Raumtemperatur (`T_room_C`) auf den Sollwert und liefert einen Stromsollwert. Mit Anti-Windup.
3. **Modulation:** Der Stromsollwert (`peltier_current_set_A`) wird begrenzt auf den Bereich aus `SICHERHEIT.md`.
4. **Taktsperre:** Nach dem Abschalten gilt eine Mindestpause, bevor erneut gestartet wird.
5. **Abtauen:** TODO: Auslöser und Ablauf festlegen (gehört zum Should, nicht zum Must).
6. **Sicherheitslogik:** Hat Vorrang vor allen Reglern und schaltet bei Verletzung der Grenzwerte in `FAULT`.

## Zustandsübergänge

TODO: Übergangstabelle zwischen den Zuständen aus `SCHNITTSTELLEN.md`, Abschnitt 6 (AP C).

## Zeitverhalten

TODO: Regeltakt der Firmware, Telemetrietakt, Abtastzeit der Messung. Thermische Zeitkonstanten des Modellhauses werden gemessen, nicht geschätzt.
