# Pflichtenheft: Steuerungssystem Waschstraße

| | |
|---|---|
| Projekt | Steuerungssystem Autowaschstraße (Waschpark Nordlicht GmbH) |
| Autor | Anton Alexandru Razvan |
| Version | 0.2 |
| Datum | 07.12.2026 |
| Status | Zur Freigabe |

## 1. Zielbestimmung und Abgrenzung

### 1.1 Zielbeschreibung

Ich entwickle eine Webanwendung in JavaScript, die eine Waschstraße mit vier Stationen simuliert. Die Anwendung läuft komplett im Browser, ohne Server: Man öffnet `index.html` und kann sofort arbeiten. Der Bediener nimmt Fahrzeuge an, wählt ein Programm aus einer Liste und schaltet die Anlage Takt für Takt weiter. Das System rechnet ab, reagiert auf Störungen, kann Aktionen rückgängig machen und zeigt am Ende eine Statistik.

### 1.2 Muss-Ziele

Alle Muss-Anforderungen 1–9 aus dem Lastenheft werden umgesetzt (Details in Kapitel 2).

### 1.3 Kann-Ziele

- Einfache Web-Oberfläche im Browser
- Automatisierte Tests mit `node --test`

Andere Kann-Ziele (z. B. Persistenz, mehrere parallele Waschbahnen) mache ich nicht, damit die Zeit (8–12 h) für die Muss-Anforderungen reicht.

### 1.4 Abgrenzung

Keine Hardware, keine echte Zahlung, nur eine Waschbahn (keine parallelen Bahnen), kein Speichern des Betriebs in einer Datei oder Datenbank. Kein Server. Daten liegen nur im Arbeitsspeicher des Browsers, nach dem Neuladen der Seite beginnt der Betrieb neu.

### 1.5 Annahmen

| Nr. | Unklarheit | Annahme |
|---|---|---|
| A1 | Stationen | 4 Stationen in fester Reihenfolge in einer Bahn: Vorwäsche → Schaumbürste → Hochdruck → Trocknung. Dauer pro Station in der Konfiguration, Standard 1 Takt. |
| A2 | Programme | Jedes Fahrzeug fährt durch alle Stationen (Förderband). Das Programm bestimmt, wo behandelt wird, und den Preis: Basic 8 € (ohne Schaumbürste), Standard 12 €, Premium 18 €. |
| A3 | Vorrang | Es gibt eine Warteschlange („Parkplatz“) mit Priorität: 1 = Premium + Stammkunde, 2 = Premium, 3 = alle anderen. Ein neues Fahrzeug wird hinter dem letzten Fahrzeug mit gleicher oder besserer Priorität eingereiht. Eingefahren wird immer das vorderste Fahrzeug. Bei gleicher Priorität gilt FIFO. |
| A4 | Rabatt | Stammkunden bekommen 10 %. Beträge werden in Cent gerechnet. |
| A5 | Störung | Die ganze Anlage hält an. Das Fahrzeug in der gestörten Station bleibt dort („gesichert“). Der Ist-Zustand der Anlage wird gespeichert, nach der Behebung geht es genau dort weiter. Im Testszenario wird die Störung nach Takt 3 ausgelöst, Takt 4 ist also der erste Takt mit Störung. |
| A6 | Wartezeit | Einfahrtstakt − Annahmetakt. Durchschnitt über alle fertigen Fahrzeuge. |
| A7 | Undo | Für Annahme, Stornierung und Programmwechsel, nur solange das Fahrzeug noch in der Warteschlange ist. Sobald es in die Vorwäsche eingefahren ist, ist Undo für dieses Fahrzeug nicht mehr möglich. |
| A8 | Stornierung | Das Fahrzeug bleibt in der Schlange, bekommt den Status „storniert“ und wird bei der Einfahrt übersprungen. |
| A9 | Kennzeichen | Jedes nicht leere Kennzeichen wird angenommen, auch ausländische (z. B. `PL 12345`). Leerzeichen am Anfang und Ende werden entfernt. Unbekannte Kennzeichen werden als Laufkunde ohne Rabatt angenommen. |
| A10 | Takt | Ein Takt ist ein Arbeitsschritt der ganzen Anlage. Pro Takt rückt jedes Fahrzeug eine Station weiter, ein neues Fahrzeug kann in die Vorwäsche einfahren und ein fertiges Fahrzeug verlässt die Anlage. |
| A11 | Auswahl | Typ, Programm, Station und Fahrzeug werden im Browser aus Listen gewählt. Die Listen zeigen nur gültige Werte. |

