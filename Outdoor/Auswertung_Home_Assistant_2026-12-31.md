# Auswertung der Home-Assistant-Daten: Gartensitzplatz und Haus Nord

Autor: Paul Simmen mit Vibe (Mistral 5 Flash), 31.12.2026

## Zusammenfassung

Haus Nord ist im Mittel etwas kühler und deutlich feuchter als der Gartensitzplatz. Am Gartensitzplatz sind die tägliche Erwärmung am Nachmittag und die gleichzeitig sinkende relative Luftfeuchte ausgeprägter.

Ausgewertet wurden **10'093 Zeilen** vom **31.08.2026, 23:00, bis 29.12.2026, 22:24**, jeweils in der Zeitzone **Europe/Zurich**. Die Batterie-Sensoren wurden für diesen Temperatur- und Feuchtigkeitsvergleich nicht berücksichtigt.

## Datengrundlage und Methode

- **Quelle:** Home-Assistant-Export `history.csv` mit den Spalten `entity_id`, `state` und `last_changed`.
- **Standorte:** `sensor.gartensitzplatz_*` und `sensor.haus_nord_*`.
- **Messgrössen:** Temperatur und relative Luftfeuchte. Batterie-Sensoren sind nicht Teil dieses Vergleichs.
- **Zeitzone:** Alle Zeitangaben wurden von UTC nach **Europe/Zurich** umgerechnet, einschliesslich Sommerzeit.
- **Mittelwert:** Zuerst wurden die Messwerte je Stunde gemittelt, danach der Mittelwert über alle Stunden mit Exportwert gebildet. So dominieren dichter messende Phasen nicht allein wegen ihrer grösseren Zeilenanzahl.
- **Minimum und Maximum:** Aus allen gültigen Einzelwerten.
- **Fehlende Stunden:** Keine Interpolation.
- **Stundenabdeckung:** Stunden mit mindestens einem Exportwert geteilt durch alle Stunden zwischen dem ersten und letzten Wert des jeweiligen Sensors.

## Ergebnisübersicht

| Standort | Messgrösse | Mittelwert | Minimum | Maximum | Stundenabdeckung | Intervalle über 6 h | Längste Exportpause |
|---|---|---:|---:|---:|---:|---:|---:|
| Gartensitzplatz | Temperatur | 11.60 °C | -2.00 °C | 33.75 °C | 85.5 % | 19 | 27 h |
| Gartensitzplatz | Relative Luftfeuchte | 71.08 % rF | 29.46 % rF | 91.00 % rF | 81.2 % | 27 | 27 h |
| Haus Nord | Temperatur | 11.00 °C | -2.00 °C | 30.10 °C | 83.1 % | 22 | 17 h |
| Haus Nord | Relative Luftfeuchte | 76.71 % rF | 34.00 % rF | 96.82 % rF | 78.7 % | 32 | 17 h |

Beide Temperaturminima von **-2.00 °C** wurden am **28.11.2026 um 05:00** registriert. Die Temperaturmaxima entstanden am **08.09.2026**: Gartensitzplatz **33.75 °C um 16:00**, Haus Nord **30.10 °C um 18:00**.

## Datenqualität

- **Unbekannte oder nicht numerische Zustände:** 0
- **Exakte Dubletten:** 0
- **Doppelte Entitäts-Zeitstempel:** 0
- **Ganze Kalendertage ohne Exportwert:** 0
- **Grösste Exportpause Gartensitzplatz:** 03.11.2026, 04:00, bis 04.11.2026, 07:00, Dauer 27 h
- **Grösste Exportpause Haus Nord:** 03.11.2026, 13:00, bis 04.11.2026, 06:00, Dauer 17 h

Wichtig: Die CSV enthält nur `last_changed`. Eine Stunde ohne Exportwert kann daher auch bedeuten, dass sich der Wert nicht geändert hat. Es handelt sich deshalb um **Exportlücken**, nicht automatisch um nachgewiesene Messunterbrüche.

## Mittlerer Tagesverlauf

Die Diagramme zeigen den mittleren Verlauf über alle ausgewerteten Tage in lokaler Zeit.

### Temperatur

![Mittlerer Tagesverlauf der Temperatur](diagramm-temperatur-tagesverlauf.svg)

### Relative Luftfeuchte

![Mittlerer Tagesverlauf der relativen Luftfeuchte](diagramm-luftfeuchte-tagesverlauf.svg)

### Diagrammdaten

