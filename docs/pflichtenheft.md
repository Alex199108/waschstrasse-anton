# Pflichtenheft: Steuerungssystem Waschstraße

| | |
|---|---|
| Projekt | Steuerungssystem Autowaschstraße (Waschpark Nordlicht GmbH) |
| Autor | Anton Alexandru Razvan |
| Version | 0.1 |
| Datum | 03.12.2026 |
| Status | Zur Freigabe |

## 1. Zielbestimmung und Abgrenzung

### 1.1 Zielbeschreibung

Ich entwickle eine Konsolenanwendung in JavaScript (Node.js), die eine Waschstraße mit vier Stationen simuliert. Der Bediener nimmt Fahrzeuge an, wählt ein Programm und schaltet die Anlage Takt für Takt weiter. Das System rechnet ab, reagiert auf Störungen, kann Aktionen rückgängig machen und zeigt am Ende eine Statistik.

### 1.2 Muss-Ziele

Alle Muss-Anforderungen 1–9 aus dem Lastenheft werden umgesetzt (Details in Kapitel 2).

### 1.3 Kann-Ziele

- Automatisierte Tests mit `node --test`

Andere Kann-Ziele mache ich nicht, damit die Zeit (8–12 h) für die Muss-Anforderungen reicht.

### 1.4 Abgrenzung

Keine Hardware, keine echte Zahlung, keine GUI, nur eine Waschbahn, kein Speichern des Betriebs.

### 1.5 Annahmen

| Nr. | Unklarheit | Annahme |
|---|---|---|
| A1 | Stationen | 4 Stationen in fester Reihenfolge: Vorwäsche → Schaumbürste → Hochdruck → Trocknung. Dauer pro Station in der Konfiguration, Standard 1 Takt. |
| A2 | Programme | Jedes Fahrzeug fährt durch alle Stationen (Förderband). Das Programm bestimmt, wo behandelt wird, und den Preis: Basic 8 € (ohne Schaumbürste), Standard 12 €, Premium 18 €. |
| A3 | Premium-Warteschlange | Fahrzeuge mit Programm Premium kommen in die Premium-Warteschlange, sie wird immer zuerst bedient. |
| A4 | Rabatt | Stammkunden bekommen 10 %. Beträge werden in Cent gerechnet. |
| A5 | Störung | Die ganze Anlage hält an. Das Fahrzeug in der gestörten Station bleibt dort („gesichert“). |
| A6 | Wartezeit | Einfahrtstakt − Annahmetakt. Durchschnitt über alle fertigen Fahrzeuge. |
| A7 | Undo | Für Annahme, Stornierung und Programmwechsel, nur solange das Fahrzeug noch wartet. |
| A8 | Stornierung | Das Fahrzeug bleibt in der Schlange, bekommt den Status „storniert“ und wird bei der Einfahrt übersprungen. |
| A9 | Kennzeichen | Format wie `HH-AB 123`. Unbekannte Kennzeichen werden als Laufkunde ohne Rabatt angenommen. |

## 2. Funktionale Anforderungen

