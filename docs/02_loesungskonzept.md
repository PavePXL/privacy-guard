# Lösungskonzept und Softwarearchitektur: PrivacyGuard

| Metadaten | Details |
| :--- | :--- |
| **Projektname** | PrivacyGuard: Modularer PII-Detection- und Anonymization-Service |
| **Modul** | Software Engineering I (SWE 1.1, WS 2026) |
| **Team** | Johannes, Adam, Gina |
| **Version** | 1.0 |
| **Datum** | 28.12.2026 |
| **Referenz** | Anforderungsanalyse und Vision-Dokument (Version 1.0) |

---

## 1. Zielsetzung, Technologieentscheidung und Leitprinzipien

Dieses Dokument beschreibt den technischen Lösungsraum von PrivacyGuard und erläutert, wie die im begleitenden Dokument „Anforderungsanalyse und Vision-Dokument“ festgelegten funktionalen (FA-01 bis FA-20) und nicht-funktionalen Anforderungen (NFA-01 bis NFA-08) architektonisch, sicherheitstechnisch und organisatorisch umgesetzt werden.

### 1.1 Technologie-Stack und Begründung

| Komponente | Gewählte Technologie | Begründung |
| :--- | :--- | :--- |
| **Backend und API** | Python 3.12+, FastAPI, Pydantic v2, Uvicorn [8] | Gute Standardbibliotheks-Unterstützung für String- und Regex-Verarbeitung, strikte Eingabevalidierung per Pydantic, automatische OpenAPI-/Swagger-Dokumentation ohne manuellen Pflegeaufwand, hohe Ausführungsgeschwindigkeit (NFA-03). |
| **Web-Frontend** | HTML5, CSS3, Vanilla JavaScript (ausgeliefert über FastAPI `/static`) | Kein Build-Step-Overhead (kein npm/Webpack nötig), direkte Kontrolle über semantisches HTML, Tastaturfokus und ARIA-Attribute für WCAG 2.1 AA (NFA-02), geringe Angriffsfläche. |
| **Testing und QS** | `pytest`, `pytest-cov`, FastAPI `TestClient` (`httpx`), `ruff` | Deterministische Unit- und API-Tests mit Coverage-Messung (> 90 %) sowie Linting und Formatting in der CI-Pipeline. |
| **Container / Betrieb** | Docker (`python:3.12-slim`), Docker Compose | Reproduzierbare Ausführung auf Entwicklungs- und Prüfer-Rechnern mit einem Befehl, Non-Root-Absicherung (NFA-05). |
| **Sprachkonvention** | Code und API: Englisch / UI und Doku: Deutsch | Vermeidet inkonsistente Sprachmischung im Quellcode und hält Oberfläche sowie Projektdokumentation konsistent auf Deutsch (NFA-06). |

---

## 2. Softwarearchitektur und Architekturstile

PrivacyGuard kombiniert drei etablierte Architekturstile auf unterschiedlichen Ebenen, um hohe Kohäsion, lose Kopplung und Information Hiding sicherzustellen:

1. **Client-Server-Architektur (Systemebene):** Browser (Web-UI) oder externe REST-Clients kommunizieren zustandslos über HTTP/JSON mit dem FastAPI-Server.
2. **Strikte Schichtenarchitektur (Anwendungsebene):** Jede Schicht kennt nur die direkt darunterliegende Schnittstelle. Die API-Schicht greift niemals direkt auf einzelne Regex-Klassen zu, sondern ausschließlich auf die zentrale Fassade.
3. **Pipes-and-Filters-Architektur (Domänen-/Verarbeitungsebene):** Ein Eingabetext durchläuft eine deterministische Kette unabhängiger Verarbeitungsschritte (*Filter*), verbunden durch typisierte Datenobjekte (*Pipes*).

Abbildung 1 zeigt das Zusammenspiel der vier Schichten und der fünf Pipeline-Filter im Überblick.

![Schichtenarchitektur und Pipes-and-Filters-Pipeline von PrivacyGuard](uml/architecture_overview.svg)

### 2.1 Architektur-Trade-offs und bewusste Abgrenzung

