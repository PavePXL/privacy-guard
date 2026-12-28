# Lösungskonzept & Softwarearchitektur – PrivacyGuard

| Metadaten | Details |
| :--- | :--- |
| **Projektname** | PrivacyGuard – Modularer PII-Detection & Anonymization Service |
| **Modul** | Software Engineering I (SWE 1.1, WS 2026) |
| **Team** | Johannes, Adam, Gina |
| **Version** | 1.0 |
| **Datum** | 28.12.2026 |
| **Referenz** | `docs/01_anforderungsanalyse.md` (Version 1.0) |

---

## 1. Zielsetzung, Technologieentscheidung & Leitprinzipien

Dieses Dokument beschreibt den technischen **Lösungsraum** von **PrivacyGuard** und beantwortet, **wie** die in `docs/01_anforderungsanalyse.md` festgelegten funktionalen (`FA-01` bis `FA-20`) und nicht-funktionalen Anforderungen (`NFA-01` bis `NFA-08`) architektonisch, sicherheitstechnisch und organisatorisch umgesetzt werden.

### 1.1 Technologie-Stack & Begründung

| Komponente | Gewählte Technologie | Begründung |
| :--- | :--- | :--- |
| **Backend & API** | **Python 3.12+**, **FastAPI**, **Pydantic v2**, **Uvicorn** | Ausgezeichnete Unterstützung für String-/Regex-Verarbeitung, strikte Eingabevalidierung per Pydantic, automatische OpenAPI-/Swagger-Dokumentation ohne manuellen Pflegeaufwand, hohe Ausführungsgeschwindigkeit (`NFA-03`). |
| **Web-Frontend** | **HTML5, CSS3, Vanilla JavaScript** (ausgeliefert über FastAPI `/static`) | Kein Build-Step-Overhead (kein npm/Webpack nötig), volle Kontrolle über semantisches HTML, Tastaturfokus und ARIA-Attribute für **WCAG 2.1 AA** (`NFA-02`), minimale Angriffsfläche. |
| **Testing & QS** | **pytest**, **pytest-cov**, **FastAPI TestClient (httpx)**, **ruff** | Deterministische Unit- und API-Tests mit Coverage-Messung (> 90 %) sowie schnelles Linting/Formatting in der CI-Pipeline. |
| **Container / Betrieb** | **Docker** (`python:3.12-slim`), **Docker Compose** | Reproduzierbare Ausführung auf allen Entwickler- und Prüfer-Rechnern in einem Befehl, Non-Root-Absicherung (`NFA-05`). |
| **Sprachkonvention** | **Code & API: Englisch** / **UI & Doku: Deutsch** | Vermeidet inkonsistentes „Denglisch“ im Quellcode und hält gleichzeitig Oberfläche und Projektdokumentation konsistent auf Deutsch (`NFA-06`). |

---

## 2. Softwarearchitektur & Architekturstile

PrivacyGuard kombiniert drei bewährte Architekturstile auf unterschiedlichen Ebenen, um **hohe Kohäsion**, **lose Kopplung** und **Information Hiding** sicherzustellen:

1. **Client-Server-Architektur (Systemebene):** Browser (Web-UI) oder externe REST-Clients kommunizieren zustandslos über HTTP/JSON mit dem FastAPI-Server.
2. **Strikte Schichtenarchitektur (Anwendungsebene):** Jede Schicht kennt nur die direkt darunterliegende Schnittstelle – die API-Schicht greift niemals direkt auf einzelne Regex-Klassen zu, sondern ausschließlich auf die zentrale Fassade.
3. **Pipes-and-Filters-Architektur (Domänen-/Verarbeitungsebene):** Ein Eingabetext durchläuft eine deterministische Kette unabhängiger Verarbeitungsschritte (*Filter*), verbunden durch klar typisierte Datenobjekte (*Pipes*).

