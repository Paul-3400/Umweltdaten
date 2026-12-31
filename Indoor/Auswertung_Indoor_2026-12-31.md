# Indoor-Auswertung: Vorratskeller und Werkstatt

Autor: Paul Simmen mit Vibe (Mistral 5 Flash), 31.12.2026

## Zusammenfassung

- **Feuchte:** Der Vorratskeller ist im Stundenmittel mit **65.36 % rF** deutlich feuchter als die Werkstatt mit **57.84 % rF**. Auf gemeinsam beobachteten Stunden bleibt der Unterschied mit **+6.87 Prozentpunkten** bestehen.
- **Temperatur:** Die getrennten Mittelwerte betragen **15.93 °C** im Vorratskeller und **15.63 °C** in der Werkstatt. Auf 887 gemeinsamen Stunden beträgt die Differenz jedoch nur **-0.05 °C**. Ein temperaturbezogener Standortunterschied ist daher nicht robust belegt.
- **Taupunkt:** Im Mittel werden **9.43 °C** im Vorratskeller und **7.29 °C** in der Werkstatt berechnet. Auf gemeinsamen Paarungsstunden beträgt der Unterschied **+1.65 °C**.
- **Schimmel:** Eine reale Schimmelwahrscheinlichkeit ist aus Raumluftwerten allein nicht messbar. Der heuristische Risiko-Score beträgt im Szenario «Oberfläche 2 K kälter» **26.7 von 100** im Vorratskeller und **8.6 von 100** in der Werkstatt. Die grosse Sensitivität zur angenommenen Oberflächentemperatur ist unbedingt zu beachten.
- **Praxis:** Der Vorratskeller ist der klarere Beobachtungs- und Handlungskandidat. Sinnvoll sind Messungen der tatsächlichen Oberflächentemperaturen an kalten Ecken und eine Prüfung von Lüftung oder Entfeuchtung. In der Werkstatt sollte zuerst die Datenaufzeichnung verbessert werden.

## Kompakte Ergebnisübersicht

Auswertungszeitraum: **31.08.2026, 23:00 bis 29.12.2026, 23:55**, Zeitzone **Europe/Zurich**. Die Werkstatt endet bereits am **29.12.2026, 07:39**.

| Standort | Temperatur Ø (Min bis Max), °C | rF Ø (Min bis Max), % | Taupunkt Ø (Min bis Max), °C | Risiko-Score 2 K* | Stunden mit rF ≥ 60 % | Abdeckung T / rF |
|---|---:|---:|---:|---:|---:|---:|
| Vorratskeller | 15.93 (11.90 bis 21.35) | 65.36 (56.39 bis 73.20) | 9.43 (4.04 bis 16.12) | 26.7 | 92.6 % | 99.97 / 99.97 % |
| Werkstatt | 15.63 (11.55 bis 21.00) | 57.84 (45.14 bis 70.00) | 7.29 (1.68 bis 14.68) | 8.6 | 36.1 % | 30.95 / 28.09 % |

\* **Risiko-Score, keine reale Schimmelwahrscheinlichkeit.** Mittelwert über beobachtete Stunden im Szenario «Oberfläche 2 K kälter als die Raumluft». Minimum und Maximum stammen aus den gültigen Einzelwerten; Mittelwerte und Tagesverläufe verwenden Stundenmittel ohne Interpolation.

## Datengrundlage und Qualität

- Die CSV enthält **34'078 Zeilen** und **12 Entitäten**. Ausgewertet werden vier Klima-Entitäten mit insgesamt **9'382 Zeilen**: `sensor.vorratskeller_temperatur`, `sensor.vorratskeller_luftfeuchtigkeit`, `sensor.werkstatt_temperatur_2` und `sensor.werkstatt_luftfeuchtigkeit_2`. Energie-, Elektrik-, Batterie- und Schaltentitäten sind nicht Teil dieses Vergleichs.
- In den ausgewerteten Zeilen gibt es **keine nicht numerischen Zustände**, **keine exakten Dubletten** und **keine doppelten Entitäts-Zeitstempel**.
- **Vorratskeller:** 2881 von 2882 Stunden mit Temperaturwert und 2881 mit Feuchtewert, jeweils **99.97 % Abdeckung**. Längste Exportpause: **2.0 h**.
- **Werkstatt:** 887 von 2866 Stunden mit Temperaturwert (**30.9 %**) und 805 mit Feuchtewert (**28.1 %**). Längste Exportpausen: **47.0 h** beziehungsweise **54.0 h**.
- Für Taupunkt und Risiko werden nur eindeutige Messpaare mit höchstens **5 Sekunden** Zeitdifferenz verwendet: **3'694 Paare** im Vorratskeller und **791 Paare** in der Werkstatt. Die maximale Zeitdifferenz beträgt **2.13 s** beziehungsweise **0.23 s**.
- Da der Export nur `last_changed` enthält, sind Pausen **Exportlücken**, nicht automatisch nachgewiesene Messunterbrüche.