| Stunde | Temperatur Gartensitzplatz (°C) | Temperatur Haus Nord (°C) | rF Gartensitzplatz (%) | rF Haus Nord (%) |
|---|---:|---:|---:|---:|
| 00:00 | 10.33 | 10.92 | 73.99 | 76.70 |
| 01:00 | 9.74 | 10.53 | 74.65 | 76.60 |
| 02:00 | 9.58 | 9.99 | 76.10 | 78.90 |
| 03:00 | 9.52 | 9.89 | 75.66 | 79.07 |
| 04:00 | 9.43 | 9.43 | 75.93 | 79.54 |
| 05:00 | 8.99 | 9.42 | 76.26 | 79.48 |
| 06:00 | 9.15 | 9.23 | 76.64 | 79.74 |
| 07:00 | 9.09 | 9.30 | 76.99 | 80.62 |
| 08:00 | 8.53 | 9.31 | 77.85 | 81.03 |
| 09:00 | 8.80 | 9.11 | 78.30 | 81.40 |
| 10:00 | 9.75 | 9.46 | 76.33 | 81.69 |
| 11:00 | 11.27 | 9.95 | 73.56 | 81.22 |
| 12:00 | 13.13 | 10.80 | 69.22 | 78.96 |
| 13:00 | 14.54 | 11.55 | 65.65 | 77.33 |
| 14:00 | 15.19 | 12.19 | 63.44 | 75.24 |
| 15:00 | 15.35 | 12.69 | 62.33 | 72.23 |
| 16:00 | 15.40 | 13.52 | 61.38 | 70.48 |
| 17:00 | 14.71 | 13.36 | 62.97 | 68.70 |
| 18:00 | 13.52 | 12.94 | 65.86 | 70.06 |
| 19:00 | 12.90 | 12.73 | 68.37 | 72.63 |
| 20:00 | 12.31 | 12.07 | 69.78 | 74.52 |
| 21:00 | 11.77 | 11.47 | 70.97 | 76.11 |
| 22:00 | 11.25 | 11.30 | 72.44 | 76.66 |
| 23:00 | 10.58 | 11.19 | 73.31 | 76.28 |

## Monatsvergleich

| Monat | Temperatur Gartensitzplatz (°C) | Temperatur Haus Nord (°C) | rF Gartensitzplatz (%) | rF Haus Nord (%) |
|---|---:|---:|---:|---:|
| 2026-09 | 19.05 | 17.48 | 58.05 | 64.24 |
| 2026-10 | 12.95 | 12.02 | 72.90 | 79.33 |
| 2026-11 | 7.06 | 6.66 | 78.69 | 85.31 |
| 2026-12 | 4.22 | 4.34 | 80.25 | 83.65 |

Der August ist nicht in dieser Tabelle enthalten, weil pro Sensor nur ein einzelner Wert vorliegt. Der Dezember endet am 29.12. und ist ausserdem unterschiedlich dicht messend. Die Monatswerte sind deshalb vor allem als Tendenz zu lesen.

## Interpretation

- **Standortvergleich:** Der Gartensitzplatz ist im Stundenmittel **0.60 °C wärmer** und **5.63 Prozentpunkte trockener** als Haus Nord.
- **Grösster Unterschied im Tagesprofil:** Um **14:00** betragen die Differenzen **+3.00 °C** und **-11.80 Prozentpunkte rF**, jeweils Gartensitzplatz minus Haus Nord.
- **Nachmittag:** Am Gartensitzplatz erreicht die mittlere Temperatur um **16 Uhr 15.40 °C**, während die relative Feuchte auf **61.38 %** sinkt. Haus Nord verläuft gedämpfter: maximal **13.52 °C** um 16 Uhr und minimal **68.70 % rF** um 17 Uhr.
- **Mögliche Erklärung:** Dieses Muster ist mit stärkerer Sonneneinstrahlung am Gartensitzplatz und einer gedämpfteren Erwärmung am Nordstandort vereinbar. Die Daten allein beweisen diese Ursache jedoch nicht.
- **Saisonaler Verlauf:** Von September bis Dezember sinken die Temperaturen an beiden Standorten, während die relative Feuchte generell zunimmt.

## Annahmen und Unsicherheiten

- Die Einheiten **°C** und **% relative Feuchte** wurden aus den Entitätsnamen und Wertebereichen angenommen. Die CSV enthält keine Einheitenmetadaten.
- Die Standortnamen stammen aus den Entitäts-IDs. «Haus Nord» bedeutet nicht zwingend ein Innenraum.
- Ohne Angaben zur Sensorgenauigkeit sind dies **beschreibende Messwerte**, keine Aussage über messtechnische Unsicherheit.
- Minimum und Maximum sind die **beobachteten Extremwerte**. Wegen der Exportlücken können die tatsächlichen Extremwerte des Gesamtzeitraums abweichen.
- Die unterschiedliche Messdichte wird durch die Stundenmittel reduziert, aber fehlende Stunden werden dadurch nicht ersetzt.

## Fazit

Die vorliegenden Daten zeigen einen klaren Unterschied im mittleren Feuchteniveau und einen ausgeprägten Unterschied im nachmittäglichen Tagesverlauf. Für künftige Auswertungen wäre ein Export mit Einheiten, `state_class` und einem gleichmässigen Stundenraster besonders hilfreich.

**Konfidenz:** hoch für Berechnungen und Datenprüfung, mittel für die Ursacheninterpretation und die Bewertung der Exportlücken.