| ID | Anforderung | Lastenheft | Prio |
|---|---|---|---|
| PF-001 | Ein Fahrzeug wird mit Kennzeichen, Typ (PKW/SUV/Transporter) und Programm angenommen und bekommt den Status „wartend“. | Nr. 1 | Muss |
| PF-002 | Ein ungültiges Kennzeichen wird mit „Ungültiges Kennzeichen“ abgelehnt. | Nr. 1 | Muss |
| PF-003 | Ein Kennzeichen, das schon wartet oder in der Anlage ist, wird abgelehnt. | Nr. 1 | Muss |
| PF-004 | Ein unbekanntes Programm wird mit „Unbekanntes Programm“ abgelehnt. | Nr. 1 | Muss |
| PF-005 | Die normale Warteschlange arbeitet nach FIFO. | Nr. 1 | Muss |
| PF-006 | Premium-Fahrzeuge fahren vor allen Fahrzeugen der normalen Schlange ein. | Nr. 1 | Muss |
| PF-007 | Die Programme werden beim Start aus `config/programme.json` geladen. Bei Fehler: Meldung und kontrolliertes Beenden. | Nr. 2 | Muss |
| PF-008 | Jede Station hat Name, Dauer und Status (frei, belegt, gestört). | Nr. 3 | Muss |
| PF-009 | „Takt ausführen“ führt 1 bis 100 Takte aus, andere Zahlen werden abgelehnt. | Nr. 4 | Muss |
| PF-010 | Pro Takt rücken die Fahrzeuge eine Station weiter (wenn frei), in jeder Station steht höchstens ein Fahrzeug. | Nr. 4 | Muss |
| PF-011 | Nach der Trocknung ist ein Fahrzeug „fertig“ und wird abgerechnet. | Nr. 4, 8 | Muss |
| PF-012 | Die Kundensuche nach Kennzeichen zeigt den Kunden oder „Kennzeichen unbekannt“. | Nr. 5 | Muss |
| PF-013 | Stammkunden bekommen 10 % Rabatt auf den Preis. | Nr. 5 | Muss |
| PF-014 | „Störung simulieren“ setzt eine Station auf „gestört“, das Fahrzeug darin wird „gesichert“. | Nr. 6 | Muss |
| PF-015 | Während einer Störung bewegt sich kein Fahrzeug („Anlage steht wegen Störung“), der Takt zählt weiter. | Nr. 6 | Muss |
| PF-016 | „Störung beheben“ gibt die Station wieder frei, die Anlage läuft weiter. | Nr. 6 | Muss |
| PF-017 | Kein Fahrzeug geht verloren: angenommen − storniert = wartend + in Anlage + fertig. Wird in der Statusanzeige geprüft. | Nr. 6 | Muss |
| PF-018 | Ein wartendes Fahrzeug kann storniert werden, ein Fahrzeug in der Anlage nicht. | Nr. 7 | Muss |
| PF-019 | Das Programm eines wartenden Fahrzeugs kann geändert werden (nicht von/zu Premium). | Nr. 7 | Muss |
| PF-020 | Annahme, Stornierung und Programmwechsel kommen auf einen Undo-Stack. Der Verlauf wird von neu nach alt angezeigt. | Nr. 7 | Muss |
| PF-021 | „Rückgängig“ nimmt die letzte Aktion zurück. Bei leerem Stack: „Keine Aktion zum Rückgängigmachen“. | Nr. 7 | Muss |
| PF-022 | Die Statistik zeigt Tagesumsatz, Anzahl pro Programm und ⌀ Wartezeit in Takten. | Nr. 8 | Muss |
| PF-023 | Bedienung über ein Menü mit Nummern. Falsche Eingabe: „Ungültige Eingabe“. | Nr. 9 | Muss |
| PF-024 | Alle Ereignisse werden mit Taktnummer im Protokoll gespeichert. | 3.2 | Muss |
| PF-025 | Automatisierte Tests laufen mit `node --test`. | 3.4 | Kann |

## 3. Nicht-funktionale Anforderungen

| ID | Kategorie | Anforderung |
|---|---|---|
| NF-001 | Robustheit | Fehleingaben führen zu einer Fehlermeldung, nicht zum Absturz |
| NF-002 | Wartbarkeit | Logik und Konsole sind in getrennten Dateien, jede Klasse hat Kommentare |
| NF-003 | Performance | Ein Takt mit 100 wartenden Fahrzeugen dauert unter 100 ms |
| NF-004 | Portabilität | Lauffähig unter Windows und Linux mit Node.js ab Version 22, ohne externe Pakete |
| NF-005 | Dokumentation | README mit Startanleitung, Benutzerhandbuch, Testprotokoll, KI-Protokoll |

## 4. Technologieentscheidung

| Punkt | Entscheidung | Begründung |
|---|---|---|
| Programmiersprache | JavaScript | Kenne ich schon, hat `Map` und `Array`, eigene Klassen sind einfach |
| Laufzeitumgebung | Node.js ab Version 22 | Kostenlos, läuft auf Windows und Linux |
| Entwicklungsumgebung | VS Code | Kostenlos, Git ist integriert |
| Bibliotheken | Keine | Alles Nötige ist in Node.js enthalten |
| Versionsverwaltung | Git / GitHub | Vorgabe |
| Testframework | `node:test` (eingebaut) | Keine Installation nötig |
| Diagramme | draw.io | Kostenlos, kenne ich schon |

## 5. Datenstrukturen

| Nr. | Struktur | Eigenbau? | Einsatzort | Warum? | Alternative | Laufzeit |
|---|---|---|---|---|---|---|
| D1 | Queue (verkettet) | **Ja** | Normale und Premium-Warteschlange | FIFO. `Array.shift()` ist in JS O(n), meine Queue mit Kopf- und End-Zeiger ist O(1). | Array | enqueue O(1), dequeue O(1) |
| D2 | Stack | Nein (Array) | Undo-Verlauf | Die letzte Aktion wird zuerst rückgängig gemacht (LIFO). | Liste mit Index | push O(1), pop O(1) |
| D3 | HashMap (`Map`) | Nein | Kundenstamm (Kennzeichen), Programmkatalog (Name) | Schneller Zugriff über einen Schlüssel | Array mit Suche O(n) | get O(1), set O(1) |
| D4 | Verkettete Liste | **Ja** | Stationskette: jede Station zeigt mit `next` auf die nächste | Passt genau zur Waschstraße: das Fahrzeug fährt immer zur nächsten Station | Array mit Index | next O(1), durchlaufen O(n) |
| D5 | Liste (`Array`) | Nein | Protokoll, fertige Fahrzeuge für die Statistik | Einträge werden nur hinten angehängt | Verkettete Liste | anhängen O(1) |