## 2. Funktionale Anforderungen

| ID | Anforderung | Lastenheft | Prio |
|---|---|---|---|
| PF-001 | Ein Fahrzeug wird mit Kennzeichen, Typ (PKW/SUV/Transporter) und Programm angenommen und bekommt den Status „wartend“. | Nr. 1 | Muss |
| PF-002 | Ein leeres Kennzeichen (auch nur Leerzeichen) wird mit „Bitte Kennzeichen eingeben“ abgelehnt. Alle anderen Kennzeichen werden angenommen, auch ausländische. | Nr. 1, 3.5 | Muss |
| PF-003 | Ein Kennzeichen, das schon wartet oder in der Anlage ist, wird abgelehnt. | Nr. 1 | Muss |
| PF-004 | Typ und Programm werden aus Auswahllisten gewählt. Die Programmliste wird aus der Konfiguration gefüllt und enthält nur vorhandene Programme. | Nr. 1, 2 | Muss |
| PF-005 | Fahrzeuge mit gleicher Priorität fahren in der Reihenfolge ihrer Annahme ein (FIFO). | Nr. 1 | Muss |
| PF-006 | Einfahrt nach Vorrang aus einer gemeinsamen Warteschlange: zuerst Premium + Stammkunde, dann Premium, dann normal (A3). | Nr. 1 | Muss |
| PF-007 | Die Programme stehen in einer eigenen Konfigurationsdatei `config/programme.js` (nicht im Code der Logik) und werden beim Laden der Seite eingelesen. Fehlt die Datei oder ist sie fehlerhaft, erscheint „Konfiguration fehlerhaft“ auf der Seite. | Nr. 2 | Muss |
| PF-008 | Jede Station hat Name, Dauer und Status: frei, belegt, fertig, gestört (Bedeutung siehe 6.2). | Nr. 3 | Muss |
| PF-009 | „Takt ausführen“ führt 1 bis 100 Takte aus, andere Zahlen werden mit „Bitte eine Zahl von 1 bis 100 eingeben“ abgelehnt. | Nr. 4 | Muss |
| PF-010 | Pro Takt rücken die Fahrzeuge eine Station weiter (wenn frei), in jeder Station steht höchstens ein Fahrzeug. | Nr. 4 | Muss |
| PF-011 | Nach der Trocknung ist ein Fahrzeug „fertig“, verlässt die Anlage und wird abgerechnet. | Nr. 4, 8 | Muss |
| PF-012 | Die Kundensuche nach Kennzeichen zeigt den Kunden oder „Kennzeichen unbekannt“. | Nr. 5 | Muss |
| PF-013 | Stammkunden bekommen 10 % Rabatt auf den Preis. | Nr. 5 | Muss |
| PF-014 | „Störung simulieren“ setzt eine Station auf „gestört“ und zeigt eine Störungsmeldung. Das Fahrzeug darin wird „gesichert“, der Ist-Zustand der Anlage (Belegung und Status jeder Station) wird gespeichert. | Nr. 6 | Muss |
| PF-015 | Während einer Störung bewegt sich kein Fahrzeug („Anlage steht wegen Störung“), der Takt zählt weiter. | Nr. 6 | Muss |
| PF-016 | „Störung beheben“ stellt den gespeicherten Ist-Zustand wieder her. Die Anlage läuft im nächsten Takt genau von diesem Zustand weiter. | Nr. 6 | Muss |
| PF-017 | Kein Fahrzeug geht verloren: angenommen − storniert = wartend + in Anlage + fertig. Wird in der Statusanzeige geprüft. | Nr. 6 | Muss |
| PF-018 | Nur ein wartendes Fahrzeug kann storniert werden. Die Auswahlliste „Stornieren“ zeigt nur wartende Fahrzeuge. | Nr. 7 | Muss |
| PF-019 | Das Programm eines wartenden Fahrzeugs kann geändert werden (nicht von/zu Premium). | Nr. 7 | Muss |
| PF-020 | Annahme, Stornierung und Programmwechsel kommen auf einen Undo-Stack. Der Verlauf wird von neu nach alt angezeigt. | Nr. 7 | Muss |
| PF-021 | „Rückgängig“ nimmt die letzte Aktion zurück. Bei leerem Stack: „Keine Aktion zum Rückgängigmachen“. | Nr. 7 | Muss |
| PF-022 | Die Statistik zeigt Tagesumsatz, Anzahl pro Programm und ⌀ Wartezeit in Takten. | Nr. 8 | Muss |
| PF-023 | Bedienung über eine Seite im Browser mit Schaltflächen und Auswahllisten (Menü, siehe 6.5). Es können nur angezeigte, gültige Optionen gewählt werden. | Nr. 9 | Muss |
| PF-024 | Alle Ereignisse werden mit Taktnummer im Protokoll gespeichert. | 3.2 | Muss |
| PF-025 | Automatisierte Tests laufen mit `node --test`. | 3.4 | Kann |
| PF-026 | Ist das Fahrzeug der letzten Aktion schon in die Vorwäsche eingefahren, wird „Rückgängig“ mit „Rückgängig nicht möglich: Fahrzeug bereits in der Anlage“ abgelehnt. Das Fahrzeug bleibt in der Anlage, der Eintrag bleibt im Verlauf. | Nr. 7 | Muss |

