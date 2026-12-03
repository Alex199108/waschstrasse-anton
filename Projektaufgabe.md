# Projektaufgabe: Steuerungssystem für eine Autowaschstraße

Fachinformatiker/-in AE/SI | Lernfelder 10–12 | Rückholtag

## 1. Rahmen

- Umfang Umsetzung: 8–12 Stunden nach Freigabe des Pflichtenhefts
- Sprache: frei wählbar (muss die geforderten Datenstrukturen unterstützen)
- Sozialform: Einzelarbeit (oder Zweierteam nach Absprache)
- KI-Nutzung: erlaubt, muss aber dokumentiert werden (KI-Protokoll). Du musst jede Zeile deines Codes erklären können.
- Oberfläche: Konsole reicht. GUI oder Web ist optional.

## 2. Heute: Pflichtenheft erstellen (8:00 bis 11:00)
Ziel heute: Aus dem Lastenheft entsteht dein eigenes Pflichtenheft. Es liegt bis 11:00 Uhr in einem neuen GitHub-Repository. Der Dozent prüft alle Pflichtenhefte bis zum nächsten Termin und gibt sie frei. Erst nach der Freigabe startet die Umsetzung.

| Zeit | Aufgabe |
|---|---|
| 8:00 – 8:20 | Lastenheft lesen, offene Fragen notieren, Sprache wählen |
| 8:20 – 9:00 | Recherche: Datenstrukturen, Waschstraßen-Ablauf, Zustandsdiagramm. Kapitel 1–4 der Vorlage |
| 9:00 – 9:45 | Kapitel 5–6: Datenstrukturen begründen, Grobentwurf |
| 9:45 – 10:30 | Kapitel 7–8: Testfälle, Zeitplan. Diagramme erstellen |
| 10:30 – 10:50 | Gegenlesen: Ist jede Anforderung prüfbar? Checkliste (Abschnitt 6) abhaken |
| 10:50 – 11:00 | GitHub-Repo anlegen, Dateien pushen, Link an Dozent |
| 11:00 – 11:15 | Puffer, Fragen, Nacharbeit |


Pausen legst du selbst sinnvoll in die Zeiten.

## 3. Lastenheft (Auftraggeber: Waschpark Nordlicht GmbH)

### 3.1 Ausgangslage

Die Waschpark Nordlicht GmbH betreibt eine automatische Waschstraße mit mehreren Stationen. Die bisherige Steuerung ist eine Altlösung, die nicht mehr erweitert werden kann. Ein neues Steuerungs- und Verwaltungssystem soll den Ablauf steuern. Es wird zunächst als Software-Simulation ohne echte Hardware umgesetzt.


### 3.2 Zielsetzung

Das System nimmt Fahrzeuge an, ordnet sie einem Waschprogramm zu, schleust sie durch die Stationen und rechnet die Wäsche ab. Außerdem protokolliert es den Betrieb.

### 3.3 Muss-Anforderungen

1. Fahrzeugannahme: Fahrzeuge (Kennzeichen, Fahrzeugtyp, gewähltes Programm) werden in eine Warteschlange aufgenommen. Es gilt FIFO. Premium-Kunden dürfen eine eigene, bevorzugte Warteschlange nutzen.
2. Waschprogramme: Mindestens drei Programme (z. B. Basic, Standard, Premium). Jedes Programm besteht aus einer festgelegten Abfolge von Stationen und hat einen Preis. Die Programme sind konfigurierbar und nicht hartkodiert.
3. Stationen: Mindestens Vorwäsche, Schaumbürste, Hochdruck, Trocknung. Jede Station hat einen Status (frei, belegt, gestört) und eine Bearbeitungsdauer.
4. Ablaufsteuerung: Die Waschstraße wird in Takten simuliert. Pro Takt rücken Fahrzeuge zur nächsten Station vor. Eine Station nimmt gleichzeitig nur ein Fahrzeug auf.
5. Kundenverwaltung: Kunden und Fahrzeuge sind über das Kennzeichen schnell auffindbar (Schlüssel-Wert-Zugriff). Stammkunden erhalten einen Rabatt.
6. Störungsmanagement: Fällt eine Station aus, wird die Störung gemeldet, das betroffene Fahrzeug gesichert und der Betrieb sinnvoll weitergeführt oder angehalten. Fahrzeuge dürfen nicht verloren gehen.
7. Verlauf und Undo: Die letzten Bedienaktionen (z. B. Fahrzeug aufgenommen, Programm geändert, Fahrzeug storniert) sind in umgekehrter Reihenfolge nachvollziehbar oder rückgängig zu machen.
8. Abrechnung und Statistik: Tagesumsatz, Anzahl gewaschener Fahrzeuge pro Programm und durchschnittliche Wartezeit werden ausgegeben.
9. Bedienung: Menü oder Kommandozeile für Annahme, Takt-Schritt, Statusanzeige, Störung simulieren, Statistik.

### 3.4 Kann-Anforderungen

- Persistenz (Speichern und Laden als JSON, CSV oder Datenbank)
- Zeitgesteuerte Simulation statt Takt-Schritt
- Mehrere parallele Waschbahnen
- Einfache grafische oder Web-Oberfläche
- Wartungsplan für Stationen
- Automatisierte Tests