| Entscheidung | Gewählte Lösung | Verworfene Alternative | Begründung (Trade-off) |
| :--- | :--- | :--- | :--- |
| **Deployment-Stil** | Modularer Monolith (1 Container) | Microservices (getrennte Analyzer-/Anonymizer-Services) | Keine Netzwerk-Latenz zwischen Analyse und Bereinigung (< 100 ms), deutlich geringerer Betriebs- und Testaufwand für ein 3er-Team; intern dennoch modular getrennt. |
| **Datenhaltung** | Stateless / Zero-Retention (nur RAM) | Relationale DB (PostgreSQL / SQLite) | Erfüllt NFA-08 durch Architektur (Privacy by Design), vermeidet DSGVO-Löschfristen [5] und Datenbank-Wartung. |
| **Erkennungs-Engine** | Deterministisch (Regex sowie Mod-97 / Luhn) [4] | ML-/NLP-Modelle (spaCy / Transformer) | Nachvollziehbare Ergebnisse, geringe RAM-Nutzung (< 100 MB), kurze Startzeit und reproduzierbare Tests; ML bleibt als spätere Erweiterung über `BaseRecognizer` offen. |

---

## 3. Komponentenentwurf und Entwurfsmuster (Design Patterns)

Die zugehörigen UML-Modelle sind als eigene Übersichtsgrafiken eingebunden: Abbildung 2 zeigt das Klassendiagramm mit GoF-Rollennamen [1], Abbildung 3 den zeitlichen Ablauf eines Bereinigungs-Requests über `POST /api/v1/anonymize`.

![UML-Klassendiagramm mit GoF-Rollennamen](uml/class_diagram.svg)

![UML-Sequenzdiagramm für POST /api/v1/anonymize](uml/sequence_diagram.svg)

### 3.1 Eingesetzte Entwurfsmuster

1. **Strategy Pattern (Verhaltensmuster) – Bereinigungsstrategien (FA-08 bis FA-12) [1]:**
   * GoF-Rollen: `Strategy` (`AnonymizationStrategy`), `ConcreteStrategy` (`MaskStrategy`, `ReplaceStrategy`, `HashStrategy`, `RedactStrategy`), `Context` (`AnonymizerEngine`).
   * Problem und Lösung: Statt einer wachsenden `if/elif`-Kette kapselt jede Bereinigungsart ihren Algorithmus in einer eigenen Klasse mit einheitlicher Methode `anonymize(value: str, entity_type: EntityType) -> str`.
   * Nutzen: Erfüllt das Open-Closed Principle (OCP) – neue Strategien können ohne Änderung an `AnonymizerEngine` ergänzt und isoliert getestet werden. Durch Übergabe einer Zuordnung `dict[EntityType, AnonymizationStrategy]` wird FA-12 (Strategie pro Datentyp) umgesetzt.

2. **Facade Pattern (Strukturmuster) – Zentrale Einstiegsschnittstelle (NFA-07) [1]:**
   * GoF-Rollen: `Facade` (`PrivacyGuardFacade`), `Subsystem classes` (`InputValidator`, `RecognizerRegistry`, `ConflictResolver`, `StrategyFactory`, `AnonymizerEngine`, `AuditBuilder`).
   * Problem und Lösung: Die API-Endpunkte (und später ein optionales CLI gemäß FA-20) müssten sonst alle sechs Pipeline-Komponenten in exakt richtiger Reihenfolge orchestrieren. `PrivacyGuardFacade` bündelt dies hinter zwei Methoden: `scan()` und `anonymize()`.
   * Nutzen: Reduzierte Kopplung zwischen API und Kernlogik; der Ablauf existiert genau einmal (Single Source of Truth).

3. **Registry und Factory Pattern – Erweiterbare Erkennungsmodule (FA-01 bis FA-07):**
   * Klassen: Abstrakte Basisklasse `BaseRecognizer` (`analyze(text: str) -> list[Finding]`), konkrete Implementierungen (`EmailRecognizer`, `IbanRecognizer`, `CreditCardRecognizer`, `IpAddressRecognizer`), verwaltet von `RecognizerRegistry`, sowie `StrategyFactory` zur Auflösung von Strategienamen aus JSON-Requests in Strategie-Objekte.
   * Nutzen: Neue PII-Typen (z. B. `PhoneRecognizer` oder `TaxIdRecognizer`) werden als Subklasse implementiert und in der Registry angemeldet, ohne die Pipeline zu ändern.

### 3.2 Bewusster Verzicht auf weitere Muster
* **Kein Singleton-Pattern:** Um die Testbarkeit mit `pytest` nicht durch globalen Zustand zu erschweren, werden `PrivacyGuardFacade` und `RecognizerRegistry` per FastAPI Dependency Injection (`Depends(...)`) bereitgestellt.
* **Kein Observer-Pattern:** Da PrivacyGuard ein synchroner Request-Response-Dienst ohne asynchrone Benachrichtigungsketten ist, würde ein Event-Bus unnötige Komplexität erzeugen.

