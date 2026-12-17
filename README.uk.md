# jwt-guard-rs

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/jwt-guard-rs/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/jwt-guard-rs/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

Сервіс JWT-автентифікації та відкликання токенів на **Rust** із використанням **Axum 0.8**, **Argon2** та чорного списку JTI у **Redis**.

## Ключові особливості

- **Чітка структура на Rust** — основні компоненти зосереджені в `CONTRIBUTING.md`.
- **Автоматична перевірка** — локальні тести та GitHub Actions CI.

---

## Архітектура

```mermaid
flowchart LR
    IN[Вхід / Запити] --> CORE[Рушій Rust]
    CORE --> OUT[Відповідь / Вивід]
```

## Структура проєкту

```text
CONTRIBUTING.md
Cargo.toml
Dockerfile
Makefile
SECURITY.md
assets/ (demo.gif, demo.mp4)
src/ (auth.rs, handlers.rs, lib.rs, main.rs...)
tests/ (claims_test.rs)
```

## Швидкий старт

```bash
cargo build --release
```

### Docker

```bash
docker build -t jwt-guard-rs .
```

## Тестування

```bash
cargo clippy --all-targets -- -D warnings
cargo test --all
```

## Ліцензія

[MIT](LICENSE)
