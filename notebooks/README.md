# Statistische Analyse und A/B Testing

Dieses Verzeichnis ist für das zentrale Analyse-Notebook des Projekts **Solace Health Clinics – Statistics & A/B Testing** vorgesehen.

## Analyseziel

Statistische Untersuchung von Klinikterminen, Wartezeiten und versäumten Terminen sowie Entwicklung eines methodisch geeigneten A/B-Testdesigns zur Untersuchung der Wirksamkeit von SMS-Erinnerungen.

## Notebook-Struktur

| Abschnitt | Analytischer Schwerpunkt |
|---|---|
| 1. Einführung | Projektkontext, Forschungsfragen und Zielsetzung |
| 2. Datenquelle und Reproduzierbarkeit | Datenimport, Datenintegrität und Analyseumgebung |
| 3. Checkpoint 1 | Explorative und statistische Datenanalyse |
| 4. Checkpoint 2 | Statistische Untersuchung der Wartezeiten in Downtown |
| 5. Checkpoint 3 | Statistischer Vergleich der Klinikstandorte |
| 6. Checkpoint 4 | Bewertung und Weiterentwicklung des A/B-Testdesigns |
| 7. Methodische Grenzen und Qualitätssicherung | Limitationen, multiple Hypothesentests und technische Reproduzierbarkeit |
| 8. Gesamtzusammenfassung | Zentrale Erkenntnisse und Handlungsempfehlungen |

## Statistische Methoden

- Deskriptive Statistik und Wahrscheinlichkeitsverteilungen
- Pearson-Korrelation
- Lineare und logistische Regression
- Chi-Quadrat-Test
- Einstichproben-t-Test und Welch-t-Test
- Mann-Whitney-U-Test
- Konfidenzintervalle, Standardfehler und Effektstärken
- Clusterrobuste Verfahren und Sensitivitätsanalysen
- Holm-Bonferroni-Korrektur
- Power-Analyse und Minimum Detectable Effect (MDE)

## Technische Voraussetzungen

Die Analyse wurde mit Python in Google Colab entwickelt.

| Bibliothek | Verwendungszweck |
|---|---|
| Pandas | Datenverarbeitung und Datenqualitätsprüfung |
| NumPy | Numerische Berechnungen |
| Matplotlib | Datenvisualisierung |
| Seaborn | Statistische Visualisierung |
| SciPy | Statistische Tests und Wahrscheinlichkeitsmodelle |
| Statsmodels | Statistische Modellierung und Power-Analyse |

Die konkreten Paketversionen werden für die Portfolio-Veröffentlichung gesondert dokumentiert.

## Reproduzierbarkeit und Qualitätssicherung

Das Analyse-Notebook verwendet einen plattformunabhängigen Datenimport und automatisierte Qualitätskontrollen.

Die Qualitätssicherung umfasst insbesondere:

- Validierung der Datenquelle und Datensatzdimension
- SHA-256-Prüfung der standardisierten Datenrepräsentationen
- Prüfung fehlender Werte, Duplikate und Datentypen
- Statistische Konsistenz- und Robustheitsprüfungen
- Dokumentation der Analyseumgebung
- Abschließende technische Referenzprüfungen

## Methodische Abgrenzung

Die Analyse basiert auf vollständig synthetischen Kursdaten. Statistische Signifikanz, praktische Relevanz und methodische Einschränkungen werden getrennt beurteilt.

Zusammenhänge aus Beobachtungsdaten werden nicht als kausale Wirkungsnachweise interpretiert.

Die Wirksamkeit von SMS-Erinnerungen soll durch ein geeignetes randomisiertes Versuchsdesign untersucht werden.

## Veröffentlichungsstatus

Das Analyse-Notebook befindet sich in der technischen Veröffentlichungsvorbereitung. Die Freigabe erfolgt nach Abschluss der ausstehenden Integritäts-, Datenschutz- und Reproduzierbarkeitsprüfungen.

## Projektnavigation

- [Projektübersicht](../README.md)
- [Datengrundlage](../data/)
- [Management Summary](../reports/Solace_Management_Summary.pdf)
- [Checkpoint-Dokumentation 1–4](../reports/Solace_Checkpoints_1-4.pdf)
- [Abschlusspräsentation](../presentation/Solace_Health_Clinics_Presentation.pdf)