### 3.3 Kernalgorithmen: Konfliktauflösung und Reverse-Index-Replacement

Abbildung 4 stellt den deterministischen Ablauf der Konfliktauflösung (FA-17) als UML-Aktivitätsdiagramm dar.

![UML-Aktivitätsdiagramm zur deterministischen Konfliktauflösung (FA-17)](uml/activity_conflict_resolution.svg)

#### 3.3.1 Deterministische Konfliktauflösung (FA-17)
1. **Vorfilterung:** Aus den rohen Fundstellen (`Finding(entity_type, start, end, text, confidence)`) werden zuerst alle Einträge der Allowlist (FA-15) sowie Fundstellen unterhalb von `min_confidence` (FA-18) entfernt. Ist die verbleibende Liste leer, wird eine leere Liste zurückgegeben.
2. **Sortierung der Kandidaten:** Alle verbleibenden Kandidaten werden nach folgender Rangordnung sortiert:
   1. Länge `(end - start)` absteigend (längster Treffer gewinnt),
   2. `confidence` absteigend (bei gleicher Länge gewinnt die höhere Konfidenz),
   3. feste Typ-Priorität (`IBAN > CREDIT_CARD > EMAIL > IP_ADDRESS`),
   4. `start` aufsteigend (frühere Position im Text als letzter Tie-Breaker).
3. **Gierige konfliktfreie Auswahl:** Beim sequentiellen Durchlauf über die sortierten Kandidaten wird ein Kandidat genau dann in `accepted` aufgenommen, wenn sein halboffenes Intervall `[start, end)` mit keinem bereits akzeptierten Intervall `a` überlappt (`candidate.end <= a.start` oder `candidate.start >= a.end`). Andernfalls wird der Kandidat verworfen, da der bereits akzeptierte Treffer länger oder höher priorisiert ist.
4. **Finale Textreihenfolge:** Abschließend wird `accepted` aufsteigend nach `start` sortiert, sodass API-Antwort und Web-UI die Fundstellen in natürlicher Lesereihenfolge erhalten.

#### 3.3.2 Stabile Textersetzung (Reverse-Index-Replacement)
Da Strategien die Textlänge verändern (z. B. `Redact` verkürzt, `Replace` verlängert), werden die konfliktfreien Fundstellen absteigend nach `start`-Index sortiert und von hinten nach vorne im String ersetzt. Alle davorliegenden Indizes bleiben dadurch unverändert gültig.

---

## 4. Schnittstellenvertrag (REST-API-Design)

Alle Endpunkte liegen unter dem versionierten Präfix `/api/v1` und kommunizieren in UTF-8-JSON (OpenAPI-Dokumentation automatisch unter `/docs`) [8].

### 4.1 Übersicht der Endpunkte

