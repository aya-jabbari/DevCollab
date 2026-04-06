# DevCollab

DevCollab is a simple full-stack starter with:

- A Node.js + Express API in [server](server)
- A lightweight frontend in [client](client)
- Docker Compose orchestration for both services

## Project Structure

```text
.
|-- client/
|-- server/
|-- docker-compose.yml
`-- README.md
```

## Prerequisites

- Docker Desktop
- Docker Compose (included in recent Docker Desktop versions)

## Quick Start

From the repository root, run:

```bash
docker compose up --build
```

Then open:

- Frontend: http://localhost:3000
- Backend health: http://localhost:4000/health
- Backend message endpoint: http://localhost:4000/api/message

## Development Notes

- The backend container runs `npm run dev` with nodemon.
- The frontend container serves static files from [client/index.html](client/index.html).
- Source folders are mounted as volumes so edits are reflected directly.

## Stop Services

In the same terminal:

```bash
docker compose down
```

## Next Improvements

- Add a proper frontend framework (React, Vue, or Svelte)
- Add automated tests for API and UI
- Add linting and formatting configs
