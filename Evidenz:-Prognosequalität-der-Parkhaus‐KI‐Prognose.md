Diese Seite belegt die in der Reflexionsarbeit (Kapitel 2.2.2) genannte Ampel-Trefferquote. Sie beschreibt Messperiode, Stichprobe, Messmethode und Ergebnis und legt die Rohdaten offen, damit das Ergebnis nachgerechnet werden kann.

| | |
|---|---|
| **Messperiode (Hauptauswertung)** | 120 Tage: 09.08.2026, 07:20 bis 07.12.2026, 07:20 (Zielzeitpunkt der Prognose) |
| **Vergleichsperiode (aktueller Stand)** | 30 Tage: 07.11.2026, 07:20 bis 07.12.2026, 07:20 |
| **Abruf der Daten** | 07.12.2026, 07:20, über die Schnittstelle des Portals |
| **Stichprobe** | 3 517 256 ausgewertete Prognosen (ML-Modell), 5 Städte, 4 Prognosehorizonte |
| **Städte** | Basel, Bern, Luzern, St. Gallen, Zürich |
| **Modell** | LightGBM-Regression pro Horizont (+1 h, +2 h, +4 h, +8 h), im Einsatz seit 31.07.2026 |
| **Rohdaten** | 120 Tage: [`accuracy_ampel_120d`](daten/accuracy_ampel_120d_2026-12-07.json), [`accuracy_summary_120d`](daten/accuracy_summary_120d_2026-12-07.json) · 30 Tage: [`accuracy_ampel_30d`](daten/accuracy_ampel_30d_2026-12-07.json), [`accuracy_summary_30d`](daten/accuracy_summary_30d_2026-12-07.json) |
| **Quellcode der Auswertung** | [`forecast/evaluate.py`](https://github.com/roger-infanger-weibel/parkhaus-data-crawler/blob/main/FastAPI-ML/forecast/evaluate.py), [`forecast/baseline.py`](https://github.com/roger-infanger-weibel/parkhaus-data-crawler/blob/main/FastAPI-ML/forecast/baseline.py), [`api/routes_accuracy.py`](https://github.com/roger-infanger-weibel/parkhaus-data-crawler/blob/main/FastAPI-ML/api/routes_accuracy.py), [`scripts/ampel_accuracy.py`](https://github.com/roger-infanger-weibel/parkhaus-data-crawler/blob/main/FastAPI-ML/scripts/ampel_accuracy.py) |

**Warum 120 Tage?** Das ML-Modell läuft seit dem 31.07.2026 produktiv. Die Schnittstelle des Portals wertet höchstens 120 Tage aus. Damit deckt die Hauptauswertung praktisch die gesamte bisherige Laufzeit ab, inklusive Sommerferien und Herbst. Die 30-Tage-Auswertung zeigt zusätzlich den Stand des aktuellen Modells.

---

## 1. Messmethode

### 1.1 Prognose speichern
Alle 15 Minuten erstellt das System für jedes Parkhaus eine Prognose der freien Plätze für +1 h, +2 h, +4 h und +8 h. Jede Prognose wird mit Zielzeitpunkt, prognostizierter Anzahl freier Plätze und der Gesamtkapazität in der Datenbank abgelegt (Tabelle `ai_predictions`).

### 1.2 Prognose mit der Wirklichkeit vergleichen
Ein Evaluations-Job läuft alle 15 Minuten. Sobald der Zielzeitpunkt einer Prognose erreicht ist, sucht er den **gemessenen Ist-Wert** des Parkleitsystems, der zeitlich am nächsten liegt, höchstens **±20 Minuten** entfernt.
- Gibt es keinen Messwert in diesem Fenster, gilt die Prognose als «nicht auswertbar» und fliesst **nicht** in die Kennzahlen ein.
- Unplausible Messwerte (negativ oder mehr als doppelt so viele freie Plätze wie Kapazität) werden ebenfalls verworfen.

### 1.3 Ampelfarbe bestimmen
Prognose und Ist-Wert werden mit **derselben Regel** in eine Ampelfarbe übersetzt, wie sie die Benutzeroberfläche anzeigt:

| Farbe | Bedingung |
|---|---|
| 🟢 Grün | mehr als 10 % der Plätze frei **und** mehr als 15 freie Plätze |
| 🟡 Gelb | mehr als 5 % der Plätze frei **und** mehr als 15 freie Plätze |
| 🔴 Rot | sonst |

Die Schwelle von 15 Plätzen berücksichtigt, dass einzelne Restplätze in der Praxis oft nicht nutzbar sind.

### 1.4 Trefferquote berechnen
Eine Prognose gilt als **Treffer**, wenn die prognostizierte Ampelfarbe der tatsächlichen Ampelfarbe entspricht.

> Trefferquote = Anzahl Treffer / Anzahl ausgewerteter Prognosen

Zusätzlich wird die mittlere absolute Abweichung (MAE) in freien Plätzen berechnet und mit einer statistischen Vergleichsprognose verglichen (Baseline: mittlere Belegung derselben Viertelstunde am selben Wochentag über die letzten 8 Wochen, mit Zuschlägen für Events und Regen). Der **Skill-Score** zeigt, um wie viel das ML-Modell besser ist als diese Baseline:

> Skill = 1 − MAE(ML) / MAE(Baseline)

---

## 2. Ergebnis (120 Tage)

### 2.1 Ampel-Trefferquote pro Horizont (alle Städte)

| Horizont | Ausgewertete Prognosen | Treffer | Trefferquote | zum Vergleich: 30 Tage |
|---|---:|---:|---:|---:|
| +1 h | 881 091 | 848 688 | **96.3 %** | 95.3 % |
| +2 h | 879 848 | 834 941 | **94.9 %** | 93.4 % |
| +4 h | 878 734 | 825 822 | **94.0 %** | 92.3 % |
| +8 h | 877 583 | 821 428 | **93.6 %** | 91.8 % |
| **Total** | **3 517 256** | | | 943 925 Prognosen |

**Herleitung der Aussage «90–95 %»:** Über 120 Tage liegt die Trefferquote je nach Horizont zwischen 93.6 % (+8 h) und 96.3 % (+1 h), in den letzten 30 Tagen zwischen 91.8 % und 95.3 %. In keiner Stadt und bei keinem Horizont fällt sie unter 90 % (siehe 2.2).

### 2.2 Trefferquote pro Stadt und Horizont

| Stadt | +1 h | +2 h | +4 h | +8 h | Prognosen (+8 h) |
|---|---:|---:|---:|---:|---:|
| Basel | 97.3 % | 96.1 % | 95.3 % | 95.2 % | 146 490 |
| Bern | 96.1 % | 95.3 % | 94.9 % | 94.5 % | 104 457 |
| Luzern | 96.3 % | 95.1 % | 94.3 % | 94.1 % | 157 335 |
| St. Gallen | 95.5 % | 93.5 % | 92.2 % | 91.6 % | 107 433 |
| Zürich | 96.2 % | 94.6 % | 93.6 % | 93.0 % | 361 868 |

### 2.3 Abweichung in freien Plätzen (MAE) und Vergleich mit der Baseline (alle Städte)

| Horizont | MAE ML-Modell | MAE Baseline | Skill-Score |
|---|---:|---:|---:|
| +1 h | 8.4 Plätze | 31.8 Plätze | 0.74 |
| +2 h | 13.4 Plätze | 31.8 Plätze | 0.58 |
| +4 h | 18.5 Plätze | 31.9 Plätze | 0.42 |
| +8 h | 21.4 Plätze | 32.0 Plätze | 0.33 |

Das ML-Modell ist bei allen Horizonten deutlich genauer als die Baseline. Der Vorsprung nimmt mit längerem Horizont ab.

### 2.4 Fehlerarten (alle Horizonte, Prognose → Ist)

| Prognose | Ist | Anzahl | Anteil |
|---|---|---:|---:|
| Grün | Grün | 3 037 109 | 86.35 % |
| Rot | Rot | 246 973 | 7.02 % |
| **Grün** | **Rot** | **94 031** | **2.67 %** |
| Gelb | Gelb | 46 797 | 1.33 % |
| Rot | Grün | 26 118 | 0.74 % |
| Grün | Gelb | 25 878 | 0.74 % |
| Gelb | Rot | 19 689 | 0.56 % |
| Gelb | Grün | 13 749 | 0.39 % |
| Rot | Gelb | 6 912 | 0.20 % |

---

## 3. Einordnung und Grenzen

1. **Die Trefferquote ist durch viele «grüne» Situationen begünstigt.** In 87.5 % aller Fälle war das Parkhaus tatsächlich grün. Eine naive Prognose «immer grün» käme damit bereits auf rund 87 %. Die 93.6–96.3 % des Modells liegen darüber, die Zahl darf aber nicht mit «95 % aller schwierigen Situationen richtig» verwechselt werden. Aussagekräftiger für den Nutzen ist deshalb zusätzlich der Skill-Score gegenüber der Baseline (2.3).
2. **Der kritische Fehler «Grün prognostiziert, tatsächlich Rot» tritt in 2.67 % der Fälle auf** (letzte 30 Tage: 3.44 %). Für Nutzer:innen ist das der ärgerlichste Fehler, weil sie im Vertrauen auf die Prognose anreisen und kein Platz frei ist. Diesen Wert gilt es weiter zu senken.
3. **Die letzten 30 Tage liegen etwas tiefer als der 120-Tage-Schnitt.** In den letzten 30 Tagen waren die Parkhäuser häufiger voll (tatsächlich «rot» in 13.0 % der Fälle gegenüber 10.3 % über 120 Tage). Volle Situationen sind schwieriger vorherzusagen, was die etwas tiefere Trefferquote erklären dürfte.
4. **Das Modell wurde während der Messperiode weiterentwickelt** (u. a. 40 Features ab 07.08.2026, Residual-Modelle pro Parkhaus ab 04.09.2026). Die 120-Tage-Werte mischen damit mehrere Modellversionen; die 30-Tage-Werte zeigen das aktuelle Modell.
5. **Die Ist-Werte stammen aus den öffentlichen Parkleitsystemen.** Deren eigene Messfehler sind nicht bekannt und fliessen in die Auswertung ein.
6. **Die Auswertung misst die technische Prognosequalität (Output), nicht die Wirkung.** Ob Nutzer:innen dank der Prognose tatsächlich besser entscheiden (Outcome), ist damit nicht belegt.

---

## 4. Nachrechnen

Die Zahlen lassen sich direkt aus den Rohdaten ableiten:
- Trefferquote pro Horizont: Feld `by_horizon` in `accuracy_ampel_120d_2026-12-07.json` (`correct / n`)
- Pro Stadt: Feld `by_city_horizon`
- Fehlerarten: Feld `confusion`
- MAE und Skill-Score: Einträge mit `scope = "global"` in `accuracy_summary_120d_2026-12-07.json`

Die Rohdaten wurden über die Schnittstellen `/api/accuracy/ampel?days=120` und `/api/accuracy/summary?days=120` (bzw. `days=30`) des Portals [parkhaus-wetter.roil.ch](https://parkhaus-wetter.roil.ch/) abgerufen.

---

*Erstellt am 07.12.2026. Die Auswertung der Rohdaten und der Entwurf dieser Seite entstanden mit Unterstützung von Claude (Anthropic); Daten, Messmethode und Quellcode stammen aus dem eigenen Projekt.*
