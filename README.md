# PrivacyGuard

**Modularer PII-Detection & Anonymization Service** (Semesterprojekt Software Engineering I - SWE 1.1, WS 2026)

PrivacyGuard ist ein leichtgewichtiger, zustandsloser (**Zero-Retention**) REST- und Web-Dienst zur deterministischen Erkennung und flexiblen Bereinigung personenbezogener Daten (**PII**) in unstrukturierten Text- und Logdaten - ohne schwergewichtige ML-Abhängigkeiten und ohne Datenspeicherung.

---

## Kernfunktionen (v1.0)

* **Deterministische PII-Erkennung:**
  * **E-Mail-Adressen** (Regex)
  * **IBAN** (Regex + mathematische **Mod-97**-Prüfziffer nach ISO 7064)
  * **Kreditkartennummern** (Regex + **Luhn**-Prüfsumme)
  * **IP-Adressen** (IPv4 & IPv6)
* **Flexible Bereinigungsstrategien (Strategy Pattern):**
  * `mask` (vollständige/teilweise Schwärzung, z. B. `DE89 *** 1234`)
  * `replace` (Typ-Tags, z. B. `<EMAIL>`, `<IBAN>`)
  * `hash` (Einweg-Pseudonymisierung via Salted SHA-256 mit Ephemeral Salt pro Request)
  * `redact` (vollständiges Löschen)
  * **Strategie pro Datentyp** frei kombinierbar (z. B. E-Mails hashen, IBANs schwärzen)
* **Barrierefreies Web-UI (WCAG 2.1 AA):**
  * Zweistufiger Flow (*Live-Scan mit Vorschau* → *Bereinigen*)
  * Sortierbare Trefferliste & Audit-Statistik
  * Allowlist / Whitelist sowie Upload & Download für `.txt`- und `.log`-Dateien
* **Security by Design:**
  * Strikte **Zero-Retention** (keine Datenbank, kein Rohdaten-Logging)
  * DoS-/ReDoS-Schutz (max. **1 MB** Payload, max. **50.000 Zeichen**, lineare Regex)
  * Ausführung im **Non-Root-Docker-Container**

---

## Projektdokumentation (Docs-as-Code)

* **Anforderungsanalyse und Use Cases:** [`docs/01_anforderungsanalyse.md`](docs/01_anforderungsanalyse.md)
* **Lösungskonzept und Architektur:** [`docs/02_loesungskonzept.md`](docs/02_loesungskonzept.md)
* **UI-Wireframe (SVG):** [`docs/assets/wireframe_ui.svg`](docs/assets/wireframe_ui.svg)
* **UML- und Architekturdiagramme (PlantUML + SVG-Exporte):**
  * Architekturübersicht (Schichten und Pipeline): [`docs/uml/architecture_overview.puml`](docs/uml/architecture_overview.puml) / [SVG](docs/uml/architecture_overview.svg)
  * Use-Case-Diagramm: [`docs/uml/use_cases.puml`](docs/uml/use_cases.puml) / [SVG](docs/uml/use_cases.svg)
  * Klassendiagramm (GoF-Rollen): [`docs/uml/class_diagram.puml`](docs/uml/class_diagram.puml) / [SVG](docs/uml/class_diagram.svg)
  * Sequenzdiagramm (`POST /api/v1/anonymize`): [`docs/uml/sequence_diagram.puml`](docs/uml/sequence_diagram.puml) / [SVG](docs/uml/sequence_diagram.svg)
  * Aktivitätsdiagramm (Konfliktauflösung): [`docs/uml/activity_conflict_resolution.puml`](docs/uml/activity_conflict_resolution.puml) / [SVG](docs/uml/activity_conflict_resolution.svg)
* **Workspace- und KI-Leitplanken:** [`AGENTS.md`](AGENTS.md)

---

## Schnellstart

### Option 1: Docker (empfohlen)
```bash
docker compose up --build
```
Danach erreichbar unter:
* **Web-UI:** `http://localhost:8000`
* **Interaktive API-Doku (Swagger / OpenAPI):** `http://localhost:8000/docs`

### Option 2: Lokal mit Python (3.12+)
```bash
python -m venv .venv
# Windows (PowerShell): .\.venv\Scripts\Activate.ps1
# macOS / Linux:        source .venv/bin/activate

pip install -r requirements.txt
uvicorn app.main:app --reload
```

### Tests & Linting ausführen
```bash
ruff check .
pytest --cov=app --cov-report=term-missing
```

---

## REST-API-Überblick

| Methode | Endpunkt | Beschreibung |
| :--- | :--- | :--- |
| `GET` | `/api/v1/health` | Healthcheck (`{"status": "ok"}`) |
| `POST` | `/api/v1/scan` | Analysiert Text und liefert Fundstellen + Audit-Statistik |
| `POST` | `/api/v1/anonymize` | Bereinigt Text mit Standard- und/oder Typ-Strategien |
| `POST` | `/api/v1/files/anonymize` | Bereinigt hochgeladene `.txt`- / `.log`-Dateien (UTF-8) |

---

## Team & Lizenz

* **Team:** Johannes, Adam, Gina
* **Lizenz:** MIT License

## Einsatz von KI-Werkzeugen

Bei der Erstellung der Dokumentation und der Entwicklung dieses Projekts werden auf Basis unserer eigenen fachlichen Vorarbeiten unterstützend KI-Modelle (v. a. Gemini 4 Neon) eingesetzt, insbesondere für Strukturierung, Textentwürfe, PlantUML-Diagramme, Boilerplate-Code, Tests und Review-Checks. \
Die Werkzeuge dienen dabei ausschließlich als Assistenz mit Vorschlagscharakter; alle fachlichen Entscheidungen zu Scope, Architektur und Sicherheit werden im Team getroffen. \
Sämtliche KI-gestützten Inhalte werden vor der Übernahme vollständig im Team geprüft, angepasst und über automatisierte Tests sowie Pull-Request-Reviews abgesichert. \
Gemäß DSGVO werden in Prompts ausschließlich synthetische Beispieldaten und keinerlei echte personenbezogene oder vertrauliche Daten verwendet.\