```text
+-----------------------------------------------------------------------+
|  1. Präsentationsschicht (Clients)                                    |
|     Web-UI (HTML5/CSS3/JS, WCAG 2.1 AA)   |   Externe REST-Clients    |
+-----------------------------------+-----------------------------------+
                                    | HTTP / JSON (max. 1 MB -> HTTP 413)
                                    v
+-----------------------------------------------------------------------+
|  2. API-Schicht (FastAPI Router, Pydantic Schemas, Exception Handler) |
|     POST /api/v1/scan  |  POST /api/v1/anonymize  |  /files/anonymize |
+-----------------------------------+-----------------------------------+
                                    | Aufruf einer Methode
                                    v
+-----------------------------------------------------------------------+
|  3. Service- / Facade-Schicht (PrivacyGuardFacade)                    |
|     Kapselt den gesamten Workflow für API und optionales CLI          |
+-----------------------------------+-----------------------------------+
                                    |
                                    v
+-----------------------------------------------------------------------+
|  4. Domain- / Core-Pipeline (Pipes-and-Filters)                       |
|                                                                       |
|  [Filter 1: Validation]   -> Zeichenlimit (50.000), UTF-8-Prüfung     |
|           |                                                           |
|           v                                                           |
|  [Filter 2: Detection]    -> RecognizerRegistry (E-Mail, IBAN, CC, IP)|
|           |                                                           |
|           v                                                           |
|  [Filter 3: Filtering]    -> Allowlist-Ausschluss & Min-Confidence    |
|           |                                                           |
|           v                                                           |
|  [Filter 4: Resolution]   -> Deterministische Konfliktauflösung       |
|           |                                                           |
|           v                                                           |
|  [Filter 5: Anonymizer]   -> Strategy Pattern (pro Datentyp/Default)  |
|                              + Reverse-Index-Replacement              |
+-----------------------------------------------------------------------+
```

### 2.1 Architektur-Trade-offs & bewusste Abgrenzung

| Entscheidung | Gewählte Lösung | Verworfene Alternative | Begründung (Trade-off) |
| :--- | :--- | :--- | :--- |
| **Deployment-Stil** | **Modularer Monolith** (1 Container) | Microservices (getrennte Analyzer-/Anonymizer-Services) | Keine Netzwerk-Latenz zwischen Analyse und Bereinigung (`< 100 ms`), drastisch geringerer Betriebs- und Testaufwand für ein 3er-Team; trotzdem intern sauber modular getrennt. |
| **Datenhaltung** | **Stateless / Zero-Retention** (nur RAM) | Relationale DB (PostgreSQL / SQLite) | Erfüllt `NFA-08` durch Architektur (*Privacy by Design*), eliminiert DSGVO-Löschfristen und Datenbank-Wartung. |
| **Erkennungs-Engine** | **Deterministisch** (Regex + Mod-97 / Luhn) | ML-/NLP-Modelle (spaCy / Transformer) | Volle Nachvollziehbarkeit, minimale RAM-Nutzung (< 100 MB), sofortige Startzeit und reproduzierbare Tests; ML bleibt als spätere Erweiterung über `BaseRecognizer` offen. |

---

## 3. Komponentenentwurf & Design Patterns (GoF)

Die zugehörigen UML-Modelle (Klassendiagramm mit GoF-Rollennamen und Sequenzdiagramm) liegen im Ordner `docs/uml/` (`class_diagram.puml`, `sequence_diagram.puml`).

### 3.1 Eingesetzte Entwurfsmuster

1. **Strategy Pattern (Verhaltensmuster) – Bereinigungsstrategien (`FA-08`–`FA-12`)**
   * **GoF-Rollen:** `Strategy` (`AnonymizationStrategy`), `ConcreteStrategy` (`MaskStrategy`, `ReplaceStrategy`, `HashStrategy`, `RedactStrategy`), `Context` (`AnonymizerEngine`).
   * **Problem & Lösung:** Statt einer wachsenden `if/elif`-Kette kapselt jede Bereinigungsart ihren Algorithmus in einer eigenen Klasse mit einheitlicher Methode `anonymize(value: str, entity_type: EntityType) -> str`.
   * **Nutzen:** Erfüllt das *Open-Closed Principle (OCP)* – neue Strategien können ohne Änderung an `AnonymizerEngine` ergänzt und isoliert getestet werden. Durch Übergabe einer Zuordnung `dict[EntityType, AnonymizationStrategy]` wird `FA-12` (Strategie pro Datentyp) sauber umgesetzt.

2. **Facade Pattern (Strukturmuster) – Zentrale Einstiegsschnittstelle (`NFA-07`)**
   * **GoF-Rollen:** `Facade` (`PrivacyGuardFacade`), `Subsystem classes` (`InputValidator`, `RecognizerRegistry`, `ConflictResolver`, `AnonymizerEngine`, `AuditBuilder`).
   * **Problem & Lösung:** Die API-Endpunkte (und später ein optionales CLI `FA-20`) müssten sonst alle fünf Pipeline-Komponenten in exakt richtiger Reihenfolge orchestrieren. `PrivacyGuardFacade` bündelt dies hinter zwei klaren Methoden: `scan(request)` und `anonymize(request)`.
   * **Nutzen:** Stark reduzierte Kopplung zwischen API und Kernlogik; der Ablauf existiert genau einmal (*Single Source of Truth*).

