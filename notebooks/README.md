# Statistische Analyse und A/B Testing

Dieses Verzeichnis enthält das zentrale Analyse-Notebook
des Projekts **Solace Health Clinics – Statistics & A/B Testing**.

## 1. Analyse-Notebook

- [Notebook auf GitHub ansehen](./Solace_Health_Statistics_Suryandi.ipynb)
- [Notebook in Google Colab öffnen](https://colab.research.google.com/github/andysuryandi/solace-health-statistics-ab-testing/blob/main/notebooks/Solace_Health_Statistics_Suryandi.ipynb)

## 2. Analyseziel

Statistische Untersuchung von Klinikterminen, Wartezeiten
und versäumten Terminen sowie Entwicklung eines methodisch
geeigneten A/B-Testdesigns zur Untersuchung der Wirksamkeit
von SMS-Erinnerungen.

## 3. Notebook-Struktur

| Abschnitt | Analytischer Schwerpunkt |
|---|---|
| 1. Einführung | Projektkontext, Forschungsfragen und Zielsetzung |
| 2. Datenquelle und Reproduzierbarkeit | Datenimport, Datenintegrität und Analyseumgebung |
| 3. Checkpoint 1 | Datenqualität, deskriptive Statistik und Zusammenhänge |
| 4. Checkpoint 2 | Einseitiger Test zur Downtown-Wartezeit |
| 5. Checkpoint 3 | Wartezeiten in Riverside und Downtown |
| 6. Checkpoint 4 | Prüfung und Neuentwurf des SMS-A/B-Tests |
| 7. Grenzen der Analyse | Methodische Einschränkungen |
| 8. Gesamtzusammenfassung | Zentrale Erkenntnisse und Handlungsempfehlungen |

Das Notebook umfasst 192 Zellen, darunter 125 Markdown-Zellen
und 67 Code-Zellen, sowie 18 gespeicherte Visualisierungen.

## 4. Statistische Methoden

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

## 5. Technische Voraussetzungen

### Validierte Referenzumgebung

| Komponente | Version / Information |
|---|---|
| Python | 3.13.18 |
| Implementierung | CPython |
| Betriebssystem | Linux |
| Architektur | x86_64 |
| Laufzeitumgebung | Google Colab |

### Python-Abhängigkeiten

| Bibliothek | Version | Verwendungszweck |
|---|---|---|
| Pandas | 2.2.3 | Datenverarbeitung und Datenqualität |
| NumPy | 2.4.6 | Numerische Berechnungen |
| Matplotlib | 3.10.0 | Statistische Visualisierungen |
| Seaborn | 0.13.2 | Explorative Visualisierungen |
| SciPy | 1.16.3 | Statistische Tests und Verteilungen |
| Statsmodels | 0.15.0 | Regression, Power und Mehrfachtests |

Die direkten Python-Abhängigkeiten sind in der
[requirements.txt](../requirements.txt) dokumentiert.

Installation bei Bedarf:

    python -m pip install -r requirements.txt

Die Installation erfolgt aus dem Hauptverzeichnis
des lokal verfügbaren Repositorys.

## 6. Ausführung und Reproduzierbarkeit

### Ausführung in Google Colab

1. Das Analyse-Notebook über den Colab-Link öffnen.
2. Die Python-Umgebung und Paketversionen kontrollieren.
3. Bei Bedarf die dokumentierten Abhängigkeiten installieren.
4. Die Laufzeitumgebung neu starten.
5. Alle Zellen des Analyse-Notebooks ausführen.
6. Den abschließenden Bericht zur Reproduzierbarkeit prüfen.

Der Datenimport erfolgt über eine lokale CSV-Datei oder
direkt über GitHub. Eine persönliche Google-Drive-
Authentifizierung ist für den regulären Datenimport
nicht erforderlich.

### Dokumentierte Referenzvalidierung

Referenzvalidierung: **17.12.2026**

| Prüfbereich | Dokumentiertes Ergebnis |
|---|---|
| Referenzumgebung | 9/9 PASS |
| Datenimportprüfung | 4/4 PASS |
| Numerische Konsistenzprüfungen | 15/15 PASS |
| IQR-Referenzprüfungen | 3/3 PASS |
| DataFrame-SHA-256-Referenzprüfungen | 2/2 PASS |
| Abschließende numerische und datenbezogene Referenzprüfungen | 20/20 PASS |
| Maximale absolute Referenzabweichung | 0 |

Die damalige bereinigte Referenzversion wurde über GitHub
in Google Colab geöffnet und nach einem Neustart der
Laufzeitumgebung vollständig ausgeführt.

Alle 20 abschließenden Referenzprüfungen stimmten mit
dem zuvor gesicherten Analysestand überein.

Diese Ergebnisse beziehen sich auf die damals geprüfte
Notebook-Version. Eine erneute vollständige Ausführung
der aktuell veröffentlichten Version wurde im Rahmen
dieser abschließenden Veröffentlichungskontrolle
nicht unabhängig bestätigt.

## 7. Technische Notebook-Integrität

### Validierung der bereinigten Referenzversion

Im Rahmen der Portfolio-Vorbereitung wurde eine technisch
bereinigte Notebook-Version erstellt, um unnötige
personenbezogene Ausführungsmetadaten und interaktive
Colab-Bestandteile zu entfernen.

Python-Quelltexte, Markdown-Inhalte, statistische
Ergebnisse, Tabellen und Visualisierungen wurden
bei dieser Bereinigung erhalten.

| Prüfserie | Dokumentiertes Ergebnis |
|---|---|
| Technische Notebook-Bereinigung | 40/40 PASS |
| Unabhängige Dateikontrolle | 16/16 PASS |
| GitHub-Integritätsprüfung der damaligen Referenzversion | 6/6 PASS |

### Fachliche Aktualisierung

Die Interpretation der Odds Ratio wurde in der
abschließenden Gesamtzusammenfassung präzisiert.

Für eine separat erzeugte, technisch bereinigte
Release-Datei wurden folgende Prüfungen durchgeführt:

| Prüfserie | Ergebnis |
|---|---|
| Kontrollierte Markdown-Aktualisierung | 20/20 PASS |
| Validierung der Download-Datei | 3/3 PASS |

### Aktuell veröffentlichte Notebook-Version

| Merkmal | Aktueller Stand |
|---|---|
| Notebook-Zellen | 192 |
| Markdown-Zellen | 125 |
| Code-Zellen | 67 |
| Gespeicherte Ausgaben | 348 |
| Gespeicherte Visualisierungen | 18 |
| Gespeicherte Python-Fehler | 0 |
| Dateigröße | 4.113.938 Bytes |
| Byteidentität mit der bereinigten Release-Datei | Nicht gegeben |
| Colab-spezifische Metadaten | Vorhanden |
| Interaktive HTML-Ausgaben | Vorhanden |
| Vollständige technische Bereinigung | Nicht bestätigt |

Die aktuell veröffentlichte Version enthält die
fachliche Korrektur der Odds-Ratio-Interpretation.

Die früheren technischen Integritätsprüfungen dürfen
jedoch nicht uneingeschränkt auf diese Notebook-Version
übertragen werden.

### Ergänzende technische Notebooks

| Notebook | Funktion |
|---|---|
| [Solace_Dependency_Validation.ipynb](./Solace_Dependency_Validation.ipynb) | Validierung der Python-Abhängigkeiten |
| [Solace_Portfolio_Preparation.ipynb](./Solace_Portfolio_Preparation.ipynb) | Technische Portfolio-Vorbereitung und Qualitätssicherung |

Diese Notebooks dokumentieren frühere technische
Arbeitsschritte und enthalten versionsgebundene
Referenzwerte.

Sie sind für die reguläre Ausführung der statistischen
Analyse nicht erforderlich.

Die abschließende Datenschutzprüfung der veröffentlichten
Notebook-Dateien bleibt offen.

## 7. Technische Notebook-Integrität

Die veröffentlichte Portfolio-Version wurde technisch
bereinigt, um unnötige personenbezogene Ausführungsmetadaten
und interaktive Colab-Bestandteile zu entfernen.

Python-Quelltexte, Markdown-Inhalte, statistische Ergebnisse,
Tabellen und Visualisierungen wurden dabei erhalten.

| Prüfserie | Ergebnis |
|---|---|
| Technische Notebook-Bereinigung | 40/40 PASS |
| Unabhängige Dateikontrolle | 16/16 PASS |
| GitHub-Integritätsprüfung | 6/6 PASS |

## 8. Methodische und technische Abgrenzung

Die Analyse basiert laut Auskunft von MSIT auf vollständig
synthetisch erzeugten Kursdaten.

Statistische Signifikanz, praktische Relevanz und methodische
Einschränkungen werden getrennt beurteilt.

Zusammenhänge aus Beobachtungsdaten werden nicht als
kausale Wirkungsnachweise interpretiert.

Die Wirksamkeit von SMS-Erinnerungen soll durch ein
geeignetes randomisiertes Versuchsdesign untersucht werden.

Die bestandenen Qualitätsprüfungen bestätigen die technische
und numerische Konsistenz der geprüften Referenzwerte,
nicht automatisch die statistische oder kausale Validität.

Die vollständige plattformübergreifende Reproduzierbarkeit
wurde nicht getestet. Die requirements.txt dokumentiert
die direkten Analysebibliotheken, stellt jedoch keine
vollständige Sperrdatei aller transitiven Abhängigkeiten dar.

## 9. Projektnavigation

- [Projektübersicht](../README.md)
- [Datengrundlage](../data/)
- [Python-Abhängigkeiten](../requirements.txt)
- [Management Summary](../reports/Solace_Management_Summary.pdf)
- [Checkpoint-Dokumentation 1–4](../reports/Solace_Checkpoints_1-4.pdf)
- [Abschlusspräsentation](../presentation/Solace_Health_Clinics_Presentation.pdf)