### 5.1 Datenmodell

| Klasse | Attribute (Typ) | Verantwortung |
|---|---|---|
| Fahrzeug | kennzeichen (String), typ (String), programm (String), status (String), annahmeTakt (Number), einfahrtTakt (Number) | Daten eines Fahrzeugs |
| Kunde | kennzeichen (String), name (String), stammkunde (Boolean) | Kundendaten |
| Waschprogramm | name (String), preisCent (Number), stationen (Array), premium (Boolean) | Ein Programm aus der Konfiguration |
| Station | name (String), dauer (Number), status (String), fahrzeug (Fahrzeug), next (Station) | Ein Glied der Stationskette |
| Aktion | typ (String), fahrzeug (Fahrzeug), altesProgramm (String) | Eintrag im Undo-Stack |
| Waschstrasse | takt (Number), Warteschlangen, Stationskette, Maps, Undo-Stack, Protokoll | Steuert den ganzen Ablauf |

## 6. Grobentwurf

### 6.1 Klassendiagramm

![Klassendiagramm](img/klassendiagramm.drawio.png)

Die Konsole ruft nur die Klasse `Waschstrasse` auf. So kann die Logik ohne Konsole getestet werden.

### 6.2 Zustandsdiagramm einer Station

![Zustandsdiagramm Station](img/zustandsdiagramm-station.drawio.png)

### 6.3 Ablauf eines Takts

1. Takt + 1
2. Ist eine Station gestört → nichts bewegen, Meldung ausgeben, fertig.
3. Stationen von hinten nach vorn bearbeiten: Fahrzeug aus der Trocknung ist fertig, dann rückt jedes Fahrzeug eine Station weiter.
4. Ist die Vorwäsche frei → nächstes Fahrzeug einfahren (zuerst Premium, stornierte überspringen).
5. Ereignisse ins Protokoll schreiben.

Warum von hinten? So wird zuerst die letzte Station frei und das Fahrzeug dahinter kann im selben Takt nachrücken.

### 6.4 Störungsverhalten

Bei einer Störung hält die ganze Anlage an, weil auf einem Förderband kein Fahrzeug an der gestörten Station vorbeikommt. Das Fahrzeug in der Station bleibt dort und wird „gesichert“, die anderen bleiben auf ihrem Platz. Annahme und Stornierung gehen weiter. Nach „Störung beheben“ läuft die Anlage im nächsten Takt weiter. So geht kein Fahrzeug verloren (PF-017).

### 6.5 Bedienkonzept

| Nr. | Menüpunkt | Wirkung |
|---|---|---|
| 1 | Fahrzeug annehmen | Kennzeichen, Typ, Programm eingeben |
| 2 | Takt ausführen | Anzahl Takte eingeben |
| 3 | Status anzeigen | Stationen, Warteschlangen, Kontrollsumme |
| 4 | Störung simulieren | Station wählen |
| 5 | Störung beheben | Station wählen |
| 6 | Fahrzeug stornieren | Kennzeichen eingeben |
| 7 | Programm ändern | Kennzeichen und neues Programm |
| 8 | Rückgängig | Letzte Aktion zurücknehmen |
| 9 | Verlauf anzeigen | Undo-Stack von neu nach alt |
| 10 | Kunde suchen | Kennzeichen eingeben |
| 11 | Statistik | Umsatz, Anzahl, Wartezeit |
| 12 | Protokoll anzeigen | Alle Ereignisse |
| 0 | Beenden | |

## 7. Testkonzept

Testdaten: 5 Fahrzeuge, alle in Takt 0 angenommen: B1 `HH-AB 101` (Basic, Stammkunde), B2 `HH-AB 102` (Basic), S1 `HH-CD 201` (Standard), S2 `HH-CD 202` (Standard), P1 `HH-PR 1` (Premium). Jede Station dauert 1 Takt.

Handrechnung (V = Vorwäsche, S = Schaumbürste, H = Hochdruck, T = Trocknung):

