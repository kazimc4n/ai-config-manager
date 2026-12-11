# AI-Assisted Application Configuration Tool

A **local, AI-driven configuration management system** that enables modifying structured Kubernetes-style application configuration values using **natural language** — powered by a local LLM via **Ollama** and validated strictly against **JSON Schemas**.

Instead of manually editing deeply nested JSON configuration files, users can send plain-English requests such as:

- `"set tournament service memory to 1024mb"`
- `"set GAME_NAME env to star_quest for matchmaking service"`
- `"lower cpu limit of chat service to 80%"`

The system interprets the request, identifies the target application, fetches its JSON Schema and current values, applies the requested modification via a local LLM, validates the output against the schema, and returns the updated configuration JSON.

---

## Architecture Overview

The system consists of **three decoupled Python microservices** orchestrated with Docker Compose, alongside a local **Ollama** instance:

1. **Schema Service (`schema-server`)**
   - Serves JSON Schemas for each application (`GET /{app_name}`).
   - Defines allowed fields, types, constraints, and defaults.
2. **Values Service (`values-server`)**
   - Serves current configuration values for each application (`GET /{app_name}`).
   - Keeps runtime configuration decoupled from schema definitions.
3. **Bot Service (`bot-server`)**
   - Exposes `POST /message` to accept natural language configuration requests.
   - Uses a local LLM (via Ollama) to:
     1. Identify the target application from the user prompt.
     2. Generate an updated values JSON given the user request, schema, and current values.
   - Validates the generated JSON strictly against the application's JSON Schema before returning it.

See [ARCHITECTURE.md](./ARCHITECTURE.md) for detailed design decisions, prompting strategy, and trade-offs.

---

## Request Flow

1. Client sends a natural language request to the Bot Service:
   ```json
   { "input": "set tournament service memory to 1024mb" }
   ```
2. **Application Identification**: Bot Service queries the local LLM with the user input to determine the target `app_name` (without passing schema or values yet).
3. **Context Retrieval**: Bot Service fetches:
   - The application's JSON Schema from the **Schema Service** (`GET /{app_name}`)
   - The current configuration from the **Values Service** (`GET /{app_name}`)
4. **Configuration Update**: Bot Service sends the user request, JSON Schema, and current values to the local LLM, requesting only the updated values JSON.
5. **Validation & Response**: The updated JSON is validated against the JSON Schema (preserving all unrelated fields) and returned to the caller.

---

## Services & API Reference

### 1. Schema Service

- **Endpoint:** `GET /{app_name}`
- **Responses:**
  - `200 OK` -> Application JSON Schema
  - `404 Not Found` -> Unknown application
  - `500 Internal Server Error`
- **CLI Arguments:**
  - `--schema-dir` (default: `/data/schemas`)
  - `--listen` (default: `0.0.0.0:5001`)

### 2. Values Service

- **Endpoint:** `GET /{app_name}`
- **Responses:**
  - `200 OK` -> Current application values JSON
  - `404 Not Found` -> Unknown application
  - `500 Internal Server Error`
- **CLI Arguments:**
  - `--values-dir` (default: `/data/values`)
  - `--listen` (default: `0.0.0.0:5002`)

### 3. Bot Service

- **Endpoint:** `POST /message`
  ```json
  { "input": "set tournament service memory to 1024mb" }
  ```
- **Responses:**
  - `200 OK` -> Updated values JSON (schema-validated)
  - `404 Not Found` -> Target application not found
  - `500 Internal Server Error`
- **CLI Arguments:**
  - `--listen` (default: `0.0.0.0:5003`)

---

## Project Structure

```text
.
├── bot-server/
│   └── Dockerfile
├── schema-server/
│   └── Dockerfile
├── values-server/
│   └── Dockerfile
├── data/
│   ├── schemas/
│   │   ├── chat.schema.json
│   │   ├── matchmaking.schema.json
│   │   └── tournament.schema.json
│   └── values/
│       ├── chat.value.json
│       ├── matchmaking.value.json
│       └── tournament.value.json
├── docker-compose.yml
├── ARCHITECTURE.md
└── README.md
```

---

## Getting Started

### Prerequisites

- Docker & Docker Compose
- Local machine capable of running Ollama models

### Run with Docker Compose

```bash
docker compose up --build
```

### Example Requests

```bash
curl -X POST http://localhost:5003/message \
  -H "Content-Type: application/json" \
  -d '{"input": "set tournament service memory to 1024mb"}'

curl -X POST http://localhost:5003/message \
  -H "Content-Type: application/json" \
  -d '{"input": "set GAME_NAME env to star_quest for matchmaking service"}'

curl -X POST http://localhost:5003/message \
  -H "Content-Type: application/json" \
  -d '{"input": "lower cpu limit of chat service to 80%"}'
```

---

## Tech Stack

- **Language:** Python
- **Local LLM Runtime:** Ollama (100% local, no cloud LLM APIs)
- **Validation:** JSON Schema
- **Containerization:** Docker & Docker Compose