3. **Registry / Factory Pattern – Erweiterbare Erkennungsmodule (`FA-01`–`FA-07`)**
   * **Klassen:** Abstrakte Basisklasse `BaseRecognizer` (`analyze(text: str) -> list[Finding]`), konkrete Implementierungen (`EmailRecognizer`, `IbanRecognizer`, `CreditCardRecognizer`, `IpAddressRecognizer`), verwaltet von `RecognizerRegistry`, sowie `StrategyFactory` zur Auflösung von Strategienamen aus JSON-Requests in Strategie-Objekte.
   * **Nutzen:** Neue PII-Typen (z. B. `PhoneRecognizer` oder `TaxIdRecognizer`) werden einfach als Subklasse implementiert und in der Registry angemeldet, ohne die Pipeline anzufassen.

### 3.2 Bewusster Verzicht auf weitere Muster
* **Kein Singleton-Pattern:** Um die Testbarkeit mit `pytest` nicht durch globalen Zustand zu erschweren, werden `PrivacyGuardFacade` und `RecognizerRegistry` per FastAPI **Dependency Injection** (`Depends(...)`) bereitgestellt.
* **Kein Observer-Pattern:** Da PrivacyGuard ein synchroner Request-Response-Dienst ohne asynchrone Benachrichtigungsketten ist, würde ein Event-Bus nur unnötige Komplexität erzeugen.

### 3.3 Kernalgorithmen: Konfliktauflösung & Reverse-Index-Replacement

1. **Konfliktauflösung (`FA-17`):**
   * Alle erkannten Fundstellen (`Finding(entity_type, start, end, text, confidence)`) werden sortiert nach:
     1. `start` aufsteigend (Textreihenfolge),
     2. Länge `(end - start)` absteigend (**längster Treffer gewinnt**),
     3. `confidence` absteigend (bei gleicher Länge gewinnt die höhere Konfidenz; bei erneutem Gleichstand die feste Typ-Priorität `IBAN > CREDIT_CARD > EMAIL > IP_ADDRESS`).
   * Beim sequentiellen Durchlauf wird ein Treffer verworfen, sobald sein Intervall `[start, end)` mit dem zuletzt akzeptierten Treffer überlappt (`candidate.start < last_accepted.end`).
2. **Stabile Textersetzung (Reverse-Index-Replacement):**
   * Da Strategien die Textlänge verändern (z. B. `Redact` verkürzt, `Replace` verlängert), werden die konfliktfreien Fundstellen **absteigend nach `start`-Index** sortiert und von hinten nach vorne im String ersetzt. Alle davorliegenden Indizes bleiben dadurch unverändert gültig.

---

## 4. Schnittstellenvertrag (REST-API-Design)

Alle Endpunkte liegen unter dem versionierten Präfix `/api/v1` und kommunizieren in UTF-8-JSON (OpenAPI-Dokumentation automatisch unter `/docs`).

### 4.1 Übersicht der Endpunkte

