# Secure Patient Records Workflow

**Assignment 2 — Advanced Cloud Technologies | MCA, LEAD College Palakkad**

An end-to-end secure healthcare microservice architecture demonstrating Identity and Access Management (Keycloak RBAC), TLS encryption in transit, AES-256 encryption at rest, and Jenkins CI/CD, fully containerized using Docker Compose.

---

## Table of Contents

1. [System Architecture](#system-architecture)
2. [Technology Stack](#technology-stack)
3. [Security Implementation](#security-implementation)
4. [Getting Started](#getting-started)
5. [API Documentation](#api-documentation)
6. [Continuous Integration & Deployment](#continuous-integration--deployment)
7. [Repository Structure](#repository-structure)
8. [Author](#author)

---

## System Architecture

This project implements a production-grade secure patient records management system that reflects real-world DevOps and healthcare application security practices.

### Infrastructure Layout

```text
+------------------------------------------------------------------+
|                    Docker Compose Network                        |
|                                                                  |
|  +--------------+    +-----------------+    +---------------+    |
|  |   Keycloak   |    |    Flask API    |    |     MySQL     |    |
|  |  port: 8080  |<-->|   port: 8443    |<-->|  port: 3306   |    |
|  |  IAM + RBAC  |    |   HTTPS / TLS   |    | AES-256 Data  |    |
|  +--------------+    +-----------------+    +---------------+    |
|                                                                  |
|  +--------------+                                                |
|  |   Jenkins    |                                                |
|  |  port: 8081  |                                                |
|  |   CI / CD    |                                                |
|  +--------------+                                                |
+------------------------------------------------------------------+
```

### Request Lifecycle

1. **Client Request** — HTTPS request sent to `https://localhost:8443/patient`.
2. **Authentication** — Flask API validates the JWT token via Keycloak JWKS.
3. **Authorization** — System verifies role-based access (`viewer` vs. `editor`).
4. **Data Processing**
   - **Editor:** Payload is AES-256 encrypted and stored as ciphertext in MySQL.
   - **Viewer (GET):** Ciphertext is retrieved, decrypted, and returned to the client.

---

## Technology Stack

| Component | Technology | Version |
|---|---|---|
| API Framework | Flask | 3.1.0 |
| Database | MySQL | 8.0 |
| ORM | Flask-SQLAlchemy + PyMySQL | 3.1.1 / 1.1.1 |
| IAM | Keycloak | 24.0.1 |
| Encryption | cryptography (AES-256-CFB) | 44.0.2 |
| JWT Validation | python-jose | 3.3.0 |
| CI/CD | Jenkins LTS | 2.541.3 |
| Containerization | Docker + Docker Compose | 29.x / v5.x |
| Testing | pytest + pytest-flask | 8.3.5 / 1.3.0 |
| TLS | OpenSSL (self-signed cert) | Built-in |
| Base Image | python:3.12-slim | N/A |

---

## Security Implementation

### 1. Identity & Access Management (Keycloak RBAC)

Access is strictly controlled via Role-Based Access Control.

- **Editor Role** (`lab_editor` / `editor123`): Permitted to create (`POST`) and view (`GET`) records.
- **Viewer Role** (`lab_viewer` / `viewer123`): Restricted to viewing (`GET`) records only. Unauthorized `POST` attempts return `403 Forbidden`.

### 2. Encryption in Transit (TLS)

The API strictly operates on HTTPS port `8443` utilizing a self-signed TLS certificate generated via OpenSSL during the build process.

### 3. Encryption at Rest (AES-256)

All sensitive patient data is encrypted prior to database insertion. Direct database queries will only return unreadable AES-256-CFB ciphertext.

---

## Getting Started

### Prerequisites

| Tool | Minimum Version | Notes |
|---|---|---|
| Docker Desktop | 20.0+ | Must be running prior to execution |
| Docker Compose | v2.0+ | — |
| Git | Any | Required for cloning |
| Postman | Any | Disable SSL verification in settings |

### Installation & Execution

**1. Clone the repository**

```bash
git clone https://github.com/createwithathuldas/secure_patient_records_workflow.git
cd secure_patient_records_workflow
```

**2. Initialize the environment**

```bash
docker-compose up --build
```

> Initial execution may take 5–10 minutes to pull necessary images.

**3. Verify services**

Open a separate terminal and run `docker ps` to confirm the four core containers (API, Keycloak, MySQL, Jenkins) are active.

| Container | URL |
|---|---|
| Flask API | https://localhost:8443 |
| Keycloak | http://localhost:8080 |
| Jenkins | http://localhost:8081 |
| MySQL | port 3306 |

**4. Teardown**

```bash
docker-compose down

# To also clear database volumes:
docker-compose down -v
```

---

## API Documentation

### Endpoints Overview

| Method | Endpoint | Authentication | Required Role | Description |
|---|---|---|---|---|
| `GET` | `/health` | None | N/A | Public system health check |
| `POST` | `/patient` | JWT | `editor` | Create a new encrypted patient record |
| `GET` | `/patient/<id>` | JWT | `viewer` or `editor` | Retrieve a specific decrypted patient record |
| `GET` | `/patients` | JWT | `viewer` or `editor` | Retrieve all decrypted patient records |

### Requesting Access Tokens

To interact with protected endpoints, request a JWT from Keycloak:

```http
POST http://localhost:8080/realms/patient-realm/protocol/openid-connect/token
Content-Type: application/x-www-form-urlencoded

grant_type=password&client_id=patient-client&client_secret=patient-client-secret&username=lab_editor&password=editor123
```

Attach the resulting `access_token` as a `Bearer` token in the `Authorization` header of subsequent API requests.

### Example: Create a Patient Record

```http
POST https://localhost:8443/patient
Authorization: Bearer <access_token>
Content-Type: application/json

{
  "name": "John Doe",
  "age": "35",
  "diagnosis": "Hypertension"
}
```

---

## Continuous Integration & Deployment

The automated Jenkins pipeline at `http://localhost:8081` consists of 6 distinct stages:

| Stage | Description |
|---|---|
| Checkout | Source code verification |
| Install Dependencies | Environment and package preparation |
| Run Unit Tests | Executes 7 pytest cases (mocked Keycloak + SQLite) |
| Build Docker | Container image construction |
| Deploy | API initialization on `localhost:8443` |
| Health Check | Verifies API responsiveness |

### Unit Test Coverage

| # | Test | Endpoint | Role | Expected Result |
|---|---|---|---|---|
| 1 | Health check | `GET /health` | None | 200 OK |
| 2 | Editor creates record | `POST /patient` | editor | 201 Created |
| 3 | Viewer blocked | `POST /patient` | viewer | 403 Forbidden |
| 4 | Viewer reads one | `GET /patient/1` | viewer | 200 OK |
| 5 | Editor reads all | `GET /patients` | editor | 200 OK |
| 6 | Missing fields | `POST /patient` | editor | 400 Bad Request |
| 7 | No token provided | `GET /patients` | none | 401 Unauthorized |

---

## Repository Structure

```text
secure_patient_records_workflow/
├── app/
│   ├── main.py              # Core Flask application and DB retry logic
│   ├── models.py            # DB schema and AES-256 cryptographic functions
│   ├── auth.py              # JWT validation and RBAC decorators
│   └── database.py          # SQLAlchemy MySQL configuration
├── tests/
│   └── test_api.py          # Unit test suite
├── certs/                   # TLS certificates (generated at build)
├── jenkins/
│   └── Jenkinsfile          # CI/CD pipeline configuration
├── keycloak/
│   └── realm-export.json    # Pre-configured Keycloak realm data
├── docker-compose.yml       # Service orchestration
├── Dockerfile               # API container instructions
├── requirements.txt         # Python dependencies
└── README.md                # Project documentation
```

---

## Author

**Athuldas**

- MCA Candidate — LEAD College, Palakkad (2026)
- GitHub: [@createwithathuldas](https://github.com/createwithathuldas)
- Repository: [secure_patient_records_workflow](https://github.com/createwithathuldas/secure_patient_records_workflow)

---

*Advanced Cloud Technologies — Assignment 2 | March 2026*