# AGENTS.md – Workspace-Regeln für PrivacyGuard

Diese Datei definiert verbindliche Architektur-, Sicherheits-, Stil- und Workflow-Regeln für Entwickler und KI-Coding-Assistenten (z. B. Google Antigravity) im Repository `privacy-guard`.

## 1. Single Source of Truth (Dokumentation zuerst lesen)
Vor jeder Implementierung müssen die Spezifikationen als verbindliche Referenz beachtet werden:
- **Anforderungen & Use Cases:** `docs/01_anforderungsanalyse.md`
- **Architektur, API-Vertrag & Security:** `docs/02_loesungskonzept.md`
- **UML-Modelle:** `docs/uml/use_cases.puml`, `docs/uml/class_diagram.puml`, `docs/uml/sequence_diagram.puml`, `docs/uml/activity_conflict_resolution.puml`

Bei Widersprüchen zwischen Ideen im Chat und diesen Dokumenten gelten die Dokumente – oder die Dokumente werden im selben Pull Request mitaktualisiert (**Docs-as-Code**).

## 2. Verbindlicher Tech-Stack
- **Backend:** Python 3.12+, FastAPI, Pydantic v2, Uvicorn
- **Frontend:** Reines HTML5, CSS3, Vanilla JavaScript (ausgeliefert über FastAPI `/static`) – **kein** React, Vue, Angular, npm oder Build-Bundler.
- **Testing & Linting:** `pytest`, `pytest-cov`, `httpx` (FastAPI `TestClient`), `ruff`
- **Deployment:** `Dockerfile` (`python:3.12-slim`, Non-Root `appuser`) + `docker-compose.yml`
- **Explizit verboten (Won't-Haves v1.0):** Keine Datenbank (kein SQLite/Postgres/Redis), keine ML-/NLP-Modelle (kein spaCy/Transformers/PyTorch), kein OCR, kein Benutzer-Login.

## 3. Sprachkonvention (NFA-06)
- **Quellcode, Klassen, Variablen, Kommentare, Docstrings, API-JSON-Felder, Tests:** strikt **Englisch**.
- **Web-UI-Texte, Fehlermeldungen für Nutzer, Projektdokumentation (`docs/`):** strikt **Deutsch**.

## 4. Architektur- & Design-Pattern-Pflicht
- **Schichten einhalten:** `app/api/` ruft ausschließlich `PrivacyGuardFacade` (`app/core/facade.py`) auf – niemals direkt Recognizer oder Strategien.
- **Strategy Pattern (GoF):** Alle Bereinigungsarten erben von `AnonymizationStrategy` (`MaskStrategy`, `ReplaceStrategy`, `HashStrategy`, `RedactStrategy`). Keine großen `if/elif`-Ketten für Bereinigungslogik in der Engine.
- **Registry Pattern:** Alle Erkennungsmodule erben von `BaseRecognizer` (`EmailRecognizer`, `IbanRecognizer`, `CreditCardRecognizer`, `IpAddressRecognizer`) und werden in `RecognizerRegistry` registriert.
- **Prüfziffern-Pflicht:** `IbanRecognizer` **muss** eine echte Mod-97-Prüfung (ISO 7064) ausführen; `CreditCardRecognizer` **muss** den Luhn-Algorithmus (Mod-10) prüfen.
- **Kein Singleton:** Abhängigkeiten werden sauber per Konstruktor-Injektion / FastAPI `Depends(...)` übergeben, damit Tests isoliert bleiben.
- **Reverse-Index-Replacement:** Ersetzungen im Text erfolgen immer von hinten nach vorne (absteigend nach `start`), damit Zeichenindizes stabil bleiben.

## 5. Sicherheits-Invarianten (Security by Design – niemals brechen!)
1. **Zero-Retention (`NFA-08`):**
   - Niemals Eingabetexte, hochgeladene Dateien oder erkannte PII-Klartexte auf Festplatte speichern.
   - Niemals Eingabetexte oder PII-Werte in Server-Logs, Debug-Prints oder Fehler-Responses (`422` Pydantic `input`-Felder!) ausgeben.
   - Uploads nur im RAM verarbeiten (`await file.read()`).
2. **DoS- & ReDoS-Schutz (`NFA-01`):**
   - Hartes HTTP-Payload-/Upload-Limit: **1 MB** → sofort HTTP `413 Payload Too Large`.
   - Hartes Textlimit in der Pipeline: **50.000 Zeichen** → HTTP `413 Payload Too Large`.
   - Alle Regex-Muster müssen linear sein (keine verschachtelten Quantifizierer / kein Catastrophic Backtracking).
3. **Hashing (`FA-10`):** `HashStrategy` nutzt pro Request einen frisch erzeugten Zufalls-Salt (`secrets.token_bytes(16)`) + SHA-256 (gekürzt auf `#<8 Hex-Zeichen>`).
4. **XSS-Schutz im Frontend:** Niemals Nutzereingaben unescaped in `innerHTML` schreiben – immer `document.createTextNode()` verwenden.
5. **Barrierefreiheit (`NFA-02` – WCAG 2.1 AA):**
   - Kontrast >= 4,5:1, sichtbarer Tastaturfokus (`:focus-visible`), `aria-live="polite"` für Statusmeldungen.
   - PII-Treffer immer mit Farbe **und** sichtbarem Text-Badge markieren (z. B. `[E-MAIL]`, `[IBAN]`).

## 6. Ziel-Ordnerstruktur
```text
privacy-guard/
├── AGENTS.md
├── README.md
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
├── .github/workflows/ci.yml
├── docs/
│   ├── 01_anforderungsanalyse.md
│   ├── 02_loesungskonzept.md
│   ├── assets/
│   │   └── wireframe_ui.svg
│   └── uml/
│       ├── architecture_overview.puml (.svg)
│       ├── use_cases.puml (.svg)
│       ├── class_diagram.puml (.svg)
│       ├── sequence_diagram.puml (.svg)
│       └── activity_conflict_resolution.puml (.svg)
├── app/
│   ├── main.py
│   ├── api/
│   │   ├── routes.py
│   │   ├── schemas.py
│   │   └── exceptions.py
│   ├── core/
│   │   ├── models.py
│   │   ├── facade.py
│   │   ├── validator.py
│   │   ├── conflict_resolver.py
│   │   ├── audit.py
│   │   ├── recognizers/
│   │   │   ├── base.py
│   │   │   ├── registry.py
│   │   │   ├── email.py
│   │   │   ├── iban.py
│   │   │   ├── credit_card.py
│   │   │   └── ip_address.py
│   │   └── anonymizers/
│   │       ├── base.py
│   │       ├── factory.py
│   │       ├── engine.py
│   │       ├── mask.py
│   │       ├── replace.py
│   │       ├── hash.py
│   │       └── redact.py
│   └── static/
│       ├── index.html
│       ├── styles.css
│       └── app.js
└── tests/
    ├── unit/
    └── integration/
```

## 7. Arbeitsweise, Tests & Definition of Done
- **Kleine Scheiben:** Immer nur ein Ticket/Feature pro Branch (`feat/...`, `fix/...`, `docs/...`) umsetzen; niemals direkt auf `main` pushen.
- **Testpflicht:** Jede neue Klasse benötigt Positiv-, Negativ- (z. B. falsche Mod-97-/Luhn-Prüfziffer) und Grenzfalltests. Ziel: **> 90 % Coverage** (`pytest --cov=app`).
- **Linting:** Vor jedem Commit muss `ruff check .` ohne Fehler durchlaufen.