| Methode | Pfad | Zweck | Zugehörige Use Cases / FA |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/v1/health` | Betriebs- und Docker-Healthcheck (`{"status": "ok"}`) | NFA-05 |
| `POST` | `/api/v1/scan` | Analysiert Text ohne Veränderung; liefert Fundstellen und Statistik | UC-01, UC-04, FA-01–FA-04, FA-14, FA-15 |
| `POST` | `/api/v1/anonymize` | Analysiert und bereinigt Text mit Standard- und Typ-Strategien | UC-02, FA-08–FA-12, FA-17 |
| `POST` | `/api/v1/files/anonymize` | Nimmt `.txt`/`.log` per `multipart/form-data` entgegen und liefert bereinigten Inhalt | UC-03, FA-16 |

### 4.2 Beispielvertrag: `POST /api/v1/scan`

**Request:**

```json
{
  "text": "Kontakt: max@example.de, Support: support@firma.de, IBAN: DE89370400440532013000",
  "allowlist": ["support@firma.de"],
  "min_confidence": 0.5
}
```

**Response (HTTP 200 OK):**

```json
{
  "findings": [
    {
      "entity_type": "EMAIL",
      "text": "max@example.de",
      "start": 9,
      "end": 23,
      "confidence": 0.95
    },
    {
      "entity_type": "IBAN",
      "text": "DE89370400440532013000",
      "start": 58,
      "end": 80,
      "confidence": 1.0
    }
  ],
  "summary": {
    "total_findings": 2,
    "counts_by_type": {
      "EMAIL": 1,
      "IBAN": 1
    },
    "processing_time_ms": 2.4
  }
}
```

### 4.3 Beispielvertrag: `POST /api/v1/anonymize`

**Request:**

```json
{
  "text": "Kontakt: max@example.de, IBAN: DE89370400440532013000",
  "default_strategy": "mask",
  "strategies_by_type": {
    "EMAIL": "hash",
    "IBAN": "replace"
  },
  "allowlist": []
}
```

Erlaubte Strategiewerte: `"mask"`, `"replace"`, `"hash"`, `"redact"`.

**Response (HTTP 200 OK):**

```json
{
  "anonymized_text": "Kontakt: #a8f9c2d1, IBAN: <IBAN>",
  "summary": {
    "total_findings": 2,
    "counts_by_type": {
      "EMAIL": 1,
      "IBAN": 1
    },
    "processing_time_ms": 3.1
  }
}
```

### 4.4 Standardisierte Fehlerbehandlung (NFA-04)

Alle Fehlerfälle werden einheitlich über zentrale FastAPI-Exception-Handler abgefangen und ohne Rückgabe sensibler Nutzereingaben im JSON-Format ausgeliefert.

| HTTP-Status | Fehlercode (`error_code`) | Auslöser (Use-Case-Exception) |
| :---: | :--- | :--- |
| **400** | `INVALID_STRATEGY` / `INVALID_FILE_TYPE` / `INVALID_ENCODING` | Unbekannter Strategiename, Upload einer Nicht-`.txt`/`.log`-Datei oder ungültige UTF-8-Datei. |
| **413** | `PAYLOAD_TOO_LARGE` / `TEXT_LIMIT_EXCEEDED` | Request- oder Dateigröße > 1 MB oder Textlänge > 50.000 Zeichen (NFA-01). |
| **422** | `VALIDATION_ERROR` | Leerer/Whitespace-Text, fehlende Pflichtfelder oder ungültiges JSON-Schema (Pydantic). |

**Beispiel-Fehlerantwort (HTTP 413):**

```json
{
  "error_code": "TEXT_LIMIT_EXCEEDED",
  "message": "Die Eingabe überschreitet das zulässige Limit von 50.000 Zeichen."
}
```

---

## 5. Sicherheitskonzept (Security by Design)

| Schutzbereich | Konkrete technische Maßnahme | Bezug |
| :--- | :--- | :--- |
| **Zero-Retention und Safe Logging** | Keine Datenbank, keine temporären Dateien auf der Festplatte (Uploads werden über `await file.read()` ausschließlich im RAM verarbeitet). Ein zentraler FastAPI-Exception-Handler fängt auch 422-Fehler ab und verhindert, dass Pydantic-Fehlermeldungen oder Server-Logs den Eingabetext (`input`-Wert) ausgeben. Geloggt werden ausschließlich anonyme Metadaten (`status_code`, `total_findings`, `processing_time_ms`). | NFA-08 |
| **DoS- und ReDoS-Schutz** | Zweistufige Abwehr: (1) ASGI-Middleware prüft `Content-Length` bzw. gelesene Bytes hart auf max. 1 MB (sofortiges HTTP 413); (2) Eingabevalidierung begrenzt Texte auf max. 50.000 Zeichen. Alle Regex-Ausdrücke der Kern-Recognizer sind strikt linear aufgebaut (keine verschachtelten Quantifizierer wie `(a+)+`) [6]. Falls das Could-Have FA-07 (benutzerdefinierte Regex-Regeln) umgesetzt wird, ist der Einsatz von `google-re2` verpflichtend. | NFA-01, NFA-03 |
| **Kryptografisches Hashing** | `HashStrategy` generiert pro Request einen neuen kryptografischen Zufalls-Salt (`secrets.token_bytes(16)`), berechnet `SHA-256(salt + value)` und gibt `#<erste 8 Hex-Zeichen>` zurück. Identische Werte innerhalb desselben Dokuments bleiben konsistent pseudonymisiert, sind aber über Requests hinweg nicht korrelierbar und gegen Rainbow-Tables geschützt. | FA-10 |
| **Container-Hardening** | Das Docker-Image basiert auf `python:3.12-slim`, legt einen unprivilegierten Benutzer `appuser` an (`USER appuser`), enthält keine Entwicklungs-Tools oder Secrets und exponiert ausschließlich den Applikationsport (`8000`). | NFA-05 |
| **XSS-Schutz im Web-UI** | Bei der Markierung von Fundstellen im Browser wird niemals unescaped Nutzereingabe über `innerHTML` eingefügt; Textknoten werden über `document.createTextNode()` erzeugt [6]. | NFA-02 |