## 3. Nicht-funktionale Anforderungen

| ID | Kategorie | Anforderung |
|---|---|---|
| NF-001 | Robustheit | Fehleingaben (z. B. leeres Kennzeichen) führen zu einer Fehlermeldung auf der Seite, nicht zum Absturz |
| NF-002 | Wartbarkeit | Logik (Klassen) und Oberfläche (HTML und Bedienung) sind in getrennten Dateien, jede Klasse hat Kommentare |
| NF-003 | Portabilität | Läuft in einem aktuellen Browser (Firefox, Chrome oder Edge) unter Windows und Linux, ohne Installation und ohne externe Bibliotheken. Start durch Öffnen von `index.html` |
| NF-004 | Dokumentation | README mit Startanleitung, Benutzerhandbuch, Testprotokoll, KI-Protokoll |

## 4. Technologieentscheidung

| Punkt | Entscheidung | Begründung |
|---|---|---|
| Programmiersprache | JavaScript | Kenne ich schon, hat `Map` und `Array`, eigene Klassen sind einfach. Läuft direkt im Browser |
| Laufzeitumgebung | Webbrowser (Firefox, Chrome, Edge) | Kostenlos, auf jedem Rechner vorhanden, kein Server nötig |
| Oberfläche | HTML, CSS und JavaScript | Jeder Browser kann es anzeigen |
| Für Tests | Node.js ab Version 22 | Nur zum Ausführen der automatischen Tests, nicht für die Anwendung selbst |
| Entwicklungsumgebung | VS Code | Kostenlos, Git ist integriert |
| Bibliotheken | Keine | Alles Nötige ist in Node.js und im Browser enthalten |
| Versionsverwaltung | Git / GitHub | Vorgabe |
| Testframework | `node:test` (eingebaut) | Keine Installation nötig |
| Diagramme | draw.io | Kostenlos, kenne ich schon |

## 5. Datenstrukturen

