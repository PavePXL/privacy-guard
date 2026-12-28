# Anforderungsanalyse und Vision-Dokument – PrivacyGuard

| Metadaten | Details |
| :--- | :--- |
| **Projektname** | PrivacyGuard – Modularer PII-Detection und Anonymization Service |
| **Modul** | Software Engineering I (SWE 1.1, WS 2026) |
| **Team** | Johannes, Adam, Gina |
| **Version** | 1.0 |
| **Datum** | 28.12.2026 |
| **Status** | Abgestimmt (Baseline für Architektur und Implementierung) |

---

## 1. Vorwort und Versionshistorie

Dieses Dokument bildet die verbindliche Anforderungsspezifikation (Lasten- und Pflichtenheft-Grundlage) für das Semesterprojekt PrivacyGuard. Es beschreibt, *was* das System leisten muss, und trennt diese Sicht bewusst von technischen Implementierungsdetails. Die architektonische und technische Umsetzung folgt im begleitenden Dokument „Lösungskonzept und Softwarearchitektur“; dort ist in Abschnitt 9 auch die vollständige Traceability-Matrix zwischen Anforderungen, Use Cases, Komponenten und Tests dokumentiert.

Zielgruppe dieses Dokuments:

* **Auftraggeber und Prüfer:** Überprüfung von Problemverständnis, Vollständigkeit, Priorisierung und Abnahmekriterien.
* **Entwicklungsteam:** Verbindliche Referenz für Entwurf, Implementierung und Vermeidung von Scope-Creep.
* **Qualitätssicherung und Testing:** Grundlage zur Ableitung von Unit-, System- und Abnahmetests (Traceability über eindeutige IDs).

| Version | Datum | Autor(en) | Beschreibung der Änderungen |
| :--- | :--- | :--- | :--- |
| 0.1 | 20.11.2026 | Team | Initialer Scope- und Anforderungs-Check (Entwurf) |
| 0.2 | 27.11.2026 | Team | Team-Abstimmung MoSCoW (Telefonnummern auf Should, Strategie pro Datentyp auf Must, Sprachkonvention geklärt) |
| 1.0 | 28.12.2026 | Team | Formalisierte Anforderungsanalyse inkl. Vision, Akzeptanzkriterien, NFAs und Use-Case-Spezifikationen |

---

## 2. Einleitung, Produktvision und Systemkontext

### 2.1 Problemstellung
In Software-Pipelines, Support-Tickets, Server-Logs und bei der Nutzung externer KI-/LLM-Dienste fallen täglich größere Mengen unstrukturierter Textdaten an. Diese enthalten häufig sensible personenbezogene Daten (PII – Personally Identifiable Information) wie E-Mail-Adressen, IBANs, Kreditkartennummern oder IP-Adressen. Werden solche Texte ungeprüft weitergegeben oder gespeichert, entstehen Datenschutz- und Compliance-Risiken, darunter Verstöße gegen die Datenschutz-Grundverordnung (DSGVO) [4]. Manuelles Schwärzen ist fehleranfällig und skaliert nicht.

### 2.2 Produktvision
* **Für** Entwickler, Administratoren sowie Datenschutz- und Compliance-Verantwortliche,
* **die** unstrukturierte Texte oder Log-Dateien vor der Weiterverarbeitung zuverlässig von personenbezogenen Daten bereinigen müssen,
* **ist** PrivacyGuard ein leichtgewichtiger, zustandsloser Web- und REST-Dienst zur Erkennung und Anonymisierung von PII,
* **der** sensible Daten deterministisch erkennt, transparent visualisiert und über flexibel wählbare Strategien pro Datentyp bereinigt (bei strikter Zero-Retention ohne Datenspeicherung).
* **Im Gegensatz zu** umfassenderen Enterprise-Frameworks wie *Microsoft Presidio* [5], die ML-/NLP-Modelle und einen entsprechenden Ressourcen-Overhead mitbringen,
* **bietet unser Produkt** eine deterministische und nachvollziehbare Regel- und Prüfziffern-Engine ohne ML-Abhängigkeiten, kombiniert mit einer barrierefreien Web-Oberfläche für den direkten Einsatz.

### 2.3 Stakeholder-Analyse

