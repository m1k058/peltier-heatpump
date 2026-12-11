# Schnittstellen – einzige Quelle für Signale, Einheiten, Pins und Protokoll

Diese Datei verbindet die Arbeitspakete. Wer etwas ändert, das hier steht, ändert es **zuerst hier** (per Pull Request, Zustimmung der betroffenen APs) und danach im Code. Pinbelegungen stehen nur hier, nirgends sonst.

Status-Spalte: `offen` = noch nicht entschieden, `Vorschlag` = Entwurf zum Abstimmen, `fest` = vom Team bestätigt.

## 1. Konventionen

| Thema | Festlegung | Status |
|---|---|---|
| Einheiten | SI; Temperatur in °C, Differenzen in K | Vorschlag |
| Vorzeichen Wärmeleistung | Heizen (Wärme ins Haus) positiv, Kühlen negativ | Vorschlag |
| Signalnamen | `Größe_Ort_Einheit`, englisch, z. B. `T_room_C` | Vorschlag |
| Zeitstempel | ISO 8601; in der Firmware zusätzlich `t_ms` seit Start | Vorschlag |

## 2. Messgrößen (Sensoren → Firmware)

Die Sensorik ist noch nicht festgelegt. Die Zeilen sind aus dem Projektplan abgeleitet, Bereiche und Sensoren fehlen noch.

| Signal | Beschreibung | Einheit | Bereich | Sensor / Quelle | Status |
|---|---|---|---|---|---|
| `T_room_C` | Lufttemperatur im Modellhaus | °C | TODO | TODO | offen |
| `T_ambient_C` | Umgebung bzw. „Außentemperatur“ auf der Kühlerseite | °C | TODO | TODO | offen |
| `T_peltier_hot_C` | Heißseite Peltier | °C | TODO | TODO | offen |
| `T_peltier_cold_C` | Kaltseite Peltier | °C | TODO | TODO | offen |
| `V_peltier_V` | Spannung am Peltier-Kreis | V | TODO | INA226 | Vorschlag |
| `I_peltier_A` | Strom im Peltier-Kreis | A | TODO | INA226 | Vorschlag |
| `P_el_W` | Elektrische Leistung, berechnet `V_peltier_V * I_peltier_A` | W | TODO | Firmware | Vorschlag |
| `fan_rpm` | Lüfterdrehzahl | 1/min | TODO | Tachosignal | offen |
| `RH_room_pct` | Relative Feuchte im Haus (nur falls Taupunkt-Prüfung gewählt wird) | % | TODO | TODO | offen |

## 3. Stellgrößen (Firmware → Hardware)

| Signal | Beschreibung | Einheit | Bereich | Ziel | Status |
|---|---|---|---|---|---|
| `peltier_current_set_A` | Sollstrom Peltier (Modulation) | A | 0 bis `I_peltier_max_A` aus SICHERHEIT.md | H-Brücke | Vorschlag |
| `peltier_mode` | Richtung: heizen oder kühlen | – | `HEAT`, `COOL` | H-Brücke | Vorschlag |
| `fan_pwm_pct` | Lüfter-Ansteuerung | % | 0 bis 100 | Lüfter | offen |

## 4. Pinbelegung ESP32

Erst ausfüllen, wenn der Schaltplan (AP B) steht. KI-Assistenten dürfen hier keine Pins erfinden.

| Pin / Bus | Funktion | Signal | Richtung | Bemerkung |
|---|---|---|---|---|
| TODO | TODO | TODO | TODO | TODO |

## 5. Kommunikation ESP32 und PC-App

| Thema | Festlegung | Status |
|---|---|---|
| Transport | USB-Seriell (Start), WLAN später optional | Vorschlag |
| Baudrate | TODO | offen |
| Format | Eine Zeile pro Nachricht, UTF-8, Zeilenende `\n`, Inhalt JSON | Vorschlag |
| Protokollversion | Feld `"v"` in jeder Nachricht, beginnt bei 1 | Vorschlag |
| Telemetrie ESP32 → PC | Zeile mit `v`, `t_ms`, Messgrößen aus Abschnitt 2, Zustand | Vorschlag |
| Takt der Telemetrie | TODO | offen |
| Befehle PC → ESP32 | Sollwerte und Betriebsart, z. B. `{"v":1,"cmd":"set_room_target_C","value":21.0}` | Vorschlag |
| Prüfung der Befehle | Die Firmware prüft jeden Wert gegen die Grenzen aus `SICHERHEIT.md` und lehnt ungültige ab. Die PC-App darf nie Schutzfunktionen umgehen. | Vorschlag |
| Verbindungsverlust | Bleibt der PC länger als TODO s still, geht die Firmware in einen sicheren Zustand | Vorschlag |

## 6. Betriebszustände der Firmware

Entwurf, aus dem Projektplan abgeleitet. Übergangsbedingungen kommen in `docs/ARCHITEKTUR.md`.

| Zustand | Bedeutung |
|---|---|
| `OFF` | Ausgänge aus |
| `STANDBY` | Bereit, keine Anforderung |
| `HEATING` | Heizbetrieb mit Heizkurve und PI-Regler |
| `COOLING` | Kühlbetrieb |
| `DEFROST` | Abtauen |
| `LOCKOUT` | Taktsperre nach dem Abschalten (Mindestpause) |
| `FAULT` | Fehler, Ausgänge aus, nur manuelles Zurücksetzen |

## 7. Änderungsprotokoll

| Datum | Änderung | Betroffene APs | Von |
|---|---|---|---|
| 2026-12-11 | Erste Fassung (Entwurf) | alle | TODO |