---

## 6. UX-, Ergonomie- und Barrierefreiheitskonzept (WCAG 2.1 AA)

### 6.1 Ergonomischer Nutzerfluss (Zweistufiges Arbeitsmodell)
Auf Basis des abgestimmten UI-Wireframes (Abbildung 5) folgt das Web-UI einem zweistufigen Ablauf (FA-13 bis FA-16):

![Schematisches Wireframe der PrivacyGuard Web-Oberfläche](assets/wireframe_ui.svg)

1. **Eingabe und Konfiguration:** Beschriftetes Textfeld für Rohdaten, Button zum Hochladen von `.txt`/`.log`-Dateien sowie ein optionales Feld für die Allowlist (kommagetrennt).
2. **Schritt 1 – Scan und Transparenz:** Klick auf „Text scannen“ markiert alle Treffer direkt in einer Vorschauansicht und füllt die seitliche Trefferliste inkl. Audit-Summary (z. B. *„3× E-Mail, 1× IBAN – 2,4 ms“*). Über ein Dropdown lässt sich die Liste nach *Typ*, *Häufigkeit* oder *Textreihenfolge* sortieren.
3. **Schritt 2 – Gezielte Bereinigung und Export:** Der Nutzer wählt eine Standardstrategie oder unterschiedliche Strategien je Datentyp (FA-12), klickt auf „Bereinigen“ und kann das Ergebnis in die Zwischenablage kopieren oder als `.txt`-Datei herunterladen.

### 6.2 Verbindliche WCAG-2.1-AA-Maßnahmen (NFA-02)
* **Keine reine Farbcodierung (Erfolgskriterium 1.4.1) [3]:** Jeder erkannte PII-Treffer erhält neben einer kontrastreichen Hintergrundfarbe ein lesbares Text-Badge (z. B. `[E-MAIL]`, `[IBAN]`, `[KK]`, `[IP]`).
* **Farbkontrast (1.4.3):** Alle Texte, Buttons und Badges erreichen ein Kontrastverhältnis von mindestens 4,5:1 (geprüft mit Browser-DevTools / Lighthouse).
* **Tastaturbedienbarkeit (2.1.1 und 2.4.7):** Alle interaktiven Elemente (Upload, Scan, Dropdowns, Strategie-Auswahl, Bereinigen, Download) sind vollständig per `Tab`/`Enter`/`Space` erreichbar und besitzen einen sichtbaren `:focus-visible`-Rahmen.
* **Screenreader-Unterstützung (4.1.3):** Semantische Landmarks (`<header>`, `<main>`, `<section>`), explizite `<label for="...">`-Verknüpfungen und ein `aria-live="polite"`-Statusbereich, der Scan-Ergebnisse und Fehlermeldungen automatisch vorliest.

---

## 7. Vorgehensmodell, Projektplan und Qualitätssicherung

### 7.1 Wahl und Begründung des Vorgehensmodells
Wir setzen ein hybrides Vorgehensmodell ein:

* **Makro-Ebene (Semesterrahmen):** Iterativ-inkrementelle Meilensteine entlang der Vorlesungs- und Abgabetermine (Anforderung → Entwurf → 3 Umsetzungs-Inkremente → Abnahme).
* **Mikro-Ebene (Teamalltag):** Kanban über ein GitHub-Project-Board (`Backlog` → `To Do` → `In Progress` → `Code Review` → `Done`) mit einem WIP-Limit von 2 Tickets in *In Progress*.
* **Begründung:** Für ein 3er-Team mit paralleler Semesterbelastung erzeugt klassisches Scrum unnötigen Meeting-Overhead, während ein reines Wasserfallmodell späte Überraschungen beim Frontend-Highlighting riskiert. Kanban sorgt für hohe Transparenz und gleichmäßigen Durchsatz, während das inkrementelle Vorgehen frühzeitig ein lauffähiges System liefert und bei Zeitdruck ein geordnetes Streichen von Should- und Could-Haves erlaubt.

### 7.2 Inkrementeller Projekt- und Meilensteinplan