| Nr. | Struktur | Eigenbau? | Einsatzort | Warum? | Alternative | Laufzeit |
|---|---|---|---|---|---|---|
| D1 | Prioritäts-Queue (verkettet) | **Ja** | Eine Warteschlange („Parkplatz“) vor der Anlage | Das Fahrzeug wird beim Einreihen an der richtigen Stelle eingefügt (nach Priorität, sonst FIFO). Beim Einfahren wird immer das vorderste genommen. Nur eine Schlange statt drei, weniger Code. | Drei einfache Queues (eine pro Priorität); Array mit Sortieren | enqueue O(n), dequeue O(1) |
| D2 | Stack | Nein (Array) | Undo-Verlauf | Die letzte Aktion wird zuerst rückgängig gemacht (LIFO). | Liste mit Index | push O(1), pop O(1) |
| D3 | HashMap (`Map`) | Nein | Kundenstamm (Kennzeichen), Programmkatalog (Name) | Schneller Zugriff über einen Schlüssel | Array mit Suche O(n) | get O(1), set O(1) |
| D4 | Verkettete Liste | **Ja** | Stationskette: jede Station zeigt mit `next` auf die nächste | Passt genau zur Waschstraße: das Fahrzeug fährt immer zur nächsten Station | Array mit Index | next O(1), durchlaufen O(n) |
| D5 | Objekt (Zähler) | Nein | Statistik: ein Zähler pro Programm, z. B. `{ Basic: 2, Standard: 1, Premium: 1 }` | Wenn ein Fahrzeug fertig ist, wird der Zähler seines Programms mit `++` erhöht. Umsatz und Summe der Wartezeiten werden genauso aufaddiert | Alle fertigen Fahrzeuge speichern und am Ende zählen | erhöhen O(1), lesen O(1) |
| D6 | Liste (`Array`) | Nein | Protokoll | Einträge werden nur hinten angehängt und der Reihe nach angezeigt | Verkettete Liste | anhängen O(1) |

### 5.1 Datenmodell

| Klasse | Attribute (Typ) | Verantwortung |
|---|---|---|
| Fahrzeug | kennzeichen (String), typ (String), programm (String), prioritaet (Number: 1–3), status (String), annahmeTakt (Number), einfahrtTakt (Number) | Daten eines Fahrzeugs |
| Kunde | kennzeichen (String), name (String), stammkunde (Boolean) | Kundendaten |
| Waschprogramm | name (String), preisCent (Number), stationen (Array), premium (Boolean) | Ein Programm aus der Konfiguration |
| Station | name (String), dauer (Number), status (String: frei, belegt, fertig, gestört), fahrzeug (Fahrzeug), next (Station) | Ein Glied der Stationskette |
| Aktion | typ (String), fahrzeug (Fahrzeug), altesProgramm (String) | Eintrag im Undo-Stack |
| Waschstrasse | takt (Number), Warteschlange, Stationskette, Maps, Undo-Stack, Statistik, Protokoll, gespeicherterZustand (bei Störung) | Steuert den ganzen Ablauf |

## 6. Grobentwurf

### 6.1 Klassendiagramm

![Klassendiagramm](img/klassendiagramm.png)

Die Weboberfläche (Schaltflächen und Listen) ruft nur Methoden der Klasse `Waschstrasse` auf und zeigt danach den neuen Zustand an. Die Logik-Klassen kennen die Oberfläche nicht. So kann die Logik auch ohne Browser getestet werden.

### 6.2 Zustandsdiagramm einer Station

![Zustandsdiagramm Station](img/zustandsdiagramm-station.draw.png)

| Status | Bedeutung |
|---|---|
| frei | Kein Fahrzeug in der Station |
| belegt | Ein Fahrzeug wird gerade bearbeitet |
| fertig | Die Bearbeitung ist ohne Fehler beendet, das Fahrzeug wartet auf die Weiterfahrt |
| gestört | Die Station ist ausgefallen, der Schritt konnte nicht normal laufen |

Übergänge:

- frei → belegt: Ein Fahrzeug fährt ein.
- belegt → fertig: Die Bearbeitungsdauer ist abgelaufen, ohne Fehler.
- fertig → frei: Das Fahrzeug fährt zur nächsten Station weiter (oder verlässt die Anlage).
- frei / belegt / fertig → gestört: Eine Störung wird ausgelöst.
- gestört → gespeicherter Zustand (frei, belegt oder fertig): Die Störung ist behoben.

### 6.3 Ablauf eines Takts

1. Takt + 1
2. Ist eine Station gestört → nichts bewegen, Meldung „Anlage steht wegen Störung“, fertig.
3. Stationen von hinten nach vorn bearbeiten: Ist eine Station „fertig“ und die nächste frei, rückt das Fahrzeug weiter. Ein Fahrzeug aus der Trocknung verlässt die Anlage und wird abgerechnet.
4. Ist die Vorwäsche frei → nächstes Fahrzeug einfahren (Reihenfolge nach A3, stornierte überspringen).
5. In jeder belegten Station läuft die Bearbeitung. Ist die Dauer abgelaufen, wird die Station „fertig“.
6. Ereignisse ins Protokoll schreiben.

Warum von hinten? So wird zuerst die letzte Station frei und das Fahrzeug dahinter kann im selben Takt nachrücken.

### 6.4 Störungsverhalten

Bei einer Störung hält die ganze Anlage an, weil auf einem Förderband kein Fahrzeug an der gestörten Station vorbeikommt. Ablauf:

1. Die Station wird „gestört“, eine Störungsmeldung erscheint im Browser und im Protokoll.
2. Das Fahrzeug in der gestörten Station bleibt dort und wird „gesichert“. Die anderen Fahrzeuge bleiben auf ihrem Platz.
3. Der Ist-Zustand der Anlage (welches Fahrzeug in welcher Station, Status und Bearbeitungsfortschritt jeder Station) wird gespeichert.
4. Während der Störung gehen Annahme, Stornierung und Undo in der Warteschlange weiter.
5. Nach „Störung beheben“ wird der gespeicherte Zustand wiederhergestellt. Im nächsten Takt läuft die Anlage genau von dort weiter.

So geht kein Fahrzeug verloren (PF-017).

### 6.5 Bedienkonzept

Die Bedienung läuft auf einer Seite im Browser. Der Bediener kann nur das wählen, was angezeigt wird.

| Nr. | Bereich | Elemente | Wirkung |
|---|---|---|---|
| 1 | Fahrzeug annehmen | Textfeld Kennzeichen, Auswahlliste Typ, Auswahlliste Programm, Schaltfläche „Annehmen“ | Fahrzeug wird nach seiner Priorität in die Warteschlange eingereiht |
| 2 | Takt ausführen | Zahlfeld (1–100), Schaltfläche „Takt ausführen“ | Führt die Takte aus |
| 3 | Status | Vier Stationen nebeneinander mit Status und Fahrzeug, aktueller Takt, Warteschlange in Einfahrt-Reihenfolge, Kontrollsumme | Wird nach jeder Aktion neu angezeigt |
| 4 | Störung simulieren | Auswahlliste Station, Schaltfläche „Störung auslösen“ | Station wird „gestört“, Meldung erscheint |
| 5 | Störung beheben | Auswahlliste mit gestörten Stationen, Schaltfläche „Beheben“ | Gespeicherter Zustand wird wiederhergestellt |
| 6 | Fahrzeug stornieren | Auswahlliste mit wartenden Fahrzeugen, Schaltfläche „Stornieren“ | Fahrzeug wird „storniert“ |
| 7 | Programm ändern | Auswahlliste wartendes Fahrzeug, Auswahlliste neues Programm, Schaltfläche „Ändern“ | Programm wird geändert |
| 8 | Rückgängig | Schaltfläche „Rückgängig“ | Letzte Aktion wird zurückgenommen |
| 9 | Verlauf | Liste | Undo-Stack von neu nach alt |
| 10 | Kunde suchen | Textfeld Kennzeichen, Schaltfläche „Suchen“ | Kunde oder „Kennzeichen unbekannt“ |
| 11 | Statistik | Schaltfläche „Statistik“ | Umsatz, Anzahl pro Programm, Wartezeit |
| 12 | Protokoll | Liste | Alle Ereignisse mit Taktnummer |