| Stakeholder | Rolle / Interesse | Hauptanforderungen |
| :--- | :--- | :--- |
| **Endnutzer (Web-UI)** | Prüft und bereinigt Texte oder Log-Dateien manuell im Browser. | Einfache Bedienung, transparente Vorschau vor dem Maskieren, Barrierefreiheit (WCAG 2.1 AA), keine Registrierung. |
| **API-Client / Entwickler** | Bindet PrivacyGuard automatisiert in eigene Skripte oder Pipelines ein. | Klare REST-Schnittstelle, Antwortzeiten < 100 ms, eindeutige HTTP-Fehlercodes. |
| **Datenschutz / Compliance** | Stellt sicher, dass durch das Werkzeug selbst keine neuen Datenlecks entstehen. | Zero-Retention (keine DB, kein Logging von Rohdaten), reproduzierbare Bereinigung. |
| **Entwicklungsteam** | Plant, implementiert, testet und wartet das System im Semesterrahmen. | Klar abgegrenzter Scope (MoSCoW), modulare Erweiterbarkeit, gute Testbarkeit. |
| **Dozenten (Prüfer)** | Bewerten Entwurf, Codequalität, Tests, UX und Dokumentation. | Nachvollziehbare Traceability, vollständige Use Cases inkl. Ausnahmen, Einhaltung der SWE-Prinzipien. |

### 2.4 Systemgrenzen
PrivacyGuard arbeitet als eigenständiger, zustandsloser Dienst (REST-API und integriertes Web-Frontend). Es existieren keine externen Datenbanken, keine externen KI-/Cloud-APIs und keine Anbindung an Identitätsprovider (kein Login). Sämtliche Eingaben werden ausschließlich flüchtig im Arbeitsspeicher (RAM) verarbeitet und nach der Antwort verworfen.

---

## 3. Glossar

| Begriff | Definition |
| :--- | :--- |
| **PII** | *Personally Identifiable Information*: Informationen, die eine natürliche Person direkt oder indirekt identifizieren können (z. B. E-Mail, IBAN, Kreditkarte, IP-Adresse). |
| **Zero-Retention** | Architekturprinzip, bei dem Eingabedaten weder in einer Datenbank noch im Dateisystem oder in Server-Logs dauerhaft gespeichert werden. |
| **ReDoS** | *Regular Expression Denial of Service*: Angriff oder Fehlerfall, bei dem ungünstige reguläre Ausdrücke zu exponentieller Laufzeit (Catastrophic Backtracking) führen. |
| **Mod-97 (ISO 7064)** | Mathematisches Prüfziffernverfahren zur Validierung von IBANs, um zufällige Zeichenketten als Fehlalarme auszuschließen [3]. |
| **Luhn-Algorithmus** | Mathematisches Prüfsummenverfahren (Mod-10) zur Validierung von Kreditkartennummern gemäß ISO/IEC 7812-1 [7]. |
| **Allowlist / Whitelist** | Liste explizit freigegebener Zeichenketten oder Domains (z. B. `support@firma.de`), die bei der Erkennung ignoriert werden. |
| **WCAG 2.1 AA** | *Web Content Accessibility Guidelines*: internationaler Standard für barrierefreie Web-Oberflächen (u. a. Kontrast >= 4,5:1, Tastaturbedienbarkeit, Screenreader-Support) [2]. |
| **MoSCoW** | Priorisierungsmethode: Must-Have (Pflicht für v1.0), Should-Have (wichtig, aber nicht abgabekritisch), Could-Have (optional), Won't-Have (explizit ausgeschlossen). |

---

## 4. Nutzeranforderungen (User Requirements)

Die folgenden Nutzeranforderungen beschreiben die erwarteten Dienste aus Sicht der Anwender in verständlicher Alltagssprache:

* **NA-01 (Text prüfen):** Als Nutzer möchte ich einen beliebigen Text in ein Eingabefeld einfügen und per Klick scannen, damit ich sehe, welche sensiblen Daten darin enthalten sind.
* **NA-02 (Übersicht und Transparenz):** Als Nutzer möchte ich alle gefundenen sensiblen Daten sowohl im Text markiert als auch in einer sortierbaren Übersichtsliste mit Kurzstatistik sehen, bevor sie verändert werden.
* **NA-03 (Flexible Bereinigung):** Als Nutzer möchte ich entscheiden können, wie sensible Daten unkenntlich gemacht werden (z. B. schwärzen, durch Typ-Tags ersetzen, hashen oder komplett löschen), und diese Methode auch unterschiedlich je Datentyp festlegen.
* **NA-04 (Ausnahmen festlegen):** Als Nutzer möchte ich harmlose Begriffe oder öffentliche Adressen (z. B. eine Support-E-Mail) über eine Allowlist vom Scan ausschließen können.
* **NA-05 (Dateien verarbeiten):** Als Nutzer möchte ich reine Text- oder Log-Dateien (`.txt`, `.log`) hochladen, bereinigen und das Ergebnis direkt wieder herunterladen können.
* **NA-06 (Datenschutz und Vertrauen):** Als Nutzer möchte ich mich darauf verlassen können, dass meine eingegebenen Texte nirgendwo gespeichert oder mitprotokolliert werden.
* **NA-07 (Barrierefreie Nutzung):** Als Nutzer (auch bei Sehbeeinträchtigung oder reiner Tastaturnutzung) möchte ich alle Funktionen ohne Maus bedienen und Treffer nicht nur anhand von Farben unterscheiden können.

Abbildung 1 zeigt das schematische UI-Wireframe der Web-Oberfläche mit zentralem Eingabe- und Ausgabefeld, Upload-Funktion, linker sortierbarer Trefferliste, Allowlist-Eingabe, Strategie-Dropdowns (global und je Datentyp) sowie Aktions-Buttons und `aria-live`-Statuszeile.

![Schematisches Wireframe der PrivacyGuard Web-Oberfläche](assets/wireframe_ui.svg)

---

## 5. Funktionale Systemanforderungen (System Requirements)

Jede Anforderung besitzt eine eindeutige ID zur Rückverfolgbarkeit (Traceability), eine MoSCoW-Priorität und prüfbare Akzeptanzkriterien.

### 5.1 Erkennung von PII-Datentypen (Detection)

| ID | Bezeichnung | Priorität | Beschreibung | Akzeptanzkriterium (prüfbar) |
| :--- | :--- | :---: | :--- | :--- |
| **FA-01** | E-Mail-Erkennung | **Must** | Das System erkennt E-Mail-Adressen im Eingabetext mittels regulärem Ausdruck. | Gültige E-Mails (z. B. `max.mustermann@example.de`) werden mit Start-/End-Index und Typ `EMAIL` erkannt; normale Wörter mit `@` ohne gültige Domain werden ignoriert. |
| **FA-02** | IBAN-Erkennung (Mod-97) | **Must** | Das System erkennt deutsche und internationale IBANs (mit und ohne Leerzeichen) und validiert sie über die Mod-97-Prüfziffer [3]. | Gültige IBANs werden als `IBAN` erkannt; syntaktisch ähnliche Zeichenketten mit falscher Prüfziffer erzeugen keinen Treffer (False-Positive-Schutz). |
| **FA-03** | Kreditkarten-Erkennung (Luhn) | **Must** | Das System erkennt gängige Kreditkartennummern (z. B. Visa, Mastercard) und prüft sie mittels Luhn-Algorithmus [7]. | Gültige Kartennummern (auch mit Leerzeichen oder Bindestrichen) werden als `CREDIT_CARD` erkannt; zufällige 16-stellige Zahlen ohne gültige Luhn-Prüfsumme werden ignoriert. |
| **FA-04** | IP-Adressen-Erkennung | **Must** | Das System erkennt IPv4- und IPv6-Adressen im Text [7]. | Gültige IPv4- (0–255 je Oktett) und IPv6-Adressen werden als `IP_ADDRESS` erkannt; ungültige Oktette (z. B. `999.1.2.3`) werden nicht gematcht. |
| **FA-05** | Telefonnummern-Erkennung | **Should** | Das System erkennt deutsche und internationale Telefonnummern (z. B. `+49`, `0171...`). | Gängige DE- und E.164-Formate werden erkannt, ohne reine Datumsangaben oder kurze Bestellnummern fälschlich zu markieren. |
| **FA-06** | Deutsche Steuer-ID | **Should** | Das System erkennt 11-stellige deutsche Steuer-Identifikationsnummern inkl. Prüfziffernvalidierung (ISO 7064) [3]. | Gültige 11-stellige Steuer-IDs werden als `TAX_ID` erkannt; ungültige Prüfziffern werden verworfen. |
| **FA-07** | Erweiterte PII-Muster | **Could** | Optionale Erkennung weiterer Typen: Sozialversicherungsnummer, Geburtsdaten mit Kontextwort („geb. am“), DE-KFZ-Kennzeichen, Personennamen über Kontextwörter/Liste (ohne ML) sowie benutzerdefinierte Regex-Regeln. | Jeder optionale Recognizer implementiert das einheitliche Erkennungs-Interface und verletzt keine ReDoS-Sicherheitsgrenzen (NFA-01). |

