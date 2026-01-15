Below is a practical, MVP-level system design for a Zabbix-like monitoring platform that a solo developer can realistically build and evolve.

1. High-Level Architecture (MVP)
+-------------------+        HTTPS / gRPC        +---------------------+
|   Go Agent        |  ---------------------->  |  NestJS Backend     |
| (on servers)     |                            |                     |
|                   |                            |  - Auth (JWT)       |
| - Collect metrics |                            |  - Ingest metrics   |
| - Send metrics    |                            |  - Query metrics    |
+-------------------+                            |  - WebSocket API    |
                                                 +----------+----------+
                                                            |
                                                            | SQL
                                                            v
                                             +--------------------------+
                                             | PostgreSQL + TimescaleDB |
                                             |  (time-series metrics)  |
                                             +--------------------------+
                                                            |
                                                            | REST / WS
                                                            v
                                              +-------------------------+
                                              | React Frontend          |
                                              | - Dashboards            |
                                              | - Charts                |
                                              | - Alerts (later)        |
                                              +-------------------------+


Core idea

Agent pushes metrics → backend stores → frontend streams + queries

No complex auto-discovery, no SNMP, no plugins (for MVP)
2. Component Responsibilities
A. Go Monitoring Agent (Lightweight)

Responsibilities

Collect system metrics:

CPU usage

Memory usage

Disk usage

Load average

Periodically send metrics to backend

Authenticate using agent token

Small binary, minimal config

Not in MVP

Remote execution

Auto-upgrade

Alerting logic

B. NestJS Backend (Core Brain)

Responsibilities

Authentication

User login (JWT)

Agent authentication (static token or JWT)

Metric Ingestion

Accept metrics from agents

Validate + normalize

Store in TimescaleDB

Metric Query

Time-range queries

Aggregations (avg, max, min)

Real-time Streaming

WebSocket for live dashboards

Basic Host Management

Register host

Assign agent token

C. PostgreSQL + TimescaleDB (Storage)

Responsibilities

Store:

Users

Hosts

Metrics (time-series hypertables)

Why TimescaleDB

Fast time-range queries

Downsampling later

SQL-friendly for solo dev

D. React Frontend (UI)

Responsibilities

Login

Host list

Metric dashboards (charts)

Live metrics via WebSocket

Not in MVP

Role management

Complex alert editor

Report exports
User Login
POST /api/auth/login

{ "email": "admin@test.com", "password": "123456" }


Response:

{ "accessToken": "JWT_TOKEN" }

Host Management
Register Host
POST /api/hosts
Authorization: Bearer JWT

{ "name": "prod-server-1" }


Response:

{
  "id": "host-uuid",
  "agentToken": "agent-secret-token"
}

Agent APIs
Push Metrics
POST /api/agent/metrics
Authorization: Bearer AGENT_TOKEN

Metrics APIs
Query Metrics
GET /api/metrics
Authorization: Bearer JWT


Query params:

hostId
metric=cpu_usage
from=1700000000
to=1700003600


Response:

[
  { "time": 1700000000, "value": 23.4 },
  { "time": 1700000060, "value": 24.1 }
]

WebSocket
ws://backend/ws/metrics


Event:

{
  "hostId": "host-uuid",
  "metric": "cpu_usage",
  "value": 25.2,
  "time": 1700000120
}

5. Folder Structure
Backend (NestJS)
backend/
├── src/
│   ├── app.module.ts
│   ├── main.ts
│   ├── auth/
│   │   ├── auth.controller.ts
│   │   ├── auth.service.ts
│   │   └── jwt.strategy.ts
│   ├── users/
│   ├── hosts/
│   │   ├── hosts.controller.ts
│   │   └── hosts.service.ts
│   ├── metrics/
│   │   ├── metrics.controller.ts
│   │   ├── metrics.service.ts
│   │   └── metrics.gateway.ts   # WebSocket
│   ├── agent/
│   │   ├── agent.controller.ts
│   │   └── agent.guard.ts
│   ├── database/
│   │   ├── postgres.module.ts
│   │   └── timescale.sql
│   └── common/
│       ├── guards/
│       └── decorators/
├── prisma/ or typeorm/
└── docker-compose.yml

Frontend (React)
frontend/
├── src/
│   ├── api/
│   │   ├── auth.ts
│   │   ├── metrics.ts
│   ├── pages/
│   │   ├── Login.tsx
│   │   ├── Dashboard.tsx
│   ├── components/
│   │   ├── Chart.tsx
│   │   └── HostSelector.tsx
│   ├── hooks/
│   │   ├── useWebSocket.ts
│   ├── store/
│   └── App.tsx

Go Agent
agent/
├── cmd/
│   └── agent/
│       └── main.go
├── internal/
│   ├── collector/
│   │   ├── cpu.go
│   │   ├── memory.go
│   │   └── disk.go
│   ├── sender/
│   │   └── http.go
│   ├── config/
│   └── auth/
├── agent.yaml