#  Backend Developer Technical Assessment

##  Overview

This project implements a **data pipeline system** using:

* **Flask** → Mock data provider
* **FastAPI** → Data ingestion + API service
* **PostgreSQL** → Data storage
* **Docker Compose** → Service orchestration

---

## Architecture

Flask (Mock API) → FastAPI (Ingestion) → PostgreSQL → API Response

---

## Tech Stack

* Python 3.10
* Flask
* FastAPI
* SQLAlchemy
* PostgreSQL
* Docker & Docker Compose

---

## Project Structure

```
project-root/
├── docker-compose.yml
├── mock-server/
│   ├── app.py
│   ├── data/customers.json
│   ├── Dockerfile
│   └── requirements.txt
└── pipeline-service/
    ├── main.py
    ├── database.py
    ├── models/customer.py
    ├── services/ingestion.py
    ├── Dockerfile
    └── requirements.txt
```

---

##  Getting Started

### 1. Start all services

```bash
docker compose up -d --build
```

---

### 2. Ingest data

```bash
curl -X POST http://localhost:8000/api/ingest
```

---

### 3. Fetch customers

```bash
curl "http://localhost:8000/api/customers?page=1&limit=5"
```

---

### 4. Fetch single customer

```bash
curl http://localhost:8000/api/customers/1
```

---

## API Endpoints

### POST /api/ingest

* Fetches data from Flask API
* Handles pagination
* Performs UPSERT into PostgreSQL

#### Response:

```json
{
  "status": "success",
  "records_processed": 20
}
```

---

### GET /api/customers

* Returns paginated customers from DB

#### Query Params:

* page (default: 1)
* limit (default: 10)

---

### GET /api/customers/{id}

* Returns single customer
* Returns 404 if not found

---

## Data Pipeline Flow

1. Flask serves customer data from JSON
2. FastAPI fetches data using pagination
3. Data is inserted/updated in PostgreSQL
4. APIs serve data from DB

---

## Important Notes

* Database is **rebuildable via ingestion**
* Run ingestion after fresh start:

```bash
curl -X POST http://localhost:8000/api/ingest
```

---

##  Design Decisions

* Implemented **pagination loop** for ingestion
* Used **UPSERT logic** to avoid duplicates
* Used **Docker networking (service names)** for communication
* Added **retry logic for DB connection readiness**

---

##  Evaluation Coverage

✔ Flask Mock Server
✔ FastAPI Ingestion
✔ Pagination Handling
✔ Upsert Logic
✔ PostgreSQL Integration
✔ Docker Compose Setup

---

## Postman Collection
{
  "info": { "name": "Backend Data Pipeline" },
  "item": [
    {
      "name": "Ingest",
      "request": {
        "method": "POST",
        "url": "http://localhost:8000/api/ingest"
      }
    },
    {
      "name": "Get Customers",
      "request": {
        "method": "GET",
        "url": "http://localhost:8000/api/customers?page=1&limit=5"
      }
    },
    {
      "name": "Get Customer",
      "request": {
        "method": "GET",
        "url": "http://localhost:8000/api/customers/1"
      }
    }
  ]
}


## 👨Author

Aamir Khan
email: aamirmajeedkhan570@gmail.com