### 5.2 Bereinigungsstrategien (Anonymization)

| ID | Bezeichnung | Priorität | Beschreibung | Akzeptanzkriterium (prüfbar) |
| :--- | :--- | :---: | :--- | :--- |
| **FA-08** | Strategie: Masking | **Must** | Erkannte Werte werden vollständig oder teilweise durch Platzhalterzeichen (z. B. `***` oder `DE89 *** 1234`) geschwärzt. | Im Ausgabetext ist der sensible Kernwert nicht mehr lesbar; bei Teilmaskierung bleiben nur definierte Randzeichen erhalten. |
| **FA-09** | Strategie: Replace | **Must** | Erkannte Werte werden durch ein standardisiertes Typ-Tag (z. B. `<EMAIL>`, `<IBAN>`) ersetzt. | Jede erkannte Fundstelle wird exakt durch `<{ENTITY_TYPE}>` ersetzt. |
| **FA-10** | Strategie: Hashing | **Must** | Erkannte Werte werden per Einweg-Pseudonymisierung mittels Salted SHA-256 in einen gekürzten Hash (z. B. `#a8f9c2d1`) umgewandelt. | Gleiche Eingabewerte innerhalb desselben Requests liefern denselben Hash; der Salt wird pro Request neu erzeugt (Schutz vor Rainbow-Tables, keine Persistenz). |
| **FA-11** | Strategie: Redact | **Must** | Erkannte Werte werden vollständig aus dem Text entfernt. | Die Zeichenkette der Fundstelle ist im Ausgabetext restlos gelöscht. |
| **FA-12** | Strategie pro Datentyp | **Must** | Nutzer und API-Clients können pro PII-Datentyp eine eigene Bereinigungsstrategie festlegen (z. B. `EMAIL` → Hashing, `IBAN` → Masking). | Übergibt ein Request unterschiedliche Strategien je Datentyp, wird jeder Treffer mit der seinem Typ zugeordneten Strategie transformiert; für nicht explizit angegebene Typen greift eine Standardstrategie. |

### 5.3 Verarbeitung, API und Benutzeroberfläche

| ID | Bezeichnung | Priorität | Beschreibung | Akzeptanzkriterium (prüfbar) |
| :--- | :--- | :---: | :--- | :--- |
| **FA-13** | Live-Analyse und Maskierung im Web-UI | **Must** | Das Web-UI bietet einen zweistufigen Ablauf: (1) Scan mit visueller (farblicher und textueller) Markierung aller Treffer; (2) Auslösen der Bereinigung auf Basis der gewählten Strategien. | Nach Klick auf „Scannen“ werden alle Fundstellen im Text markiert angezeigt; erst nach Klick auf „Bereinigen“ wird der anonymisierte Ausgabetext erzeugt. |
| **FA-14** | Statistik / Audit-Summary und Sortierung | **Must** | Nach jedem Scan zeigt das System eine kompakte Zusammenfassung (Anzahl Treffer je Typ, Gesamtzahl, Laufzeit in ms) sowie eine sortierbare Trefferliste (Dropdown/Filter nach Typ, Häufigkeit oder Textreihenfolge). | Die angezeigten Zähler stimmen exakt mit den gefundenen Entitäten überein; ein Wechsel der Sortieroption ordnet die Trefferliste direkt korrekt neu. |
| **FA-15** | Allowlist / Whitelist | **Must** | Nutzer können Begriffe, Adressen oder Domains angeben, die vom Scan ausgeschlossen werden. | Enthält der Text einen Eintrag aus der Allowlist (z. B. `support@firma.de`), wird dieser weder als Treffer gemeldet noch bereinigt. |
| **FA-16** | Datei-Upload und Download | **Must** | Das Web-UI ermöglicht das Hochladen von `.txt`- und `.log`-Dateien (UTF-8) sowie das Herunterladen des bereinigten Ergebnisses als Datei. | Eine hochgeladene `.txt`- oder `.log`-Datei wird eingelesen, analysiert und lässt sich nach der Bereinigung als neue Datei herunterladen; nicht unterstützte Dateitypen werden abgewiesen. |
| **FA-17** | Konfliktauflösung bei Überlappungen | **Must** | Treffen zwei Erkennungsregeln denselben oder einen überlappenden Textbereich, löst das System den Konflikt deterministisch auf. | Sortier- und Auswahlregel: Der längste Treffer gewinnt; bei identischer Länge gewinnt die höhere Konfidenz; bei erneutem Gleichstand die definierte Typ-Priorität (`IBAN > CREDIT_CARD > EMAIL > IP_ADDRESS`) und anschließend die frühere Startposition. Es entstehen keine Index-Verschiebungen im Ausgabetext. |
| **FA-18** | Konfidenz-Schwellenwert | **Should** | Ein einstellbarer Schwellenwert (z. B. `0.0` bis `1.0`) filtert Treffer unterhalb der gewählten Sicherheit heraus. | Bei Schwellenwert `0.8` werden ausschließlich Fundstellen mit `confidence >= 0.8` angezeigt und bereinigt. |
| **FA-19** | Analyse-Export (JSON / CSV) | **Should** | Die strukturierten Scan-Ergebnisse (Metadaten/Statistik) lassen sich als JSON oder CSV exportieren. | Der Export erzeugt eine syntaktisch valide JSON- bzw. CSV-Datei mit allen Fund-Metadaten (Typ, Position, Konfidenz). |
| **FA-20** | CLI-Tool für lokale Dateien | **Could** | Ein kleines Kommandozeilen-Werkzeug erlaubt das Scannen und Bereinigen lokaler Dateien im Terminal unter Nutzung derselben Kernlogik. | Aufruf via Terminal verarbeitet eine lokale `.txt`-Datei und gibt den bereinigten Text auf `stdout` oder in eine Zieldatei aus. |

