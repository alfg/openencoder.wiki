Welcome to the `openencoder` setup guide. This guide will step through the process of building and running the project for development or production.

`openencoder` is made of 3 components:
* **Server**: HTTP API and worker queue for submitting and managing encode jobs, and other operations.
* **Worker**: A background process listening and running jobs on the worker queue.
* **Web**: A web UI for monitoring and managing encode jobs. Optional, but recommended for this setup guide.

It also has 2 storage components:
* **PostgreSQL** - Relational database system.
* **Redis** - Key/value database used as a message broker for the worker.

## Development Setup
#### Requirements
* Docker (optional, but recommended)
* Go 1.11+
* FFmpeg
* Postgres (via Docker)
* Redis (via Docker)
* S3 Credentials & Bucket (Digital Ocean or AWS)
* Digital Ocean API Keys (required only for Machines API)

#### Setup
1) Start Redis and Postgres in Docker:
```
docker-compose up -d redis
docker-compose up -d db
```

2) Create a database and run `scripts/schema.sql` to set up schema.

3) Set environment variables in `docker-compose.yml`.

*Environment variables will override defaults set in `config/default.yml`.*

4) Build & start API server:
```
go build -v && openencoder.exe server
```

5) Build & start worker:
```
go build -v && openencoder.exe worker
```

6) Start Web Dashboard for development:
```
cd static && npm run serve
```