# Solace Health Clinics – Statistics & A/B Testing

**Statistical Data Analysis | Hypothesis Testing | Experimental Design | Healthcare Analytics**

Ein Data-Analytics-Portfolio-Projekt zur statistischen Untersuchung von Klinikterminen, zur Optimierung des Terminmanagements und zur Entwicklung eines methodisch geeigneten A/B-Testdesigns.

`Python` · `Pandas` · `NumPy` · `SciPy` · `Statsmodels` · `Matplotlib` · `Seaborn`

---

## 1. Executive Summary

Solace Health Clinics steht vor der Herausforderung,
Wartezeiten zu reduzieren, versäumte Termine zu vermeiden
und die Terminorganisation datenbasiert zu verbessern.

Dieses Projekt verbindet explorative Datenanalyse,
statistische Hypothesentests, Regressionsmodelle,
Robustheitsprüfungen und experimentelles Design.

Im Mittelpunkt stehen die statistische Signifikanz,
die praktische Relevanz der Ergebnisse, die Qualität
der Datengrundlage und die methodische Belastbarkeit
datenbasierter Entscheidungen.

### Zentrale Erkenntnisse

| Analysebereich | Ergebnis |
|---|---|
| Datenqualität | 9 zusätzliche identische Datensätze entfernt |
| Analysedatensatz | 1.200 eindeutige Kliniktermine |
| Patientenstruktur | 1.180 unterschiedliche Patienten |
| Fehlende Zufriedenheitsangaben | 123 (10,25 %) |
| Versäumte Termine | 129 (10,75 %) |
| No-show-Rate bei Urgent-Terminen | 17,17 % |
| Durchschnittliche Wartezeit Downtown | 12,18 Minuten |
| Durchschnittliche Wartezeit Riverside | 20,76 Minuten |
| Standortdifferenz | +8,58 Minuten |
| Effektstärke des Standortunterschieds | Cohen's d = 1,042 |
| SMS-A/B-Test: angestrebte No-show-Reduktion | 2 Prozentpunkte |
| Angestrebte statistische Power | 80 % |
| Erforderliche auswertbare Stichprobe | 6.890–8.036 Patienten, abhängig von der Planungsannahme |
| Referenzszenario mit vier Standorten | 7.254 zu randomisierende Patienten, rund 24 Monate Rekrutierungsdauer |

### Managemententscheidung

**Downtown:** Das durchschnittliche Serviceziel von
15 Minuten wird in den untersuchten Daten statistisch
signifikant unterschritten.

**Riverside:** Die längeren Wartezeiten rechtfertigen
eine priorisierte betriebliche Ursachenanalyse.
Eine unmittelbare Personalverschiebung lässt sich
aus den Ergebnissen allein nicht ableiten.

**SMS-A/B-Test:** Der ursprüngliche Versuchsplan
ermöglicht keinen belastbaren kausalen Wirksamkeitsnachweis.
Empfohlen wird ein patientenbezogenes, standortstratifiziertes
und ausreichend dimensioniertes randomisiertes Experiment.

Die Wirksamkeit von SMS-Erinnerungen ist bislang
nicht empirisch nachgewiesen.

Die Ergebnisse basieren auf synthetischen Kursdaten
und sind nicht unmittelbar auf reale Kliniken übertragbar.

---

## 2. Business-Fragestellung

**Was kann Solace Health Clinics aus den Termindaten über Wartezeiten ableiten, und wie lässt sich prüfen, ob SMS-Erinnerungen versäumte Termine reduzieren?**

Die Untersuchung verfolgt vier analytische Teilziele:

- Bewertung der Datenqualität und statistischer Zusammenhänge.
- Prüfung, ob die durchschnittliche Wartezeit in Downtown unter 15 Minuten liegt.
- Statistischer Vergleich der Wartezeiten zwischen Riverside und Downtown.
- Bewertung und Weiterentwicklung eines A/B-Testdesigns für SMS-Erinnerungen.

---

## 3. Datengrundlage

Die Analyse basiert auf vollständig synthetischen Kursdaten, die von MSIT im Rahmen des Ausbildungsmoduls Statistics & A/B Testing bereitgestellt wurden.

| Merkmal | Beschreibung |
|---|---|
| Datenquelle | MSIT – synthetische Kliniktermindaten |
| Rohdatensätze | 1.209 |
| Ursprüngliche Variablen | 14 |
| Bereinigte Datensätze | 1.200 |
| Unterschiedliche Patienten | 1.180 |
| Klinikstandorte | 4 |
| Beobachtungszeitraum | 05.01.2026–05.04.2026 |
| Beobachtungseinheit | Kliniktermin |

Die unveränderte Kursdatei und die Dokumentation ihrer Datenintegrität befinden sich im Verzeichnis [data](data/).

---

## 4. Analytischer Ansatz