| Inkrement / Phase | Kerninhalte und Artefakte | Erfolgskriterium (Meilenstein) |
| :--- | :--- | :--- |
| **Phase 0: Spezifikation und Setup** | Anforderungsanalyse, Lösungskonzept, UML-Diagramme, GitHub-Repo, Kanban-Board und `AGENTS.md` | Abgestimmte Baseline auf `main`, CI-Grundgerüst aktiv. |
| **Inkrement 1: Core-Engine** | `BaseRecognizer`, `EmailRecognizer`, `IbanRecognizer` (Mod-97), `CreditCardRecognizer` (Luhn), `IpAddressRecognizer`, Bereinigungsstrategien (FA-08–FA-11), Allowlist, Konfliktauflösung (FA-17), Unit-Tests | Alle Core-Tests in `pytest` grün, > 90 % Coverage im Core. |
| **Inkrement 2: REST-API und Basis-UI** | `PrivacyGuardFacade`, FastAPI-Endpunkte (`/health`, `/scan`, `/anonymize`, `/files/anonymize`), 1-MB-/50k-Limits, Fehlercodes 400/413/422, Basis-Web-UI (Scan und Bereinigen) | Durchstich Browser ↔ API lauffähig; API-Systemtests grün. |
| **Inkrement 3: UX, WCAG und Docker** | Sortierbare Trefferliste, Strategie pro Datentyp im UI, Datei-Upload/Download, WCAG-2.1-AA-Prüfung, `Dockerfile` (Non-Root) und `docker-compose.yml`, Performance-Test (< 100 ms) | 100 % der Must-Haves erfüllt, mind. 3 Tage Puffer vor Abgabe. |
| **Optional (Should-Haves)** | Telefonnummern (FA-05), Steuer-ID (FA-06), Konfidenz-Regler (FA-18), JSON-/CSV-Export (FA-19) | Nur bei abgeschlossenem Inkrement 3 und freiem Zeitpuffer. |

### 7.3 Versionsverwaltung, CI/CD und Teststrategie
* **Git-Workflow:** Geschützter `main`-Branch, Entwicklung ausschließlich auf kurzen Feature-Branches (`feat/...`, `fix/...`, `docs/...`), 100 % Pull-Request-Review-Quote (mind. 1 anderes Teammitglied prüft vor Merge).
* **Docs-as-Code-Regel (Definition of Done):** Ändert ein PR eine Schnittstelle, ein Muster oder Startbefehle, wird die Doku im selben PR aktualisiert.
* **Teststufen (V-Modell) [2] und CI-Pipeline (GitHub Actions):** Bei jedem Push/PR laufen automatisch `ruff` (Linting) und `pytest --cov=app` (Ziel: > 90 % Coverage):
  1. *Komponententests:* Jeder Recognizer (inkl. falscher Mod-97-/Luhn-Prüfziffern als Negativtests), jede Strategie, Konfliktauflösung und Allowlist.
  2. *Systemtests:* FastAPI `TestClient` für alle Endpunkte, HTTP-Ausnahmen (400, 413, 422), Zero-Retention-Log-Prüfung und Performance-Test (< 100 ms bei 10.000 Zeichen).
  3. *Abnahmetest:* Manuelle Checkliste gegen alle Must-Haves inkl. Tastatur-Navigation und Kontrastprüfung im Browser.

---

## 8. Kosten-, Auslieferungs- und Stilllegungsplanung (End-of-Life)

### 8.1 Kostenkalkulation (Entwicklung und Betrieb)
* **Direkte Projektkosten (Semesterprojekt):** 0 € durch ausschließliche Nutzung von Open-Source-Software (Python, FastAPI, Docker, GitHub Free).
* **Personenaufwand (Kalkulationsbasis):** 3 Teammitglieder × ca. 4–5 h/Woche über ca. 6 aktive Projektwochen ≈ 75–90 Personenstunden gesamt (verteilt auf ca. 25 % Spezifikation/Doku/UML, 50 % Implementierung Backend und UI, 25 % Testing/CI/Docker). Bei einem fiktiven internen Stundensatz von 60 €/h entspräche dies kalkulatorischen Entwicklungskosten von ca. 4.500–5.400 €.
* **Hypothetische Betriebskosten (Produktivbetrieb):** Durch das zustandslose Design ohne Datenbank und ohne GPU-/ML-Bedarf genügt eine kleine Container-Instanz (0,5 vCPU, 512 MB RAM, z. B. Cloud Run / Hetzner / Azure Container Apps) für ca. 5–10 € / Monat.

