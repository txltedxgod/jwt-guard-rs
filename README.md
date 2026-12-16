# jwt-guard-rs

[English](README.md) · [Українська](README.uk.md)

JWT authentication and token revocation service built in **Rust** with **Axum 0.8**, **Argon2** password verification, and **Redis** JTI blacklist checks.

---

## Architecture

- **`POST /auth/login`**: Verifies credentials against Argon2 hash (`AUTH_USERNAME`, `AUTH_PASSWORD_HASH` or `AUTH_PASSWORD`) and issues an `HS256` JWT.
- **`GET /auth/verify`**: Validates the `Authorization: Bearer <token>` signature, checks the `jti` claim against the Redis revocation blacklist, and returns the decoded `Claims` JSON.
- **`POST /auth/revoke`**: Adds the token's `jti` to Redis with TTL matching remaining token lifetime.
- **`GET /healthz`**: Service health endpoint.

## Quick Start

Requires a running Redis instance (`REDIS_URL`, default `redis://127.0.0.1/`):

```bash
export JWT_SECRET="change-me-in-production"
export REDIS_URL="redis://127.0.0.1:6379"
cargo run
```

### Docker

```bash
docker build -t jwt-guard-rs .
docker run --rm -p 8080:8080 -e REDIS_URL=redis://host.docker.internal:6379 jwt-guard-rs
```

## Testing & Linting

```bash
cargo fmt --all -- --check
cargo clippy --all-targets -- -D warnings
cargo test --all --verbose
```

> **Note**: `tests/claims_test.rs` covers `/healthz`, `/auth/login`, and unauthenticated `/auth/verify` responses; Redis-backed revocation flows require a live Redis instance.

## License

[MIT](LICENSE)