| Checkpoint | Schwerpunkt | Methodische Umsetzung |
|---|---|---|
| 1 | Datenqualität und statistische Zusammenhänge | Datenbereinigung, deskriptive Statistik, Korrelationsanalyse, Regression und Chi-Quadrat-Test |
| 2 | Wartezeiten in Downtown | Einstichproben-t-Test, Konfidenzintervalle, Effektstärken und Robustheitsprüfungen |
| 3 | Vergleich der Klinikstandorte | Welch-t-Test, Mann-Whitney-U-Test, Sensitivitätsanalysen und Kontrolle potenzieller Störvariablen |
| 4 | Experimentelles Design | Bewertung der Randomisierung, Power-Analyse, Stichprobengröße, MDE und alternatives A/B-Testdesign |

Ergänzende Verfahren berücksichtigen Patientenabhängigkeiten, multiple Hypothesentests und methodische Unsicherheiten.

---

## 5. Handlungsempfehlungen

### Datenqualität verbessern

Fehlwertmuster, ungewöhnliche Beobachtungen und die fachliche Plausibilität einzelner Terminmerkmale sollten systematisch untersucht werden.

### Wartezeiten gezielt optimieren

Standortbezogene Unterschiede sollten unter Berücksichtigung ihrer statistischen und praktischen Relevanz untersucht werden.

### Patientenabhängigkeiten berücksichtigen

Wiederholte Termine derselben Person können statistische Abhängigkeiten verursachen und sollten bei der Wahl geeigneter Analyseverfahren berücksichtigt werden.

### A/B-Testdesign weiterentwickeln

Die Wirksamkeit von SMS-Erinnerungen sollte mit einem geeigneten randomisierten Versuchsdesign, klar definierten Zielgrößen und einer ausreichenden Stichprobengröße untersucht werden.

---

## 6. Statistische und technische Kompetenzen

| Kompetenzbereich | Methoden und Werkzeuge |
|---|---|
| Datenqualität | Missing-Value-Analyse, Duplikatprüfung, Plausibilitätsprüfung und IQR-Verfahren |
| Deskriptive Statistik | Lage- und Streuungsmaße, Häufigkeitsverteilungen |
| Wahrscheinlichkeitsmodelle | Statistische Wahrscheinlichkeitsverteilungen |
| Hypothesentests | Einstichproben-t-Test, Welch-t-Test, Chi-Quadrat-Test und Mann-Whitney-U-Test |
| Statistische Modellierung | Lineare und logistische Regression |
| Inferenzstatistik | Standardfehler, Konfidenzintervalle und Effektstärken |
| Robustheit | Sensitivitätsanalysen und clusterrobuste Verfahren |
| Multiple Hypothesentests | Holm-Bonferroni-Korrektur |
| A/B Testing | Power-Analyse, MDE und experimentelles Design |
| Reproduzierbarkeit | SHA-256-Fingerabdrücke und automatisierte Qualitätskontrollen |
| Visualisierung | Matplotlib und Seaborn |

---

## 7. Methodische Grenzen

- Die Ergebnisse basieren auf synthetischen Kursdaten und sind nicht unmittelbar auf reale Kliniken übertragbar.
- Beobachtungsdaten erlauben keinen unmittelbaren Nachweis kausaler Zusammenhänge.
- Fehlende Zufriedenheitsangaben können Selektionsverzerrungen verursachen.
- Wiederholte Patientenbesuche können die Annahme unabhängiger Beobachtungen verletzen.
- Statistische Signifikanz ist nicht automatisch mit praktischer Relevanz gleichzusetzen.
- Die Wirksamkeit von SMS-Erinnerungen ist durch das entwickelte Versuchsdesign noch nicht empirisch nachgewiesen.

---

## 8. Projektdokumentation