## Methodik

### Mittelwerte und Tagesverlauf

Die Zeitstempel werden von UTC nach **Europe/Zurich** umgerechnet, einschliesslich Sommer- und Winterzeit. Absolute Stunden werden in UTC gebildet, damit die Zeitumstellung eindeutig bleibt; die Anzeige erfolgt in lokaler Zeit. Zuerst werden die Werte je absoluter Stunde gemittelt, danach die beobachteten Stundenmittel. Für das Tagesprofil werden diese Stundenmittel nach der lokalen Uhrzeit gruppiert. Fehlende Stunden werden nicht interpoliert.

### Taupunkt und Höhe 550 m üM

Der Taupunkt wird je Messpaar mit der Magnus-Näherung berechnet:

$$\gamma = \ln(\mathrm{rF}/100) + \frac{17.625 \cdot T}{243.04 + T}, \qquad T_d = \frac{243.04 \cdot \gamma}{17.625 - \gamma}$$

Für die Höhe **550 m üM** ergibt die Standardatmosphäre einen geschätzten Luftdruck von **948.9 hPa**. Dieser wird für das mittlere Mischungsverhältnis verwendet: **8.00 g/kg** im Vorratskeller und **6.93 g/kg** in der Werkstatt. Die mittlere absolute Luftfeuchte beträgt **9.01 g/m³** beziehungsweise **7.83 g/m³**. Der Taupunkt aus Temperatur und relativer Feuchte benötigt keine zusätzliche Höhenkorrektur; der reale Luftdruck schwankt zudem mit dem Wetter.

### Schimmelbildung: Risiko statt Scheingenauigkeit

Die EPA empfiehlt für Innenräume eine relative Luftfeuchte **unter 60 %**, nach Möglichkeit zwischen 30 und 50 %. Für Schimmelwachstum sind jedoch vor allem **Temperatur und Feuchte direkt an der Oberfläche**, das Material und die Einwirkdauer wichtig. Die zitierte Fachliteratur diskutiert unter anderem eine Oberflächengrenze von 80 % rF und empfiehlt in der untersuchten Arbeit 75 % rF zur Begrenzung des Pilzwachstums.

Weil keine Oberflächentemperaturen vorliegen, wird als Hauptszenario eine **2 K kältere Oberfläche** angenommen. Aus dem Dampfdruck der Raumluft wird die relative Feuchte an dieser hypothetischen Oberfläche berechnet. Der Risiko-Score je Messpaar ist eine eigens für diesen Bericht definierte logistische Näherung:

$$S = \frac{100}{1 + \exp(-(\mathrm{rF}_\mathrm{Oberfläche} - 80)/5)}$$

Danach werden Stundenmittel und Mittel über beobachtete Stunden gebildet. **Der Score ist nicht an reale Schimmelfälle kalibriert und darf nicht als Wahrscheinlichkeit in Prozent interpretiert werden.** Zusätzlich werden die beobachteten Häufigkeiten über Feuchtegrenzen ausgewiesen.

| Standort | Score bei 0 K | Score bei 2 K | Score bei 4 K | Stunden mit Oberflächen-rF ≥ 80 % bei 2 K | Stunden mit Raum-rF ≥ 70 % |
|---|---:|---:|---:|---:|---:|
| Vorratskeller | 6.0 | 26.7 | 69.6 | 5.0 % | 7.1 % |
| Werkstatt | 1.8 | 8.6 | 31.8 | 0.0 % | 0.2 % |

In keinem der drei Szenarien 0, 2 oder 4 K wird rechnerisch Kondensation erreicht: Der kleinste beobachtete Taupunktabstand beträgt **4.88 °C** im Vorratskeller und **5.57 °C** in der Werkstatt. Schimmelrisiko kann trotzdem bestehen, weil hohe Oberflächenfeuchte und Einwirkdauer auch ohne sichtbare Kondensation relevant sind.

## Diagramme und Tagesverlauf

### 1. Temperatur

![Mittlerer Tagesverlauf der Temperatur](diagramm-temperatur-tagesverlauf.svg)

Im mittleren Tagesprofil verläuft der Vorratskeller mit **15.87 bis 15.99 °C** sehr gleichmässig. Die Werkstatt zeigt ein ausgeprägteres Profil mit **14.90 °C um 22:00** und **18.36 °C um 14:00**. Wegen der kleinen und ungleichen Fallzahlen ist dieses Profil nur als Tendenz zu lesen.

### 2. Relative Luftfeuchte