| Methode | Pfad | Zweck | Zugehörige Use Cases / FA |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/v1/health` | Betriebs- und Docker-Healthcheck (`{"status": "ok"}`) | `NFA-05` |
| `POST` | `/api/v1/scan` | Analysiert Text ohne Veränderung; liefert Findings + Statistik | `UC-01`, `UC-04`, `FA-01`–`FA-04`, `FA-14`, `FA-15` |
| `POST` | `/api/v1/anonymize` | Analysiert und bereinigt Text mit Default- & Typ-Strategien | `UC-02`, `FA-08`–`FA-12`, `FA-17` |
| `POST` | `/api/v1/files/anonymize` | Nimmt `.txt`/`.log` per `multipart/form-data` entgegen und liefert bereinigten Inhalt | `UC-03`, `FA-16` |

### 4.2 Beispielvertrag: `POST /api/v1/scan`

**Request:**
```json
{
  "text": "Kontakt: max@example.de, Support: support@firma.de, IBAN: DE89370400440532013000",
  "allowlist": ["support@firma.de"],
  "min_confidence": 0.5
}
```

**Response (`200 OK`):**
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
*(Erlaubte Strategiewerte: `"mask"`, `"replace"`, `"hash"`, `"redact"`.)*

**Response (`200 OK`):**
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

### 4.4 Standardisierte Fehlerbehandlung (`NFA-04`)

| HTTP-Status | Fehlercode (`error_code`) | Auslöser (Use-Case-Exception) |
| :---: | :--- | :--- |
| **`400`** | `INVALID_STRATEGY` / `INVALID_FILE_TYPE` / `INVALID_ENCODING` | Unbekannter Strategiename, Upload einer Nicht-`.txt`/`.log`-Datei oder ungültige UTF-8-Datei. |
| **`413`** | `PAYLOAD_TOO_LARGE` / `TEXT_LIMIT_EXCEEDED` | Request-/Dateigröße > 1 MB oder Textlänge > 50.000 Zeichen (`NFA-01`). |
| **`422`** | `VALIDATION_ERROR` | Leerer/Whitespace-Text, fehlende Pflichtfelder oder ungültiges JSON-Schema (Pydantic). |

```json
{
  "error_code": "PAYLOAD_TOO_LARGE",
  "message": "Die Eingabe überschreitet das zulässige Limit von 50.000 Zeichen."
}
```

---

## 5. Sicherheitskonzept (Security by Design)

| Schutzbereich | Konkrete technische Maßnahme | Bezug |
| :--- | :--- | :--- |
| **Zero-Retention & Safe Logging** | Keine Datenbank, keine temporären Dateien auf der Festplatte (Uploads werden über `await file.read()` ausschließlich im RAM verarbeitet). Ein zentraler FastAPI-Exception-Handler fängt auch `422`-Fehler ab und verhindert, dass Pydantic-Fehlermeldungen oder Server-Logs den Eingabetext (`input`-Wert) ausgeben. Geloggt werden ausschließlich anonyme Metadaten (`status_code`, `total_findings`, `processing_time_ms`). | `NFA-08` |
| **DoS- & ReDoS-Schutz** | Zweistufige Abwehr: (1) ASGI-Middleware prüft `Content-Length` bzw. gelesene Bytes hart auf **max. 1 MB** (sofortiges HTTP `413`); (2) Eingabevalidierung begrenzt Texte auf **max. 50.000 Zeichen**. Alle Regex-Ausdrücke der Kern-Recognizer sind strikt linear aufgebaut (keine verschachtelten Quantifizierer wie `(a+)+`). Falls das Could-Have `E10` (Custom Regex) umgesetzt wird, ist der Einsatz von `google-re2` verpflichtend. | `NFA-01`, `NFA-03` |
| **Kryptografisches Hashing** | `HashStrategy` generiert pro Request einen neuen kryptografischen Zufalls-Salt (`secrets.token_bytes(16)`), berechnet `SHA-256(salt + value)` und gibt `#<erste 8 Hex-Zeichen>` zurück. Damit bleiben identische Werte innerhalb desselben Dokuments konsistent pseudonymisiert, sind aber über Requests hinweg nicht korrelierbar und gegen Rainbow-Tables geschützt. | `FA-10` |
| **Container-Hardening** | Das Docker-Image basiert auf `python:3.12-slim`, legt einen unprivilegierten Benutzer `appuser` an (`USER appuser`), enthält keine Entwicklungs-Tools oder Secrets und exponiert ausschließlich den Applikationsport (`8000`). | `NFA-05` |
| **XSS-Schutz im Web-UI** | Bei der Markierung von Fundstellen im Browser wird niemals unescaped Nutzereingabe über `innerHTML` eingefügt; Textknoten werden sicher über `document.createTextNode()` erzeugt. | `NFA-02` |

---

## 6. UX-, Ergonomie- & Barrierefreiheitskonzept (WCAG 2.1 AA)

### 6.1 Ergonomischer Nutzerfluss (Zweistufiges Arbeitsmodell)
Auf Basis des abgestimmten Wireframes folgt das Web-UI einem klaren, fehlerverzeihenden Zwei-Schritt-Flow (`FA-13`–`FA-16`):
1. **Eingabe & Konfiguration:** Großes, beschriftetes Textfeld für Rohdaten plus Button zum Hochladen von `.txt`/`.log`-Dateien sowie ein optionales Feld für die Allowlist (kommagetrennt).
2. **Schritt 1 – Scan & Transparenz:** Klick auf **„Text scannen“** markiert alle Treffer direkt in einer Vorschauansicht und füllt die seitliche **Trefferliste** inkl. **Audit-Summary** (z. B. *„3× E-Mail, 1× IBAN – 2,4 ms“*). Über ein Dropdown lässt sich die Liste nach *Typ*, *Häufigkeit* oder *Textreihenfolge* sortieren.
3. **Schritt 2 – Gezielte Bereinigung & Export:** Der Nutzer wählt eine Standardstrategie oder unterschiedliche Strategien je Datentyp (`FA-12`), klickt auf **„Bereinigen“** und kann das Ergebnis mit einem Klick in die Zwischenablage kopieren oder als `.txt`-Datei herunterladen.