---

## 6. Nicht-funktionale Anforderungen (NFA)

Die nicht-funktionalen Anforderungen sind nach Sommerville [1] in Produkt-, organisatorische und externe Anforderungen gegliedert.

### 6.1 Produktanforderungen

| ID | Kategorie | Priorität | Beschreibung und Messkriterium |
| :--- | :--- | :---: | :--- |
| **NFA-01** | Sicherheit (DoS und ReDoS) | **Must** | Zweistufiges Eingabelimit: (1) Maximale HTTP-Payload-/Dateigröße von 1 MB (bei Überschreitung sofortige Ablehnung mit HTTP 413 Payload Too Large); (2) Maximales Textlimit von 50.000 Zeichen für die Scan-Pipeline. Alle regulären Ausdrücke sind frei von verschachtelten Quantifizierern (Schutz vor Catastrophic Backtracking). |
| **NFA-02** | Benutzbarkeit und Barrierefreiheit | **Must** | Das Web-UI erfüllt WCAG 2.1 Level AA [2]: Farbkontrast >= 4,5:1, vollständige Bedienbarkeit per Tastatur (sichtbarer Fokus), semantisches HTML mit Screenreader-Statusmeldungen (`aria-live="polite"`) sowie Kennzeichnung von PII-Treffern über Text-Badges zusätzlich zu Farben (Farbenblindheit). |
| **NFA-03** | Effizienz (Performance) | **Must** | Die Verarbeitungszeit (Scan und Bereinigung) beträgt < 100 ms für Standardtexte bis 10.000 Zeichen auf handelsüblicher Entwicklungs-Hardware (gemessen über automatisierte Tests). |
| **NFA-04** | Zuverlässigkeit und Fehlerbehandlung | **Must** | Alle Fehler- und Ausnahmefälle werden abgefangen und mit standardisierten HTTP-Statuscodes sowie verständlichen JSON-Fehlermeldungen beantwortet: HTTP 400 Bad Request (z. B. unbekannte Strategie, ungültiges Dateiformat), HTTP 413 Payload Too Large (Limit überschritten), HTTP 422 Unprocessable Entity (leerer Text, ungültiges JSON-Schema). |

### 6.2 Organisatorische Anforderungen