### 8.2 Auslieferungskonzept
* Die Auslieferung erfolgt als kompaktes Docker-Image (`Dockerfile` und `docker-compose.yml`).
* Start auf jedem Zielsystem mit Docker über einen einzelnen Befehl:

```bash
docker compose up --build
```

* Anschließend ist das Web-UI unter `http://localhost:8000` und die interaktive OpenAPI-Dokumentation unter `http://localhost:8000/docs` erreichbar.

### 8.3 Stilllegungsplanung (End-of-Life)
Auch für einen leichtgewichtigen Dienst wird ein geordneter Lebenszyklus bis zur Stilllegung definiert:

1. **API-Versionierung und Deprecation:** Alle Endpunkte liegen unter `/api/v1/`. Bei einer Ablösung werden mindestens 90 Tage vor Abschaltung HTTP-`Deprecation`- und `Sunset`-Header [7] ausgespielt und Nutzer im Web-UI per Banner informiert.
2. **Sichere Abschaltung (Fail-Closed):** Nach Ablauf der Frist wird der Container gestoppt und der Port geschlossen, sodass keine ungeschützten Anfragen mehr angenommen werden.
3. **Datenlöschung:** Aufgrund der strikten Zero-Retention-Architektur (NFA-08) existieren weder Datenbanken noch persistierte Nutzereingaben, die migriert oder gelöscht werden müssten. Abschließend werden lediglich das Container-Image und etwaige Infrastruktur-Metadaten-Logs regulär rotiert bzw. entfernt.

---

## 9. Rückverfolgbarkeitsmatrix (Traceability-Matrix)

Die folgende Matrix verknüpft sämtliche Anforderungen aus dem Dokument „Anforderungsanalyse und Vision-Dokument“ durchgängig mit den zugehörigen Use Cases, Architekturkomponenten und geplanten Testnachweisen.

