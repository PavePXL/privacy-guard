# PrivacyGuard – Initiale Kanban-Tickets (Copy-Paste für GitHub Issues)

**Board-Spalten:** `Backlog` → `To Do` → `In Progress` *(WIP-Limit: 2)* → `Code Review` → `Done`

---

## Phase 0: Setup & CI/CD
* **[SETUP-01] Projektgerüst, `requirements.txt` & GitHub Actions CI anlegen**
  * Ordnerstruktur (`app/`, `tests/`), `requirements.txt` (`fastapi`, `uvicorn`, `pydantic`, `python-multipart`, `pytest`, `pytest-cov`, `httpx`, `ruff`) und `.github/workflows/ci.yml` (Lint + Pytest Coverage).
  * *DoD:* CI-Workflow läuft auf einem Test-PR grün durch.

## Inkrement 1: Core-Engine (Detection & Anonymization)
* **[CORE-01] Domänenmodelle (`EntityType`, `Finding`, `AuditSummary`) & `InputValidator`**
  * Implementierung von `app/core/models.py` und `app/core/validator.py` (50.000-Zeichen-Limit, Leerer-Text-Check, Allowlist-Validierung) inkl. Unit-Tests.
* **[CORE-02] `BaseRecognizer`, `RecognizerRegistry` & `EmailRecognizer` / `IpAddressRecognizer`**
  * Abstrakte Basisklasse, Registry und lineare Regex-Recognizer für `FA-01` (E-Mail) und `FA-04` (IPv4/IPv6) inkl. Positiv-/Negativtests.
* **[CORE-03] `IbanRecognizer` (Mod-97) & `CreditCardRecognizer` (Luhn)**
  * Implementierung von `FA-02` und `FA-03` mit mathematischer Prüfziffernvalidierung und Negativtests gegen False Positives.
* **[CORE-04] `ConflictResolver` (Allowlist, Konfidenz & Überlappungen)**
  * Umsetzung von `FA-15`, `FA-17` (längster Treffer → höhere Konfidenz → Typ-Priorität) und `FA-18` inkl. Edge-Case-Tests.
* **[CORE-05] Strategy Pattern (`AnonymizationStrategy`, `Mask`, `Replace`, `Hash`, `Redact`) + `StrategyFactory` & `AnonymizerEngine`**
  * Implementierung von `FA-08` bis `FA-12` (inkl. Ephemeral Salt pro Request bei `HashStrategy` und Reverse-Index-Replacement) + Unit-Tests.
* **[CORE-06] `PrivacyGuardFacade` & `AuditBuilder`**
  * Zusammensetzen der gesamten Pipeline hinter `scan()` und `anonymize()` inkl. Laufzeitmessung in ms und Unit-Tests (> 90 % Coverage im Core).

## Inkrement 2: REST-API & Basis-Web-UI
* **[API-01] FastAPI-App, Pydantic-Schemas & zentrale Fehlerbehandlung (`400`/`413`/`422`)**
  * Endpunkte `/api/v1/health`, `/api/v1/scan`, `/api/v1/anonymize` + 1-MB-Payload-Middleware + Safe-Logging-Handler (Zero-Retention: kein Loggen von Nutzereingaben).
* **[API-02] Datei-Upload-Endpunkt (`POST /api/v1/files/anonymize`) & Systemtests**
  * Verarbeitung von `.txt`/`.log` (UTF-8) ausschließlich im RAM + Integrationstests mit `TestClient` (inkl. Performance-Test `< 100 ms` für 10.000 Zeichen).
* **[UI-01] Basis-Web-Frontend (Scan & Bereinigen)**
  * `app/static/index.html`, `styles.css`, `app.js`: Textfeld, „Scannen“-Button, Vorschau mit sicherem DOM-Highlighting (`createTextNode`) und „Bereinigen“-Button.

## Inkrement 3: UX-Feinschliff, WCAG 2.1 AA & Docker
* **[UI-02] Trefferliste (Sortierung), Strategie pro Datentyp, Allowlist & Datei-Upload/-Download**
  * Umsetzung von `FA-12`, `FA-14`, `FA-15`, `FA-16` im Web-UI (Dropdown-Sortierung nach Typ/Häufigkeit/Reihenfolge, Download als `.txt`).
* **[UX-01] Barrierefreiheits-Audit (WCAG 2.1 AA)**
  * Kontrastprüfung (>= 4,5:1), Text-Badges zusätzlich zu Farben, Tastatur-Navigation (`:focus-visible`) und `aria-live="polite"`-Statusmeldungen prüfen & dokumentieren.
* **[OPS-01] Docker-Setup (Non-Root) & Abnahmetest**
  * `Dockerfile` (`python:3.12-slim`, `USER appuser`), `docker-compose.yml`, finaler Durchlauf aller Must-Haves + Coverage-Nachweis (> 90 %).

## Optional (Should-Haves – nur nach grünem Inkrement 3)
* **[OPT-01] `PhoneRecognizer` (`FA-05`) & `TaxIdRecognizer` (`FA-06`)**
* **[OPT-02] Konfidenz-Regler (`FA-18`) & JSON-/CSV-Export (`FA-19`)**