| ID | Kategorie | Priorität | Beschreibung und Messkriterium |
| :--- | :--- | :---: | :--- |
| **NFA-05** | Auslieferung und Betrieb | **Must** | Die Anwendung ist über ein `Dockerfile` und eine `docker-compose.yml` mit einem Befehl reproduzierbar startbar. Der Container läuft aus Sicherheitsgründen unter einem unprivilegierten Non-Root-Benutzer. |
| **NFA-06** | Sprachkonvention | **Must** | Benutzeroberfläche (UI) und Projektdokumentation sind durchgängig auf Deutsch. Quellcode, Klassen-/Variablennamen, Kommentare und technische API-Feldnamen sind durchgängig auf Englisch. |
| **NFA-07** | Wartbarkeit und Erweiterbarkeit | **Must** | Neue Erkennungsregeln (`BaseRecognizer`) und Bereinigungsstrategien (`AnonymizationStrategy`) lassen sich als eigenständige Klassen hinzufügen, ohne die zentrale Verarbeitungs-Pipeline zu verändern (Open-Closed Principle). |

### 6.3 Externe Anforderungen

| ID | Kategorie | Priorität | Beschreibung und Messkriterium |
| :--- | :--- | :---: | :--- |
| **NFA-08** | Datenschutz (Zero-Retention) | **Must** | Das System arbeitet vollständig stateless: Es existiert keine Datenbank, keine temporäre Dateispeicherung auf dem Server und kein Rohdaten-Logging (weder Eingabetexte noch erkannte Klartext-PII dürfen in Server- oder Fehler-Logs erscheinen; geloggt werden maximal anonyme Metadaten wie Trefferanzahl und Dauer) [4]. |

---

## 7. Explizite Abgrenzung (Won't-Have für v1.0)

Folgende Funktionen sind für Version 1.0 bewusst ausgeschlossen, um einen stabilen, wartbaren Kern ohne technische Schulden sicherzustellen:

* **W1 – Kein ML-/KI-Training:** Kein eigenes Training und kein Hosting von Machine-Learning-, NLP- oder Transformer-Modellen.
* **W2 – Keine Bilderkennung / OCR:** Keine Verarbeitung von Bildern, Screenshots oder gescannten PDF-Dokumenten.
* **W3 – Kein Login und keine Persistenz:** Keine Benutzerkonten, keine Rechteverwaltung (RBAC) und keine persistente Datenbank.
* **W4 – Keine Mehrsprachigkeit (i18n):** Kein Sprachumschalter im UI oder in der Dokumentation (strikt Deutsch gemäß NFA-06).

---

## 8. Use Cases (Anwendungsfälle)

Abbildung 2 zeigt das zugehörige UML-Use-Case-Diagramm in der Notation nach OMG UML 2.5.1 [6]. Die vier zentralen Interaktionen inkl. Alternativ- und Ausnahmeszenarien sind nachfolgend tabellarisch spezifiziert.

![UML-Use-Case-Diagramm – PrivacyGuard](uml/use_cases.svg)

### UC-01: Text auf PII analysieren (Live-Scan)

| Feld | Beschreibung |
| :--- | :--- |
| **Akteur** | Endnutzer (Web-UI) oder externer API-Client |
| **Ziel** | Alle im Eingabetext enthaltenen PII-Daten identifizieren und übersichtlich anzeigen, ohne den Text bereits zu verändern. |
| **Vorbedingung** | PrivacyGuard-Dienst ist erreichbar; Eingabetext liegt als UTF-8-Text vor. |
| **Hauptszenario (Happy Path)** | 1. Akteur gibt Text in das Eingabefeld ein (oder sendet ihn per REST-Request) und startet den Scan.<br>2. System prüft Payload-Größe (≤ 1 MB) und Zeichenanzahl (≤ 50.000 Zeichen).<br>3. System führt alle aktiven Recognizer (FA-01 bis FA-04) aus.<br>4. System filtert Einträge der Allowlist (FA-15) heraus und löst Überlappungen deterministisch auf (FA-17).<br>5. System liefert Fundstellen (Typ, Position, Wert, Konfidenz) sowie Statistik (Anzahl je Typ, Dauer in ms) zurück.<br>6. Web-UI hebt Fundstellen farblich und mit Text-Badges hervor und füllt die Trefferliste. |
| **Alternativszenario** | A1 (Keine PII gefunden): Der Text enthält keine sensiblen Daten. System liefert eine leere Trefferliste und zeigt im UI die Meldung „Keine sensiblen Daten gefunden“ an. |
| **Ausnahmeszenarien (Exceptions)** | E1 (Leerer Text): Eingabetext ist leer oder besteht nur aus Leerzeichen → System bricht ab, liefert HTTP 422 Unprocessable Entity und zeigt einen Hinweis im UI.<br>E2 (Größenlimit überschritten): Payload > 1 MB oder Text > 50.000 Zeichen → System lehnt Verarbeitung ab und liefert HTTP 413 Payload Too Large (NFA-01). |
| **Nachbedingung** | Scan-Ergebnis ist sichtbar; keine Eingabedaten wurden gespeichert oder geloggt (NFA-08). |

