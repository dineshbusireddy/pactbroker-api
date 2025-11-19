PactFlow Proxy - Lightweight verification results store (example)

What's included
---------------
- backend: Spring Boot app (src/main/java)
- frontend: simple static UI (index.html)
- Dockerfile: multi-stage for backend
- docker-compose-pactflow.yml: runs postgres, pact-broker, backend, nginx frontend

How to run (local)
-------------------
1. Build & run with Docker Compose:
   docker compose -f docker-compose-pactflow.yml up --build

2. Open the apps:
   - Pact Broker: http://localhost:9292
   - Proxy API: http://localhost:8081/verification-results/failed
   - Frontend UI: http://localhost:3000

Webhook
-------
Register a webhook in Pact Broker to POST verification results to:
http://host.docker.internal:8081/webhook/verification

Test manual webhook
-------------------
curl -X POST http://localhost:8081/webhook/verification -H "Content-Type: application/json" -d '{...}'

Notes
-----
This project is a minimal example inspired by PactFlow to capture verification results including field-level mismatches.