### 3.5 Technische Rahmenbedingungen

- Lauffähig auf Windows oder Linux ohne kostenpflichtige Software
- Quellcode in einem Git-Repository
- Nachvollziehbare Struktur (Klassen oder Module)
- Eingaben werden validiert. Das Programm darf bei Fehleingaben nicht abstürzen.


### 3.6 Datenstruktur-Pflicht

Setze mindestens vier der folgenden Strukturen sinnvoll ein und begründe jede im Pflichtenheft. Sinnvoll heißt: Die Struktur löst ein echtes Problem.

| Struktur | Naheliegender Einsatz |
|---|---|
| Queue | Warteschlange vor der Anlage, Priorität optional |
| Stack | Undo-Verlauf, Bedienhistorie |
| Liste / ArrayList | Fahrzeuge in der Anlage, Protokoll |
| HashMap / Dictionary | Kundenstamm nach Kennzeichen, Programmkatalog |
| Mehrdimensionales Array | Belegungsmatrix (Bahn x Station x Takt), Statistiktabelle |
| Verkettete Liste (selbst implementiert) | Stationskette der Waschstraße oder Ablaufplan eines Programms |

Pflicht: Mindestens eine Struktur (empfohlen: verkettete Liste oder Queue) implementierst du selbst und übernimmst sie nicht aus der Standardbibliothek.

### 3.7 Abnahmekriterien

- Alle Muss-Anforderungen sind demonstrierbar.
- Das Testszenario (Abschnitt 5) läuft fehlerfrei durch.
- Pflichtenheft und Dokumentation liegen vollständig vor.

## 4. Gesamtaufgabe und Phasen

- Phase 1 (heute): Pflichtenheft erstellen und im GitHub-Repo ablegen
- Freigabe durch den Dozenten
- Phase 2 (8–12 Stunden): Umsetzung gemäß Pflichtenheft, regelmäßige Commits, Abweichungen im Änderungsprotokoll festhalten
- Phase 3: Tests, Dokumentation, kurze Demo (5–10 Minuten), Abgabe nach Absprache

## 5. Testszenario (Vorgabe für alle)

Dein Pflichtenheft muss Testfälle enthalten, die dieses Szenario abdecken.

1. Fünf Fahrzeuge werden aufgenommen: zwei Basic, zwei Standard, ein Premium mit Vorrang.
2. Es werden 10 Takte simuliert. Die Reihenfolge der Einfahrt wird geprüft.
3. In Takt 4 fällt die Station Hochdruck aus. Das System reagiert gemäß Pflichtenheft.
4. Ein Fahrzeug wird storniert, danach wird die Aktion per Undo zurückgenommen.
5. Ein unbekanntes Kennzeichen wird abgefragt, ein Stammkunde erhält Rabatt.
6. Die Statistik wird ausgegeben und mit der Handrechnung verglichen.

## 6. Checkliste Abgabe heute (bis 11:00)

- [ ] Repo ist angelegt (Name z. B. waschstrasse-nachname) und der Dozent hat Zugriff (öffentlich oder eingeladen)
- [ ] Datei docs/pflichtenheft.md ist ausgefüllt, alle Kapitel 1–8 sind vorhanden
- [ ] Jede funktionale Anforderung hat eine ID und ist prüfbar (messbar, mit Soll-Verhalten)
- [ ] Mindestens vier Datenstrukturen sind begründet, eine davon als Eigenbau
- [ ] Mindestens 10 Testfälle mit Soll-Ergebnis, das Szenario aus Abschnitt 5 ist abgedeckt
- [ ] Mindestens ein Diagramm (Klassen- oder Zustandsdiagramm) ist eingebunden (Bild oder Mermaid)
- [ ] Zeitplan mit Meilensteinen für 8–12 Stunden liegt vor
- [ ] Dateien sind committed und gepusht, Link an den Dozenten gesendet

## 7. Abgabeumfang am Ende des Projekts

1. Pflichtenheft (final, mit Änderungsprotokoll)
2. Architektur- und Entwurfsdokumentation
3. Datenstruktur-Begründung (Einsatzort, Alternativen, Laufzeit grob, Entscheidungsgrund)
4. Code-Dokumentation und README mit Startanleitung
5. Testprotokoll (Soll/Ist, Fehler und Behebung)
6. Benutzerhandbuch (1–2 Seiten)
7. KI-Nutzungsprotokoll (Tool, Zweck, Kern-Prompts, übernommen/geändert, wie geprüft)
8. Reflexion (halbe Seite)

## 8. Bewertung (100 Punkte)

| Kriterium | Punkte |
|---|---|
| Pflichtenheft (Qualität, Prüfbarkeit, Vollständigkeit) | 15 |
| Funktionalität (Muss-Anforderungen) | 25 |
| Datenstrukturen (sinnvoll, begründet, Eigenbau) | 20 |
| Codequalität (Struktur, Lesbarkeit, Fehlerbehandlung) | 10 |
| Tests und Testprotokoll | 10 |
| Dokumentation inkl. KI-Protokoll | 15 |
| Präsentation, Erklärbarkeit des Codes | 5 |