### UC-02: Erkannte PII-Daten bereinigen (Strategie pro Datentyp)

| Feld | Beschreibung |
| :--- | :--- |
| **Akteur** | Endnutzer (Web-UI) oder externer API-Client |
| **Ziel** | Sensible Daten im Text gemäß den gewählten Strategien (global oder je Datentyp) datenschutzkonform transformieren. |
| **Vorbedingung** | Gültiger Eingabetext (und im Web-UI idealerweise vorheriger Scan aus UC-01). |
| **Hauptszenario (Happy Path)** | 1. Akteur wählt eine globale Standardstrategie und/oder individuelle Strategien pro PII-Typ (FA-12, z. B. `EMAIL` → Hashing, `IBAN` → Masking).<br>2. Akteur startet die Bereinigung.<br>3. System erkennt und bereinigt alle relevanten Fundstellen (von hinten nach vorne, um Zeichenindizes stabil zu halten) mithilfe der gewählten Strategien (FA-08 bis FA-11).<br>4. System gibt den bereinigten Text sowie die aktualisierte Audit-Statistik zurück.<br>5. Web-UI zeigt den bereinigten Text an und aktualisiert die `aria-live`-Statusmeldung für Screenreader. |
| **Alternativszenario** | A1 (Nur Standardstrategie): Akteur wählt keine typ-spezifische Zuordnung → System wendet die globale Standardstrategie (z. B. Masking) auf alle erkannten PII-Typen an. |
| **Ausnahmeszenarien (Exceptions)** | E1 (Unbekannte Strategie): API-Client übermittelt einen nicht unterstützten Strategienamen → System lehnt Request mit HTTP 400 Bad Request und Liste erlaubter Strategien ab.<br>E2 (Größenlimit / ungültiges Schema): Payload > 1 MB → HTTP 413; fehlerhaftes JSON → HTTP 422. |
| **Nachbedingung** | Bereinigter Text steht zum Kopieren oder Herunterladen bereit; Rohdaten wurden aus dem RAM verworfen. |

### UC-03: Text- oder Log-Datei hochladen und bereinigt herunterladen

| Feld | Beschreibung |
| :--- | :--- |
| **Akteur** | Endnutzer (Web-UI) |
| **Ziel** | Eine lokale `.txt`- oder `.log`-Datei bereinigen und das Ergebnis lokal als neue Datei speichern. |
| **Vorbedingung** | Nutzer befindet sich im Web-UI und besitzt eine lokale Text- oder Log-Datei. |
| **Hauptszenario (Happy Path)** | 1. Nutzer wählt über den Upload-Button eine `.txt`- oder `.log`-Datei aus.<br>2. System prüft Dateiendung, UTF-8-Lesbarkeit und Größenlimit (≤ 1 MB / ≤ 50.000 Zeichen).<br>3. Dateiinhalt wird in das Textfeld geladen und gemäß UC-01 analysiert.<br>4. Nutzer wählt gewünschte Strategien und führt die Bereinigung (UC-02) aus.<br>5. Nutzer klickt auf „Download“ und erhält die bereinigte Datei (z. B. `anonymized_<dateiname>.txt`). |
| **Alternativszenario** | A1 (Direkte Anpassung): Nutzer bearbeitet nach dem Upload noch einzelne Zeilen im Textfeld oder ergänzt die Allowlist, bevor er erneut scannt und herunterlädt. |
| **Ausnahmeszenarien (Exceptions)** | E1 (Ungültiges Dateiformat): Nutzer lädt z. B. eine `.pdf`-, `.png`- oder `.exe`-Datei hoch → System blockiert den Upload mit HTTP 400 Bad Request und verständlicher Fehlermeldung („Nur .txt- und .log-Dateien werden unterstützt“).<br>E2 (Datei zu groß): Datei überschreitet 1 MB oder 50.000 Zeichen → System lehnt Upload mit HTTP 413 Payload Too Large ab.<br>E3 (Ungültige Zeichenkodierung): Datei ist keine valide UTF-8-Textdatei → System bricht mit HTTP 400 Bad Request ab. |
| **Nachbedingung** | Bereinigte Datei ist lokal beim Nutzer gespeichert; auf dem Server verbleibt keine Kopie. |

