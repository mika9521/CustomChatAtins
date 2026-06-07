# AI Female Enterprise Assistant

Asystentka AI napisana w Pythonie z wykorzystaniem FastAPI, integrująca wiele systemów biznesowych w jednym punkcie dostępu.

## Opis projektu

Projekt został przygotowany jako zadanie laboratoryjne z zakresu integracji systemów przedsiębiorstwa oraz budowy inteligentnych asystentów AI.

Bot przyjmuje pytania użytkownika poprzez API HTTP, analizuje treść zapytania, wybiera odpowiednie źródła danych, pobiera informacje z wielu systemów biznesowych, agreguje wyniki i zwraca odpowiedź w naturalnym, żeńskim stylu komunikacji.

Przykładowe obsługiwane systemy:

* Jira
* ServiceNow
* SharePoint Online
* OneDrive
* Microsoft Dynamics 365
* SAP

---

## Funkcjonalności

* REST API oparte na FastAPI
* Routing źródeł na podstawie słów kluczowych
* Integracja wielu systemów biznesowych
* Agregacja wyników z różnych źródeł
* Personalizacja odpowiedzi w formie asystentki AI
* Konfiguracja przez plik `.env`
* Obsługa błędów konektorów
* Testy jednostkowe

---

## Architektura

Projekt został podzielony na warstwy:

```text
API Layer
    ↓
Bot Service
    ↓
Knowledge Router
    ↓
Connectors
    ↓
Aggregator
    ↓
Persona Service
```

### Przepływ danych

1. Użytkownik wysyła pytanie do endpointu `/chat`
2. Router analizuje pytanie
3. Wybierane są odpowiednie konektory
4. Konektory pobierają dane z systemów
5. Agregator scala wyniki
6. Persona Service generuje odpowiedź w stylu asystentki
7. API zwraca gotowy JSON

---

## Struktura projektu

```text
ai-female-bot/
│
├── app/
│   ├── main.py
│   ├── settings.py
│   ├── models.py
│   ├── bot_service.py
│   │
│   ├── connectors/
│   │   ├── base.py
│   │   ├── jira_connector.py
│   │   ├── servicenow_connector.py
│   │   ├── sharepoint_connector.py
│   │   ├── onedrive_connector.py
│   │   ├── dynamics_connector.py
│   │   └── sap_connector.py
│   │
│   ├── services/
│   │   ├── knowledge_router.py
│   │   ├── aggregator.py
│   │   └── persona_service.py
│   │
│   └── utils/
│       └── keywords.py
│
├── tests/
│   └── test_chat.py
│
├── .env
├── requirements.txt
└── README.md
```

---

## Wymagania

* Python 3.11+
* FastAPI
* Uvicorn
* Requests
* HTTPX
* Pydantic
* python-dotenv

---

## Instalacja

### 1. Klonowanie repozytorium

```bash
git clone https://github.com/your-account/ai-female-bot.git
cd ai-female-bot
```

### 2. Utworzenie środowiska

Windows:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

Linux/macOS:

```bash
python -m venv .venv
source .venv/bin/activate
```

### 3. Instalacja zależności

```bash
pip install -r requirements.txt
```

---

## Konfiguracja

Utwórz plik `.env`:

```env
APP_NAME=Female Enterprise Assistant
BOT_NAME=Alicja

JIRA_BASE_URL=
JIRA_EMAIL=
JIRA_API_TOKEN=

SERVICENOW_BASE_URL=
SERVICENOW_USER=
SERVICENOW_PASSWORD=

MS_TENANT_ID=
MS_CLIENT_ID=
MS_CLIENT_SECRET=

SHAREPOINT_SITE_ID=
ONEDRIVE_DRIVE_ID=

DYNAMICS_BASE_URL=
DYNAMICS_TOKEN=

SAP_BASE_URL=
SAP_API_KEY=
```

---

## Uruchomienie

```bash
uvicorn app.main:app --reload
```

Po uruchomieniu:

Swagger:

```text
http://127.0.0.1:8000/docs
```

Health Check:

```text
http://127.0.0.1:8000/health
```

---

## Endpoint API

### POST /chat

Przykładowe zapytanie:

```json
{
  "user_id": "student01",
  "question": "Pokaż status zgłoszenia INC1024 i powiązane zadania z Jira oraz dokumentację na SharePoint"
}
```

Przykładowa odpowiedź:

```json
{
  "bot_name": "Alicja",
  "style": "female_assistant",
  "answer": "Znalazłam zgłoszenie INC1024 w ServiceNow. Powiązane zadanie w Jira ma status In Progress. Na SharePoint znalazłam dokumentację wdrożeniową.",
  "sources": [
    "ServiceNow",
    "Jira",
    "SharePoint Online"
  ],
  "details": {}
}
```

---

## Obsługiwane konektory

| System                 | Status |
| ---------------------- | ------ |
| Jira                   | ✅      |
| ServiceNow             | ✅      |
| SharePoint Online      | ✅      |
| OneDrive               | ✅      |
| Microsoft Dynamics 365 | ✅      |
| SAP                    | ✅      |

---

## Testy

Uruchomienie testów:

```bash
pytest
```

Przykładowy wynik:

```bash
==================
2 passed
==================
```

---

## Możliwe rozszerzenia

* Azure OpenAI
* RAG dla dokumentów SharePoint
* OAuth2 / Microsoft Entra ID
* Docker
* GitHub Actions
* OpenTelemetry
* Cache odpowiedzi
* Circuit Breaker
* Retry Policy

---

## Autor

Projekt wykonany w ramach laboratorium:

**Budowa asystentki AI w Pythonie z integracją do systemów biznesowych i baz wiedzy**

Technologie:
Python • FastAPI • REST API • Jira • ServiceNow • SharePoint • Dynamics 365 • SAP