| Dokument | Beschreibung |
|---|---|
| [Statistisches Analyse-Notebook](notebooks/Solace_Health_Statistics_Suryandi.ipynb) | Vollständige statistische Analyse mit Python |
| [Notebook in Google Colab öffnen](https://colab.research.google.com/github/andysuryandi/solace-health-statistics-ab-testing/blob/main/notebooks/Solace_Health_Statistics_Suryandi.ipynb) | Interaktive Ausführung der Analyse |
| [Management Summary](reports/Solace_Management_Summary.pdf) | Zentrale Erkenntnisse und Handlungsempfehlungen |
| [Checkpoint-Dokumentation 1–4](reports/Solace_Checkpoints_1-4.pdf) | Statistische Analysen und methodische Entscheidungen |
| [Abschlusspräsentation](presentation/Solace_Health_Clinics_Presentation.pdf) | Visuelle Zusammenfassung der Projektergebnisse |
| [Datendokumentation](data/README.md) | Datenherkunft und Datenintegrität |
| [Notebook-Dokumentation](notebooks/README.md) | Analyseaufbau, Methoden und Reproduzierbarkeit |
| [Reports-Dokumentation](reports/README.md) | Übersicht der Ergebnisberichte |
| [Python-Abhängigkeiten](requirements.txt) | Validierte direkte Paketanforderungen |

---

## 9. Repository-Struktur

```text
solace-health-statistics-ab-testing/
├── data/
│   ├── README.md
│   └── solace_visits.csv
├── notebooks/
│   ├── README.md
│   ├── Solace_Dependency_Validation.ipynb
│   ├── Solace_Health_Statistics_Suryandi.ipynb
│   └── Solace_Portfolio_Preparation.ipynb
├── presentation/
│   └── Solace_Health_Clinics_Presentation.pdf
├── reports/
│   ├── README.md
│   ├── Solace_Checkpoints_1-4.pdf
│   └── Solace_Management_Summary.pdf
├── README.md
└── requirements.txt
```

Das statistische Analyse-Notebook bildet den analytischen
Kern des Projekts. Die ergänzenden technischen Notebooks
dokumentieren die Validierung der Python-Abhängigkeiten
sowie die Vorbereitung und Qualitätssicherung
der Portfolio-Version.

---

## 10. Reproduzierbarkeit und Qualitätssicherung

Die statistische Analyse wurde mit Python in Google Colab
entwickelt. Die Reproduzierbarkeit ausgewählter
numerischer und datenbezogener Referenzergebnisse
wurde unter einer dokumentierten Referenzumgebung
erfolgreich geprüft.

### Validierte Referenzumgebung

| Komponente | Version / Information |
|---|---|
| Python | 3.13.18 |
| Implementierung | CPython |
| Betriebssystem | Linux |
| Architektur | x86_64 |
| Laufzeitumgebung | Google Colab |

Die sechs direkten Python-Abhängigkeiten sind in der
[requirements.txt](requirements.txt) dokumentiert.

### Dokumentierte technische Validierung

Referenzvalidierung: **17.12.2026**

| Prüfbereich | Dokumentiertes Ergebnis |
|---|---|
| Validierung der Python-Abhängigkeiten | Erfolgreich |
| Technische Bereinigung der Referenzversion | 40/40 PASS |
| Unabhängige Kontrolle der bereinigten Referenzdatei | 16/16 PASS |
| GitHub-Integritätsprüfung der damaligen Referenzversion | 6/6 PASS |
| Referenzumgebung | 9/9 PASS |
| Numerische Referenzprüfungen | 15/15 PASS |
| IQR-Referenzprüfungen | 3/3 PASS |
| DataFrame-SHA-256-Referenzprüfungen | 2/2 PASS |
| Abschließende numerische und datenbezogene Referenzprüfungen | 20/20 PASS |
| Maximale absolute Referenzabweichung | 0 |

Die dokumentierten Prüfergebnisse beziehen sich auf
den jeweils geprüften Referenzstand.

### Fachliche Aktualisierung

Im Rahmen der abschließenden Qualitätskontrolle wurde
die Interpretation der Odds Ratio in der Gesamtzusammenfassung
fachlich präzisiert.

Für eine technisch bereinigte Veröffentlichungskopie
dieser Korrektur wurden zusätzlich folgende Prüfungen
erfolgreich durchgeführt:

| Prüfbereich | Ergebnis |
|---|---|
| Kontrollierte Markdown-Aktualisierung | 20/20 PASS |
| Validierung der Download-Datei | 3/3 PASS |

Diese Prüfungen beziehen sich auf die separat erzeugte
bereinigte Release-Datei und nicht auf die aktuell
veröffentlichte GitHub-Datei.

### Aktueller technischer Veröffentlichungsstand

Die aktuell veröffentlichte Notebook-Version enthält
die fachliche Korrektur, jedoch weiterhin Colab-spezifische
Metadaten und interaktive HTML-Ausgaben.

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
| Vollständige technische Bereinigung | Nicht bestätigt |

Die aktuelle Notebook-Version wird bewusst beibehalten.
Die früheren technischen Integritätsprüfungen dürfen
daher nicht uneingeschränkt auf diese Version
übertragen werden.

### Analyse ausführen

1. Das veröffentlichte Analyse-Notebook in Google Colab öffnen.
2. Die dokumentierte Python-Umgebung kontrollieren.
3. Bei Bedarf die erforderlichen Bibliotheken installieren.
4. Die Laufzeitumgebung neu starten.
5. Alle Zellen des Analyse-Notebooks ausführen.
6. Die abschließenden Referenzprüfungen kontrollieren.

Eine persönliche Google-Drive-Authentifizierung ist
für den regulären Datenimport nicht erforderlich.

Die ergänzenden technischen Notebooks dokumentieren
frühere Validierungs- und Veröffentlichungsschritte.
Sie enthalten versionsgebundene Referenzwerte und sind
nicht Bestandteil der regulären statistischen Analyse.

Weitere technische Informationen befinden sich in der
[Notebook-Dokumentation](notebooks/README.md).

### Technische Einschränkungen

Die Reproduzierbarkeit ausgewählter Referenzergebnisse
wurde unter der dokumentierten Linux-Colab-Umgebung
bestätigt.

Eine vollständige plattformübergreifende Validierung
wurde nicht durchgeführt.

Die bestandenen Qualitätsprüfungen unterstützen die
rechnerische Konsistenz und technische Nachvollziehbarkeit.
Sie bestätigen nicht automatisch die fachliche Datenqualität,
statistische Validität oder kausale Identifizierbarkeit.

### Veröffentlichungsstatus

Das statistische Analyse-Notebook, die Datengrundlage,
die Ergebnisberichte, die Abschlusspräsentation und
die dokumentierten Python-Abhängigkeiten sind auf
GitHub verfügbar.

Die Ergebnisberichte und die Abschlusspräsentation
wurden im Rahmen der abschließenden fachlichen
Qualitätskontrolle aktualisiert.

Die abschließende Datenschutzprüfung und die Klärung
der Veröffentlichungsrechte der Kursdaten bleiben offen.

---

## 10. Reproduzierbarkeit und Qualitätssicherung

Die statistische Analyse wurde mit Python in Google Colab
entwickelt und unter einer dokumentierten Referenzumgebung
erfolgreich reproduziert.

### Validierte Referenzumgebung

| Komponente | Version / Information |
|---|---|
| Python | 3.13.18 |
| Betriebssystem | Linux |
| Architektur | x86_64 |
| Laufzeitumgebung | Google Colab |

Die sechs direkten Python-Abhängigkeiten sind in der
[requirements.txt](requirements.txt) dokumentiert.

### Technische Validierung

Letzte technische Validierung: **17.12.2026**

| Prüfbereich | Ergebnis |
|---|---|
| Validierung der Python-Abhängigkeiten | Erfolgreich |
| Technische Notebook-Bereinigung | 40/40 PASS |
| Unabhängige Dateikontrolle | 16/16 PASS |
| GitHub-Integritätsprüfung | 6/6 PASS |
| Reproduzierbarkeit der Referenzumgebung | 9/9 PASS |
| Abschließende statistische Referenzprüfungen | 20/20 PASS |
| Maximale absolute Referenzabweichung | 0 |

### Analyse ausführen

1. Das veröffentlichte Analyse-Notebook in Google Colab öffnen.
2. Die dokumentierte Python-Umgebung kontrollieren.
3. Bei Bedarf die erforderlichen Bibliotheken installieren.
4. Die Laufzeitumgebung neu starten.
5. Alle Notebook-Zellen ausführen.
6. Die abschließenden Referenzprüfungen kontrollieren.

Eine persönliche Google-Drive-Authentifizierung ist
für den Datenimport nicht erforderlich.

Weitere technische Informationen befinden sich in der
[Notebook-Dokumentation](notebooks/README.md).

### Technische Einschränkungen

Die Reproduzierbarkeit wurde unter der dokumentierten
Linux-Colab-Referenzumgebung bestätigt.

Eine vollständige plattformübergreifende Validierung
wurde nicht durchgeführt.

Die bestandenen Qualitätsprüfungen bestätigen die
technische und numerische Konsistenz der geprüften
Referenzwerte, nicht automatisch die statistische
oder kausale Validität.

### Veröffentlichungsstatus

Das vollständige Analyse-Notebook, die Datengrundlage,
die Ergebnisberichte, die Abschlusspräsentation und
die dokumentierten Python-Abhängigkeiten sind auf
GitHub verfügbar.

Die technische Integrität des Analyse-Notebooks und
die Reproduzierbarkeit der geprüften Referenzergebnisse
wurden unter der dokumentierten Google-Colab-Umgebung
erfolgreich bestätigt.

---

## 11. Fazit

Dieses Projekt demonstriert einen strukturierten analytischen Entscheidungsprozess – von der Datenqualitätsprüfung über statistische Hypothesentests bis zur Entwicklung eines experimentellen Forschungsdesigns.

Der Schwerpunkt liegt auf nachvollziehbaren, methodisch fundierten und geschäftlich relevanten Erkenntnissen.

---

## Autor

**Andy Suryandi**

Data Analyst in Weiterbildung

Schwerpunkte: Data Analytics, Statistical Analysis, A/B Testing, SQL, Python und Business Intelligence.

[GitHub Portfolio](https://github.com/andysuryandi)

---

*Dieses Projekt entstand im Rahmen des Ausbildungsmoduls Statistics & A/B Testing bei MSIT und dient Bildungs-, Demonstrations- und Portfoliozwecken.*