| ID | Anforderung (Kurzbezeichnung) | Use Case | Architekturkomponente(n) | Verifikation / Testnachweis |
| :--- | :--- | :--- | :--- | :--- |
| **FA-01** | E-Mail-Erkennung | UC-01, UC-02 | `EmailRecognizer`, `RecognizerRegistry` | Komponententest (Positiv-/Negativfälle) |
| **FA-02** | IBAN-Erkennung (Mod-97) | UC-01, UC-02 | `IbanRecognizer`, `RecognizerRegistry` | Komponententest (falsche Mod-97-Prüfziffer) |
| **FA-03** | Kreditkarten-Erkennung (Luhn) | UC-01, UC-02 | `CreditCardRecognizer`, `RecognizerRegistry` | Komponententest (falsche Luhn-Prüfsumme) |
| **FA-04** | IP-Adressen-Erkennung (IPv4/IPv6) | UC-01, UC-02 | `IpAddressRecognizer`, `RecognizerRegistry` | Komponententest (ungültige Oktette) |
| **FA-05** | Telefonnummern-Erkennung (Should) | UC-01, UC-02 | `PhoneRecognizer` *(geplant)* | Komponententest *(optional)* |
| **FA-06** | Deutsche Steuer-ID (Should) | UC-01, UC-02 | `TaxIdRecognizer` *(geplant)* | Komponententest *(optional)* |
| **FA-07** | Erweiterte PII-Muster (Could) | UC-01, UC-02 | `BaseRecognizer` + `google-re2` | Komponententest + ReDoS-Prüfung |
| **FA-08** | Strategie: Masking | UC-02 | `MaskStrategy`, `StrategyFactory` | Komponententest |
| **FA-09** | Strategie: Replace | UC-02 | `ReplaceStrategy`, `StrategyFactory` | Komponententest |
| **FA-10** | Strategie: Hashing (Salted SHA-256) | UC-02 | `HashStrategy`, `StrategyFactory` | Komponententest (Salt pro Request) |
| **FA-11** | Strategie: Redact | UC-02 | `RedactStrategy`, `StrategyFactory` | Komponententest |
| **FA-12** | Strategie pro Datentyp | UC-02, UC-03 | `AnonymizerEngine`, `PrivacyGuardFacade`, Web-UI | Komponenten- und Systemtest |
| **FA-13** | Live-Analyse und Maskierung (Web-UI) | UC-01, UC-02 | Web-UI (`app.js`), `FastAPIRouter` | Abnahmetest im Browser |
| **FA-14** | Audit-Summary und Sortierung | UC-01, UC-04 | `AuditBuilder`, `AuditSummary`, Web-UI | Komponenten-, System- und Abnahmetest |
| **FA-15** | Allowlist / Whitelist | UC-01, UC-04 | `ConflictResolver`, `InputValidator` | Komponenten- und Systemtest |
| **FA-16** | Datei-Upload und Download | UC-03 | `FastAPIRouter` (`/files/anonymize`), Web-UI | Systemtest (`TestClient`) und Abnahmetest |
| **FA-17** | Konfliktauflösung bei Überlappungen | UC-01, UC-02 | `ConflictResolver`, `AnonymizerEngine` | Komponententest (Länge, Konfidenz, Priorität, Indizes) |
| **FA-18** | Konfidenz-Schwellenwert (Should) | UC-01 | `ConflictResolver`, `ScanRequest` | Komponenten- und Systemtest *(optional)* |
| **FA-19** | Analyse-Export JSON/CSV (Should) | UC-01 | Export-Handler *(geplant)* | Systemtest *(optional)* |
| **FA-20** | CLI-Tool (Could) | UC-01, UC-02 | CLI-Adapter → `PrivacyGuardFacade` *(geplant)* | Systemtest *(optional)* |
| **NFA-01** | DoS- und ReDoS-Schutz (1 MB / 50k) | UC-01–UC-03 | ASGI-Middleware, `InputValidator`, Recognizer | Systemtest (HTTP 413) und Regex-Review |
| **NFA-02** | Barrierefreiheit (WCAG 2.1 AA) | UC-01–UC-04 | Web-UI (`index.html`, `styles.css`, `app.js`) | Abnahmetest (Kontrast, Tastatur, ARIA) |
| **NFA-03** | Effizienz (< 100 ms / 10k Zeichen) | UC-01, UC-02 | `PrivacyGuardFacade` + Core-Pipeline | Automatisierter Performance-Test |
| **NFA-04** | Standardisierte Fehlerbehandlung | UC-01–UC-04 | FastAPI-Exception-Handler | Systemtest (HTTP 400 / 413 / 422) |
| **NFA-05** | Container-Betrieb (Non-Root) | UC-01–UC-04  | `Dockerfile`, `docker-compose.yml`, `/health` | Container-Build und Healthcheck-Test |
| **NFA-06** | Sprachkonvention (DE / EN) | UC-01–UC-04  | Gesamtes Repository und Web-UI | Pull-Request-Review und Linting |
| **NFA-07** | Wartbarkeit und Erweiterbarkeit (OCP) | UC-01–UC-04  | `BaseRecognizer`, `AnonymizationStrategy`, Facade | Code-Review und Architekturprüfung |
| **NFA-08** | Datenschutz (Zero-Retention) | UC-01–UC-04  | RAM-only Uploads, Safe-Logging-Handler | Systemtest (Log-Inspektion ohne PII) |

---

## 10. Literatur- und Quellenverzeichnis

1. **Gamma, E., Helm, R., Johnson, R. und Vlissides, J.** (1994): *Design Patterns: Elements of Reusable Object-Oriented Software*. Addison-Wesley. (Facade- und Strategy-Entwurfsmuster.)
2. **Sommerville, I.** (2016): *Software Engineering* (10. Aufl.). Pearson Education. (Architekturstile, V-Modell, Teststufen und Anforderungsmanagement.)
3. **World Wide Web Consortium (W3C)** (2018): *Web Content Accessibility Guidelines (WCAG) 2.1*. W3C Recommendation. https://www.w3.org/TR/WCAG21/
4. **ISO/IEC 7064:2003** (Mod-97-Prüfziffernverfahren) und **ISO/IEC 7812-1:2017** (Luhn-Prüfsumme für Zahlungskarten). International Organization for Standardization.
5. **Europäische Union** (2016): *Verordnung (EU) 2016/679 (Datenschutz-Grundverordnung – DSGVO)*. Amtsblatt der Europäischen Union, L 119.
6. **OWASP Foundation** (2024): *Regular Expression Denial of Service (ReDoS)* und *Cross Site Scripting Prevention Cheat Sheet*. https://cheatsheetseries.owasp.org/
7. **IETF RFC 8594** (2019): *The Sunset HTTP Header Field*, sowie **IETF RFC 9745** (2025): *The Deprecation HTTP Response Header Field*.
8. **FastAPI und Pydantic v2 Dokumentation** (2024/2025): https://fastapi.tiangolo.com/ und https://docs.pydantic.dev/
