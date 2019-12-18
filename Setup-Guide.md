#### Requirements
* Docker
* Go 1.11+
* FFmpeg
* Postgres
* AWS S3 Credentials & Bucket
* Digital Ocean API Keys (optional)

#### Setup
* Start Redis and Postgres in Docker:
```
docker-compose up -d redis
docker-compose up -d db
```

* Create DB and run `scripts/schema.sql` to set up schema.

* Set environment variables in `docker-compose.yml`.

*Environment variables will override defaults set in `config/default.yml`.*

* Build & start API server:
```
go build -v && openencoder.exe server
```

* Build & start worker:
```
go build -v && openencoder.exe worker
```

* Start Web Dashboard for development:
```
cd static && npm run serve
```