| Takt | V | S | H | T | Fertig |
|---|---|---|---|---|---|
| 1 | P1 | – | – | – | – |
| 2 | B1 | P1 | – | – | – |
| 3 | B2 | B1 | P1 | – | – |
| 4 (Störung H) | B2 | B1 | P1 gesichert | – | – |
| 5 (Störung H) | B2 | B1 | P1 gesichert | – | – |
| 6 (behoben) | S1 | B2 | B1 | P1 | – |
| 7 | S2 | S1 | B2 | B1 | P1 |
| 8 | – | S2 | S1 | B2 | B1 |
| 9 | – | – | S2 | S1 | B2 |
| 10 | – | – | – | S2 | S1 |

Umsatz: 18,00 + 7,20 (B1 mit Rabatt) + 8,00 + 12,00 = **45,20 €**.
Wartezeit: (1 + 2 + 3 + 6) / 4 = **3,0 Takte**.

| TF-ID | Bezug | Vorbedingung | Aktion | Soll-Ergebnis | Ist | OK? |
|---|---|---|---|---|---|---|
| TF-001 | PF-001, 005, 006 | Start | B1, B2, S1, S2, P1 annehmen | Normale Schlange B1, B2, S1, S2; Premium-Schlange P1 | | |
| TF-002 | PF-006, 010 | TF-001 | 3 Takte | Einfahrt: P1, B1, B2 (siehe Tabelle) | | |
| TF-003 | PF-014, 015 | TF-002 | Störung Hochdruck, 2 Takte | P1 gesichert, keine Bewegung, Takt = 5 | | |
| TF-004 | PF-018 | TF-003 | S2 stornieren | S2 „storniert“ | | |
| TF-005 | PF-021 | TF-004 | Rückgängig | S2 wieder „wartend“, hinter S1 | | |
| TF-006 | PF-016, 011, 017 | TF-005 | Störung beheben, 5 Takte | Ergebnis wie Tabelle, 4 fertig, S2 in Trocknung, kein Fahrzeug verloren | | |
| TF-007 | PF-012 | TF-006 | Kunde „XX-YY 999“ suchen | „Kennzeichen unbekannt“ | | |
| TF-008 | PF-013 | TF-006 | Protokoll anzeigen | B1 mit 7,20 € abgerechnet | | |
| TF-009 | PF-022 | TF-006 | Statistik | 45,20 €; Basic 2, Standard 1, Premium 1; ⌀ 3,0 Takte | | |
| TF-010 | PF-002 | Start | Kennzeichen „123“ | „Ungültiges Kennzeichen“ | | |
| TF-011 | PF-004 | Start | Programm „Gold“ | „Unbekanntes Programm“ | | |
| TF-012 | PF-023, NF-001 | Menü | Eingabe „abc“ und „99“ | „Ungültige Eingabe“, kein Absturz | | |
| TF-013 | PF-021 | Start | Rückgängig | „Keine Aktion zum Rückgängigmachen“ | | |
| TF-014 | PF-018 | Fahrzeug in Vorwäsche | Stornieren | Wird abgelehnt | | |

TF-001 bis TF-009 decken das Testszenario aus Abschnitt 5 ab.

## 8. Zeit- und Arbeitsplan

| Meilenstein | Inhalt | Zeit (h) | Nachweis |
|---|---|---|---|
| M1 | Projektgerüst, eigene Queue, Fahrzeugannahme | 2 | Tag `m1` |
| M2 | Programme (JSON), Stationskette, Takt-Simulation | 3 | Tag `m2` |
| M3 | Kunden, Rabatt, Störungen | 1,5 | Tag `m3` |
| M4 | Stornierung, Undo, Statistik, Protokoll | 1,5 | Tag `m4` |
| M5 | Tests, Dokumentation, KI-Protokoll | 2 | Tag `m5` |
| | **Summe** | **10** (+ 2 h Puffer) | |

### 8.1 Risiken

| Risiko | Wahrscheinlichkeit | Gegenmaßnahme |
|---|---|---|
| Zeit reicht nicht | mittel | Nur ein Kann-Ziel, 2 h Puffer |
| Fehler in der Taktlogik | mittel | Handrechnung früh als Test umsetzen |
| Undo-Sonderfälle | gering | Undo nur für wartende Fahrzeuge |

## 9. KI-Nutzung (Planung)

Ich nutze Claude (KI-Assistent von Anthropic) für Recherche, zur Strukturierung und als Formulierungshilfe. Die eigenen Datenstrukturen und die Taktlogik schreibe ich selbst. Alles, was ich übernehme, prüfe ich und trage es ins KI-Protokoll ein.

## 10. Änderungsprotokoll

| Datum | Änderung | Grund |
|---|---|---|
| 03.12.2026 | Version 0.1 | Erstfassung zur Freigabe |
