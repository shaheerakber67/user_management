# user_management

A REST API in Rust (actix-web) for user accounts and role-based access, backed by PostgreSQL and deployed on AWS ECS Fargate. It is the user and auth part of a food ordering backend.

## Features

- Login with JWT access tokens, passwords hashed with argon2
- Two roles, `user` and `manager`. Users can read, update and delete their own account; managers can manage any account, list users and grant or revoke roles
- Sign-up endpoint that needs no login and gives new accounts the `user` role
- PostgreSQL through sqlx. Migrations are embedded in the binary and run at startup
- OpenAPI spec and Swagger UI generated with utoipa
- Integration tests for auth, users and the system routes

## Endpoints

| Method | Path | Notes |
|---|---|---|
| GET | `/health` | Health check |
| POST | `/api/v1/auth/login` | Returns an access token |
| GET | `/api/v1/auth/me` | Current user |
| POST | `/api/v1/users` | Sign up, no login needed |
| GET | `/api/v1/users` | List users, managers only |
| GET / PATCH / DELETE | `/api/v1/users/{id}` | Own account, or any account as a manager |
| POST | `/api/v1/users/{id}/roles` | Grant a role, managers only |
| DELETE | `/api/v1/users/{id}/roles/{role}` | Revoke a role, managers only |

Swagger UI is at `/swagger-ui/` and the spec at `/api-docs/openapi.json`.

## Run locally

You need Rust and a running PostgreSQL.

```bash
cp .env.example .env   # then set DATABASE_URL and JWT_SECRET
cargo run
```

The server listens on `APP_HOST:APP_PORT` (127.0.0.1:8080 by default) and applies migrations before it starts accepting requests.

## Tests

The tests use `#[sqlx::test]`, which creates a fresh database for each test from `DATABASE_URL`.

```bash
cargo test
```

## Docker

The Dockerfile is a multi-stage build: cargo-chef caches the dependency layer, and the runtime image is distroless and runs as non-root.

```bash
docker build -t aws_app .
```

## AWS deployment

The service was deployed to AWS with:

- the image in ECR
- an ECS Fargate service
- RDS PostgreSQL, not publicly accessible
- `DATABASE_URL` and `JWT_SECRET` injected from SSM Parameter Store
- least-privilege IAM roles and CloudWatch Logs
- an EC2 bastion reached through SSM Session Manager for database access

[AWS.md](AWS.md) describes the setup with a diagram, and [scripts/deploy.md](scripts/deploy.md) has the AWS CLI commands.
