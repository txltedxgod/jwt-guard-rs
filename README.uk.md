# jwt-guard-rs

[English](README.md) · [Українська](README.uk.md)

Сервіс JWT-автентифікації та відкликання токенів на **Rust** із використанням **Axum 0.8**, **Argon2** та чорного списку JTI у **Redis**.

---

## Архітектура

- **`POST /auth/login`**: Перевіряє облікові дані через Argon2 (`AUTH_USERNAME`, `AUTH_PASSWORD_HASH` або `AUTH_PASSWORD`) і видає `HS256` JWT.
- **`GET /auth/verify`**: Перевіряє підпис `Authorization: Bearer <token>`, звіряє `jti` зі списком відкликаних токенів у Redis і повертає JSON із `Claims`.
- **`POST /auth/revoke`**: Додає `jti` токена до Redis із TTL до завершення строку дії токена.
- **`GET /healthz`**: Ендпоїнт перевірки стану сервісу.

## Швидкий старт

Потрібен запущений екземпляр Redis (`REDIS_URL`, за замовчуванням `redis://127.0.0.1/`):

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

## Тестування та лінтинг

```bash
cargo fmt --all -- --check
cargo clippy --all-targets -- -D warnings
cargo test --all --verbose
```

> **Примітка**: `tests/claims_test.rs` тестує `/healthz`, `/auth/login` і неавторизований `/auth/verify`; перевірка відкликання через Redis потребує запущеного Redis.

## Ліцензія

[MIT](LICENSE)
