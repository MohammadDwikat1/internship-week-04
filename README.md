# Tasks API

## How to run

```bash
uv sync
uv run fastapi dev main.py
```

## How to test

```bash
uv run pytest
```

## Run the database

Start PostgreSQL:

```bash
docker compose up -d
```

Apply database migrations:

```bash
uv run alembic upgrade head
```

## Log in

### 1. Register a new user

```bash
curl -X POST http://localhost:8000/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email":"user@example.com","password":"password123"}'
```

### 2. Log in

```bash
curl -X POST http://localhost:8000/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"user@example.com","password":"password123"}'
```

The response contains an access token.

### 3. Send the token with a request

Copy the access token from the login response and replace `YOUR_TOKEN` below:

```bash
curl http://localhost:8000/auth/me \
  -H "Authorization: Bearer YOUR_TOKEN"
```

The token is sent in the `Authorization` header using the `Bearer` scheme.