### 6.2 Verbindliche WCAG-2.1-AA-Maßnahmen (`NFA-02`)
* **Keine reine Farbcodierung (Erfolgskriterium 1.4.1):** Jeder erkannte PII-Treffer erhält neben einer kontrastreichen Hintergrundfarbe immer ein lesbares Text-Badge (z. B. `[E-MAIL]`, `[IBAN]`, `[KK]`, `[IP]`).
* **Farbkontrast (1.4.3):** Alle Texte, Buttons und Badges erreichen ein Kontrastverhältnis von mindestens **4,5:1** (geprüft mit Browser-DevTools / Lighthouse).
* **Tastaturbedienbarkeit (2.1.1 & 2.4.7):** Alle interaktiven Elemente (Upload, Scan, Dropdowns, Strategie-Auswahl, Bereinigen, Download) sind vollständig per `Tab`/`Enter`/`Space` erreichbar und besitzen einen deutlich sichtbaren `:focus-visible`-Rahmen.
* **Screenreader-Unterstützung (4.1.3):** Semantische Landmarks (`<header>`, `<main>`, `<section>`), explizite `<label for="...">`-Verknüpfungen und ein `aria-live="polite"`-Statusbereich, der Scan-Ergebnisse und Fehlermeldungen automatisch vorliest.

---

## 7. Vorgehensmodell, Projektplan & Qualitätssicherung

### 7.1 Wahl & Begründung des Vorgehensmodells
Wir setzen ein **hybrides Vorgehensmodell** ein:
* **Makro-Ebene (Semesterrahmen):** Iterativ-inkrementelle Meilensteine entlang der Vorlesungs- und Abgabetermine (Anforderung → Entwurf → 3 Umsetzungs-Inkremente → Abnahme).
* **Mikro-Ebene (Teamalltag):** **Kanban** über ein GitHub-Project-Board (`Backlog` → `To Do` → `In Progress` → `Code Review` → `Done`) mit einem **WIP-Limit von 2 Tickets** in *In Progress*.
* **Begründung:** Für ein 3er-Team mit paralleler Semesterbelastung erzeugt klassisches Scrum unnötigen Meeting-Overhead, während ein reines Wasserfallmodell späte Überraschungen beim Frontend-Highlighting riskiert. Kanban maximiert Transparenz und Durchsatz, während das inkrementelle Vorgehen frühzeitig ein lauffähiges System liefert und bei Zeitdruck sauberes Streichen von Should-/Could-Haves erlaubt.

### 7.2 Inkrementeller Projekt- und Meilensteinplan

| Inkrement / Phase | Kerninhalte & Artefakte | Erfolgskriterium (Meilenstein) |
| :--- | :--- | :--- |
| **Phase 0: Spezifikation & Setup** | Anforderungsanalyse (`01`), Lösungskonzept (`02`), UML-Diagramme, GitHub-Repo + Kanban-Board + `AGENTS.md` | Abgestimmte Baseline auf `main`, CI-Grundgerüst aktiv. |
| **Inkrement 1: Core-Engine** | `BaseRecognizer`, `EmailRecognizer`, `IbanRecognizer` (Mod-97), `CreditCardRecognizer` (Luhn), `IpAddressRecognizer`, Strategien `S1`–`S4`, Allowlist, Konfliktauflösung (`FA-17`), Unit-Tests | Alle Core-Tests in `pytest` grün, > 90 % Coverage im Core. |
| **Inkrement 2: REST-API & Basis-UI** | `PrivacyGuardFacade`, FastAPI-Endpunkte (`/health`, `/scan`, `/anonymize`, `/files/anonymize`), 1-MB-/50k-Limits, Fehlercodes `400`/`413`/`422`, Basis-Web-UI (Scan & Bereinigen) | Durchstich Browser ↔ API lauffähig; API-Systemtests grün. |
| **Inkrement 3: UX, WCAG & Docker** | Sortierbare Trefferliste, Strategie pro Datentyp im UI, Datei-Upload/Download, WCAG-2.1-AA-Prüfung, `Dockerfile` (Non-Root) + `docker-compose.yml`, Performance-Test (< 100 ms) | 100 % der Must-Haves erfüllt, mind. 3 Tage Puffer vor Abgabe. |
| **Optional (Should-Haves)** | Telefonnummern (`FA-05`), Steuer-ID (`FA-06`), Konfidenz-Regler (`FA-18`), JSON-/CSV-Export (`FA-19`) | Nur bei grünem Inkrement 3 und freiem Zeitpuffer. |