## 7. Testkonzept

Testdaten: 5 Fahrzeuge, alle in Takt 0 angenommen: B1 `HH-AB 101` (Basic, Stammkunde), B2 `HH-AB 102` (Basic), S1 `HH-CD 201` (Standard), S2 `HH-CD 202` (Standard), P1 `HH-PR 1` (Premium, kein Stammkunde). Jede Station dauert 1 Takt. Für TF-012 ist zusätzlich `HH-PR 2` als Stammkunde im Kundenstamm.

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

In Takt 4 und 5 haben V und S den Status „fertig“ (Fahrzeuge warten), H ist „gestört“.

Umsatz: 18,00 + 7,20 (B1 mit Rabatt) + 8,00 + 12,00 = **45,20 €**.
Wartezeit: (1 + 2 + 3 + 6) / 4 = **3,0 Takte**.

| TF-ID | Bezug | Vorbedingung | Aktion | Soll-Ergebnis | Ist | OK? |
|---|---|---|---|---|---|---|
| TF-001 | PF-001, 005, 006 | Start | B1, B2, S1, S2, P1 annehmen | Warteschlange: P1, B1, B2, S1, S2 (P1 vorne wegen Priorität 2) | | |
| TF-002 | PF-006, 010 | TF-001 | 3 Takte | Einfahrt: P1, B1, B2 (siehe Tabelle) | | |
| TF-003 | PF-014, 015 | TF-002 | Störung Hochdruck, 2 Takte | Meldung angezeigt, P1 gesichert, Ist-Zustand gespeichert, keine Bewegung, V und S „fertig“, H „gestört“, Takt = 5 | | |
| TF-004 | PF-018 | TF-003 | S2 stornieren | S2 „storniert“ | | |
| TF-005 | PF-021 | TF-004 | Rückgängig | S2 wieder „wartend“, hinter S1 | | |
| TF-006 | PF-016, 011, 017 | TF-005 | Störung beheben, 5 Takte | Anlage macht beim gespeicherten Zustand weiter. Ergebnis wie Tabelle, 4 fertig, S2 in Trocknung, kein Fahrzeug verloren | | |
| TF-007 | PF-012 | TF-006 | Kunde „XX-YY 999“ suchen | „Kennzeichen unbekannt“ | | |
| TF-008 | PF-013 | TF-006 | Protokoll anzeigen | B1 mit 7,20 € abgerechnet | | |
| TF-009 | PF-022 | TF-006 | Statistik | 45,20 €; Basic 2, Standard 1, Premium 1; ⌀ 3,0 Takte | | |
| TF-010 | PF-002, NF-001 | Start | Kennzeichen leer lassen (oder nur Leerzeichen), „Annehmen“ | „Bitte Kennzeichen eingeben“, kein Absturz | | |
| TF-011 | PF-001, 002 | Start | Ausländisches Kennzeichen „PL 12345“ (PKW, Basic) annehmen | Angenommen als Laufkunde ohne Rabatt, Status „wartend“ | | |
| TF-012 | PF-006 | Start | Nacheinander annehmen: `HH-AB 102` (Basic), `HH-PR 1` (Premium), `HH-PR 2` (Premium, Stammkunde); 3 Takte | Einfahrt: `HH-PR 2`, `HH-PR 1`, `HH-AB 102` | | |
| TF-013 | PF-021 | Start | Rückgängig | „Keine Aktion zum Rückgängigmachen“ | | |
| TF-014 | PF-018 | Fahrzeug in Vorwäsche | Auswahlliste „Stornieren“ öffnen | Das Fahrzeug erscheint nicht in der Liste, kann also nicht storniert werden | | |
| TF-015 | PF-026 | Start | `HH-AB 102` (Basic) annehmen, 1 Takt, dann „Rückgängig“ | „Rückgängig nicht möglich: Fahrzeug bereits in der Anlage“, `HH-AB 102` bleibt in der Vorwäsche | | |