![Mittlerer Tagesverlauf der relativen Luftfeuchte](diagramm-luftfeuchte-tagesverlauf.svg)

Im mittleren Tagesprofil liegt der Vorratskeller bei etwa **65.26 bis 65.49 % rF** und damit über dem EPA-Orientierungswert von 60 %. Die Werkstatt schwankt zwischen **54.70 % um 10:00** und **61.89 % um 14:00**. Pro Tagesstunde liegen dort nur **8 bis 72 beobachtete Stundenwerte** vor.

### 3. Taupunkt und Schimmelrisiko-Score

![Taupunkt und heuristischer Schimmelrisiko-Score](diagramm-taupunkt-schimmelrisiko.svg)

Der Taupunkt im Vorratskeller ist mit **9.38 bis 9.50 °C** ebenfalls sehr stabil. In der Werkstatt reicht das Profil von **5.94 °C um 22:00** bis **10.98 °C um 14:00**. Der Risiko-Score der Werkstatt liegt im 2-K-Szenario zwischen **3.9 und 16.2 Punkten**. Die Schattierung zeigt, wie stark sich der Score bei anderen Oberflächentemperaturen verändert.

## Fairer Vergleich auf gemeinsamen Stunden

- **Temperatur:** 887 gemeinsame Stunden, Differenz Vorratskeller minus Werkstatt **-0.05 °C**.
- **Relative Luftfeuchte:** 805 gemeinsame Stunden, Differenz **+6.87 Prozentpunkte**.
- **Taupunkt:** 789 gemeinsame Paarungsstunden, Differenz **+1.65 °C**.
- **Risiko-Score 2 K:** 789 gemeinsame Paarungsstunden, Differenz **+15.34 Punkte**.

Damit ist der Feuchte- und Taupunktunterschied robuster als der Unterschied der getrennten Temperaturmittel.

## Annahmen und Unsicherheiten

- Die Einheiten **°C** und **% relative Feuchte** werden aus Entitätsnamen und Wertebereichen angenommen. Die CSV enthält keine Einheitenmetadaten.
- Die Standortnamen stammen aus den Entitäts-IDs. Die Ablage unter `Indoor` folgt der Vorgabe; die tatsächliche Montage und Raumsituation wurden nicht unabhängig geprüft.
- Ohne Sensorgenauigkeit und Kalibrierung sind dies beschreibende Messwerte. Minimum und Maximum sind beobachtete Extremwerte, nicht garantiert die wahren Extremwerte.
- Die Werkstatt hat nur **30.9 % Temperatur- und 28.1 % Feuchteabdeckung**. Je Tagesstunde sind es nur **9 bis 81 Temperatur- und 8 bis 72 Feuchtestunden**. Auswahlverzerrungen sind möglich.
- Der Schimmelrisiko-Score berücksichtigt **keine** echten Oberflächentemperaturen, Materialien, Nährstoffe, Sporen, Lüftung, Wassereinträge oder Einwirkdauer. Er ist eine Szenarienrechnung mit **niedriger Konfidenz** als absolute Wahrscheinlichkeit.
- Die Standardatmosphäre ist eine Näherung für die Höhe; der tatsächliche Luftdruck kann abweichen.

## Fazit und nächste Schritte

**Konfidenz:** hoch für die Berechnungen und die Datenprüfung, mittel für den Feuchtevergleich wegen der Werkstattlücken, niedrig für eine absolute Schimmelwahrscheinlichkeit.

Der Vorratskeller ist nach diesen Daten der feuchtere und risikoreichere Standort. Als nächster Schritt eignen sich **Oberflächentemperatur- und Feuchtemessungen an kalten Ecken**, kombiniert mit einer Dokumentation von Lüftung und allfälliger Entfeuchtung. Für die Werkstatt sollte eine gleichmässigere Aufzeichnung mit mindestens einem Wert pro Stunde angestrebt werden.

## Quellen

- [US EPA: Mold Course Chapter 2, Why and Where Mold Grows](https://www.epa.gov/mold/mold-course-chapter-2), insbesondere Lessons 2 und 3 zu Feuchte, 60 % rF und Kondensation.
- [Rowan et al.: Prediction of Toxigenic Fungal Growth in Buildings by Using a Novel Modelling System](https://pmc.ncbi.nlm.nih.gov/articles/PMC91649/), zu lokalen Oberflächenbedingungen und wachstumsbegrenzenden rF-/Temperaturkombinationen.
- [Dewpointcalc: Dew Point Formula, Magnus Equation](https://dewpointcalc.com/dew-point-formula/), zu den verwendeten Koeffizienten 17.625 und 243.04 °C.
- [Standard Atmosphere Table (ISA)](https://allunitconversions.com/standard-atmosphere-chart), zur Standardatmosphäre und Druckabschätzung aus der Höhe.