### 7.3 Versionsverwaltung, CI/CD & Teststrategie
* **Git-Workflow:** Geschützter `main`-Branch, Entwicklung ausschließlich auf kurzen Feature-Branches (`feat/...`, `fix/...`, `docs/...`), **100 % Pull-Request-Review-Quote** (mind. 1 anderes Teammitglied prüft vor Merge).
* **Docs-as-Code-Regel (Definition of Done):** Ändert ein PR eine Schnittstelle, ein Muster oder Startbefehle, wird die Doku im selben PR aktualisiert.
* **Teststufen (V-Modell) & CI-Pipeline (GitHub Actions):** Bei jedem Push/PR laufen automatisch `ruff` (Linting) und `pytest --cov=app` (Ziel: **> 90 % Coverage**):
  1. *Komponententests:* Jeder Recognizer (inkl. falscher Mod-97-/Luhn-Prüfziffern als Negativtests), jede Strategie, Konfliktauflösung und Allowlist.
  2. *Systemtests:* FastAPI `TestClient` für alle Endpunkte, HTTP-Ausnahmen (`400`, `413`, `422`), Zero-Retention-Log-Prüfung und Performance-Test (`< 100 ms` bei 10.000 Zeichen).
  3. *Abnahmetest:* Manuelle Checkliste gegen alle Must-Haves inkl. Tastatur-Navigation und Kontrastprüfung im Browser.

---

## 8. Kosten-, Auslieferungs- & End-of-Life-Planung (EoL)

### 8.1 Kostenkalkulation (Entwicklung & Betrieb)
* **Direkte Projektkosten (Semesterprojekt):** **0 €** durch ausschließliche Nutzung von Open-Source-Software (Python, FastAPI, Docker, GitHub Free).
* **Personenaufwand (Kalkulationsbasis):** 3 Teammitglieder × ca. 4–5 h/Woche über ca. 6 aktive Projektwochen ≈ **75–90 Personenstunden** gesamt (verteilt auf ca. 25 % Spezifikation/Doku/UML, 50 % Implementierung Backend & UI, 25 % Testing/CI/Docker). Bei einem fiktiven internen Stundensatz von 60 €/h entspräche dies kalkulatorischen Entwicklungskosten von ca. **4.500 – 5.400 €**.
* **Hypothetische Betriebskosten (Produktivbetrieb):** Durch das zustandslose Design ohne Datenbank und ohne GPU-/ML-Bedarf genügt eine kleine Container-Instanz (0,5 vCPU, 512 MB RAM, z. B. Cloud Run / Hetzner / Azure Container Apps) für ca. **5–10 € / Monat**.

### 8.2 Auslieferungskonzept (Deployment)
* Auslieferung erfolgt als schlankes Docker-Image (`Dockerfile` + `docker-compose.yml`).
* Start auf jedem Zielsystem mit Docker in einem Befehl:
  ```bash
  docker compose up --build
  ```
* Anschließend ist das Web-UI unter `http://localhost:8000` und die interaktive OpenAPI-Doku unter `http://localhost:8000/docs` erreichbar.

### 8.3 End-of-Life-Planung (EoL)
Auch für einen leichtgewichtigen Dienst wird ein geordneter Lebenszyklus bis zur Stilllegung definiert:
1. **API-Versionierung & Deprecation:** Alle Endpunkte liegen unter `/api/v1/`. Bei einer Ablösung werden mindestens 90 Tage vor Abschaltung HTTP-`Deprecation`- und `Sunset`-Header ausgespielt und Nutzer im Web-UI per Banner informiert.
2. **Sichere Abschaltung (Fail-Closed):** Nach Ablauf der Frist wird der Container gestoppt und der Port geschlossen, sodass keine ungeschützten Anfragen mehr angenommen werden.
3. **Datenlöschung:** Aufgrund der strikten **Zero-Retention-Architektur** (`NFA-08`) existieren weder Datenbanken noch persistierte Nutzereingaben, die migriert oder gelöscht werden müssten. Abschließend werden lediglich das Container-Image und etwaige Infrastruktur-Metadaten-Logs regulär rotiert bzw. entfernt.
