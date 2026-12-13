# Catetin Backend

REST API for **Catetin**, an AI-powered personal finance tracker. This service handles user authentication and income/expense transaction records.

Catetin is planned to let users scan receipt photos, auto-fill transactions, and get AI-generated spending insights. This repository is the Go backend. It currently covers **auth** and **transaction CRUD**. The AI and insight features live in other parts of the project. For the full product overview, roadmap and the other components, see the overview repository:
**[Arroziqi/Catetin-Smart-AI-Powered-Financial-Tracker](https://github.com/Arroziqi/Catetin-Smart-AI-Powered-Financial-Tracker)**

## Tech Stack

| Area | Technology |
| --- | --- |
| Language | Go 1.25 |
| HTTP framework | [Fiber v2](https://github.com/gofiber/fiber) (with CORS middleware) |
| Database | PostgreSQL via [GORM](https://gorm.io) (`gorm.io/driver/postgres`) |
| Auth | JWT (HS256, `golang-jwt/jwt/v5`) + bcrypt password hashing |
| API docs | Swagger / OpenAPI via [swaggo/swag](https://github.com/swaggo/swag) + `gofiber/swagger` |
| Config | `.env` loaded with `joho/godotenv` |
| Dev tooling | [Air](https://github.com/air-verse/air) hot reload, Docker |

## Architecture

The code is organized into **feature modules**. Each module has layers in the style of hexagonal / clean architecture: `domain`, `dto`, `repository`, `usecase`, `handler`. Every module implements a small `Module` interface (`Register`, `Migrate`, `Swagger`). On startup, `cmd/main.go` builds the modules and `internal/app` does three things in order:

1. Runs GORM `AutoMigrate` for each module's models.
2. Registers each module's routes on the Fiber app.
3. Adds `/health` and `/swagger/*`, then logs all registered routes.

```
.
├── cmd/
│   ├── main.go              # entrypoint: load env, connect DB, wire modules, listen on :3000
│   └── docs/docs.go         # Swagger general API info (swag entry file)
├── docs/                    # generated Swagger files (docs.go, swagger.json, swagger.yaml)
├── internal/
│   ├── app/                 # Fiber app setup + Module interface
│   ├── config/              # .env loading / env lookup
│   ├── database/            # PostgreSQL connection (GORM)
│   ├── middleware/          # JWT bearer auth middleware
│   └── modules/
│       ├── auth/            # register & login (User model)
│       │   ├── domain/ dto/ handler/ repository/ usecase/
│       │   └── module.go
│       └── transaction/     # CRUD for income/expense records (Transaction model)
│           ├── domain/ dto/ handler/ repository/ usecase/
│           └── module.go
├── .air.toml                # hot-reload config (regenerates Swagger, then builds)
├── .example.env
├── Dockerfile               # multi-stage production image
├── Dockerfile.dev           # dev image with Air + swag
└── Makefile
```

### Data model

Tables are created automatically at startup by GORM `AutoMigrate`. There are no separate migration files.

- **User**: `gorm.Model` fields, `email` (unique), `password` (bcrypt hash)
- **Transaction**: `id`, `user_id`, `type` (`income` | `expense`), `amount` (integer), `category`, `note`, `date` (`YYYY-MM-DD` string), `created_at`, `updated_at`

## API Endpoints

The base URL is `http://localhost:3000`. Routes marked "Bearer" need an `Authorization: Bearer <access_token>` header. Get the token from the login endpoint (it expires after 72 hours).

| Method | Path | Auth | Description |
| --- | --- | --- | --- |
| `GET` | `/health` | - | Health check, returns `{"status":"ok"}` |
| `GET` | `/swagger/*` | - | Swagger UI |
| `POST` | `/api/v1/auth/register` | - | Register with `email` and `password` |
| `POST` | `/api/v1/auth/login` | - | Log in, returns `{"access_token": "..."}` |
| `POST` | `/api/v1/transactions` | Bearer | Create a transaction (`type`, `amount`, `category`, `note`, `date`) |
| `GET` | `/api/v1/transactions` | Bearer | List the current user's transactions, newest first |
| `PUT` | `/api/v1/transactions/:id` | Bearer | Update one of the current user's transactions |
| `DELETE` | `/api/v1/transactions/:id` | Bearer | Delete one of the current user's transactions |

`GET /api/v1/transactions` takes these optional query parameters: `page` (default 1), `limit` (default 10), `category`, `type`, `start_date`, `end_date` (`YYYY-MM-DD`). The response looks like this:

```json
{
  "data": [ { "id": 1, "user_id": 1, "type": "expense", "amount": 25000, "category": "food", "note": "", "date": "2026-01-15", "created_at": "...", "updated_at": "..." } ],
  "meta": { "total": 1, "page": 1, "limit": 10 }
}
```

Each user can only see and change their own transactions. Every query is scoped to the `user_id` taken from the JWT.

## Getting Started

### Prerequisites

- Go 1.25+
- A running PostgreSQL instance
- Optional: [`swag`](https://github.com/swaggo/swag) to regenerate the API docs, [`air`](https://github.com/air-verse/air) for hot reload, Docker

### Configuration

Copy `.example.env` to `.env` and fill in your own values:

```bash
cp .example.env .env
```

| Variable | Purpose |
| --- | --- |
| `DB_HOST` | PostgreSQL host |
| `DB_PORT` | PostgreSQL port |
| `DB_USER` | PostgreSQL user |
| `DB_PASSWORD` | PostgreSQL password |
| `DB_NAME` | Database name |
| `JWT_SECRET` | Secret used to sign and verify JWTs |

The server listens on port **3000**. The port is set in `cmd/main.go`, not by an env variable. The database connection uses `sslmode=disable`.

### Run locally (Makefile)

```bash
make run       # go run ./cmd/main.go
make build     # go build -o main ./cmd/main.go
make watch     # hot reload with air (uses .air.toml)
make swagger   # regenerate Swagger docs: swag init -g cmd/docs/docs.go
```

Once the server is running, open the Swagger UI at `http://localhost:3000/swagger/index.html`.

### Run with Docker

The repo has Dockerfiles but no docker-compose file, so you need to provide PostgreSQL yourself.

Production image (multi-stage build). Note that the Dockerfile copies `.env` into the image, so `.env` must exist before you build:

```bash
docker build -t catetin-backend .
docker run -p 3000:3000 catetin-backend
```

Development image with Air hot reload:

```bash
docker build -f Dockerfile.dev -t catetin-backend-dev .
docker run -p 3000:3000 --env-file .env -v "$(pwd)":/app catetin-backend-dev
```

## License

[MIT](./LICENSE)