### UC-04: Allowlist konfigurieren und Trefferliste sortieren

| Feld | Beschreibung |
| :--- | :--- |
| **Akteur** | Endnutzer (Web-UI) |
| **Ziel** | Gewünschte Begriffe/Domains von der Anonymisierung ausschließen und die erkannten Treffer gezielt prüfen. |
| **Vorbedingung** | Web-UI ist geöffnet (für die Sortierung liegt ein Scan-Ergebnis aus UC-01 vor). |
| **Hauptszenario (Happy Path)** | 1. Nutzer trägt einen oder mehrere Begriffe bzw. Domains in das Allowlist-Feld ein (z. B. `support@firma.de`).<br>2. Nutzer führt einen erneuten Scan aus; alle übereinstimmenden Begriffe werden ignoriert (FA-15).<br>3. Nutzer wählt im Dropdown der Trefferliste eine Sortieroption (*Typ*, *Häufigkeit* oder *Reihenfolge im Text*).<br>4. Web-UI sortiert die Anzeige ohne Datenverlust neu (FA-14). |
| **Alternativszenario** | A1 (Leere Allowlist): Das Allowlist-Feld bleibt leer → System wendet keine Ausschlüsse an. |
| **Ausnahmeszenarien (Exceptions)** | E1 (Ungültige/überlange Allowlist): Übergebene Allowlist überschreitet das zulässige Format oder Limit → System gibt HTTP 422 Unprocessable Entity bzw. einen Validierungshinweis im UI aus.<br>E2 (Sortierung ohne Treffer): Nutzer wählt eine Sortieroption bei leerer Trefferliste → UI bleibt stabil und zeigt weiterhin den Leerzustand ohne Fehler an. |
| **Nachbedingung** | Allowlist ist für die aktuelle Sitzung aktiv; Trefferliste entspricht der gewählten Sortierung. |

---

## 9. Systemevolution und Annahmen

Die Architektur wird von Beginn an auf modulare Erweiterbarkeit (NFA-07) ausgelegt, um erwartete Weiterentwicklungen ohne Umbau des Kerns zu ermöglichen:

* **Neue PII-Typen:** Zusätzliche Erkennungsregeln (z. B. FA-05 Telefonnummern, FA-06 Steuer-ID oder künftige länderspezifische Kennungen) können als neue Recognizer-Klassen ergänzt werden.
* **Weitere Eingabekanäle:** Durch eine klare Trennung von Kernlogik und API-Schicht lässt sich später ein CLI-Tool (FA-20) oder ein zusätzlicher Export-Handler (FA-19) anbinden, ohne die Erkennungs- oder Bereinigungslogik zu duplizieren.
* **Betriebsannahme:** PrivacyGuard wird in v1.0 als zustandsloser Single-Instance-Container (Docker) betrieben und ist für synchrone Text-Requests bis 1 MB ausgelegt.

---

## 10. Literatur- und Quellenverzeichnis

1. **Sommerville, I.** (2016): *Software Engineering* (10. Aufl.). Pearson Education. (Gliederung nicht-funktionaler Anforderungen in Produkt-, organisatorische und externe Anforderungen.)
2. **World Wide Web Consortium (W3C)** (2018): *Web Content Accessibility Guidelines (WCAG) 2.1*. W3C Recommendation. https://www.w3.org/TR/WCAG21/
3. **ISO/IEC 7064:2003**: *Information technology – Security techniques – Check character systems*. International Organization for Standardization. (Grundlage der Mod-97-Prüfziffer für IBANs und ISO-7064-Prüfziffernverfahren.)
4. **Europäische Union** (2016): *Verordnung (EU) 2016/679 (Datenschutz-Grundverordnung – DSGVO)*. Amtsblatt der Europäischen Union, L 119.
5. **Microsoft Corporation** (2024): *Microsoft Presidio – Data Protection and De-identification SDK*. https://microsoft.github.io/presidio/
6. **Object Management Group (OMG)** (2017): *Unified Modeling Language (UML) Specification, Version 2.5.1*. https://www.omg.org/spec/UML/2.5.1/
7. **ISO/IEC 7812-1:2017** (Luhn-Prüfsumme für Zahlungskarten) sowie **IETF RFC 791** (IPv4) und **RFC 4291** (IPv6-Adressarchitektur).