TF-001 bis TF-009 decken das Testszenario aus Abschnitt 5 ab.

## 8. Zeit- und Arbeitsplan

| Meilenstein | Inhalt | Zeit (h) | Nachweis |
|---|---|---|---|
| M1 | Projektgerüst, eigene Queue, Fahrzeugannahme | 2 | Tag `m1` |
| M2 | Programme (Konfigurationsdatei), Stationskette, Takt-Simulation | 3 | Tag `m2` |
| M3 | Kunden, Rabatt, Störungen mit gespeichertem Zustand | 1,5 | Tag `m3` |
| M4 | Stornierung, Undo, Statistik, Protokoll | 1,5 | Tag `m4` |
| M5 | Browser-Oberfläche (HTML, CSS, Bedienung) | 1,5 | Tag `m5` |
| M6 | Tests, Dokumentation, KI-Protokoll | 1,5 | Tag `m6` |
| | **Summe** | **11** (+ 1 h Puffer) | |

### 8.1 Risiken

| Risiko | Wahrscheinlichkeit | Gegenmaßnahme |
|---|---|---|
| Zeit reicht nicht | mittel | Nur zwei Kann-Ziele, 1 h Puffer |
| Browser-Oberfläche dauert länger | mittel | Einfache HTML-Seite ohne aufwendiges Design. Die Logik ist vorher fertig und mit Tests geprüft |
| Fehler in der Taktlogik | mittel | Handrechnung früh als Test umsetzen |
| Undo-Sonderfälle | gering | Undo nur für wartende Fahrzeuge |

## 9. KI-Nutzung (Planung)

Ich nutze Claude (KI-Assistent von Anthropic) für Recherche, zur Strukturierung und als Formulierungshilfe. Die eigenen Datenstrukturen und die Taktlogik schreibe ich selbst. Alles, was ich übernehme, prüfe ich und trage es ins KI-Protokoll ein.

## 10. Änderungsprotokoll

| Datum | Änderung | Grund |
|---|---|---|
| 03.12.2026 | Version 0.1 | Erstfassung zur Freigabe |
| 07.12.2026 | Version 0.2: Browser-Oberfläche statt Konsole, ohne Server; Programme in `config/programme.js`, weil der Browser ohne Server keine JSON-Datei lesen darf (1.1, 1.3, 1.4, 4, 6.1, 6.5, PF-007, PF-023, NF-001 bis NF-003); ausländische Kennzeichen erlaubt, nur leere Eingabe wird abgelehnt (A9, PF-002); Auswahllisten statt freier Eingabe (A11, PF-004, PF-018); Vorrang Premium + Stammkunde vor Premium vor normal mit einer Prioritäts-Warteschlange („Parkplatz“) statt mehrerer Schlangen (A3, PF-005, PF-006, D1, TF-001); Statistik als Zähler-Objekt (D5), Protokoll als eigene Zeile (D6); Stationsstatus „fertig“ ergänzt (PF-008, 6.2, 6.3); Störung: Ist-Zustand speichern und genau dort weitermachen (A5, PF-014, PF-016, 6.4); Takt erklärt (A10); NF-003 Performance gestrichen, NF neu nummeriert; TF-011 und TF-012 (alt) gestrichen, neue Tests für leeres und ausländisches Kennzeichen und Vorrang; Zeitplan um M5 Oberfläche ergänzt; Undo nur vor der Einfahrt in die Vorwäsche (A7, PF-026, TF-015) | Bedienung im Browser ist einfacher und anschaulicher; ausländische Kennzeichen sind in der Praxis normal; im Menü gibt es nur gültige Optionen, deshalb sind diese Fehlerfälle nicht mehr möglich |
