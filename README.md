# jwt-guard-rs

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/jwt-guard-rs/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/jwt-guard-rs/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

JWT authentication and token revocation service built in **Rust** with **Axum 0.8**, **Argon2** password verification, and **Redis** JTI blacklist checks.

## Highlights

- **Focused Rust codebase** — structured around `CONTRIBUTING.md`.
- **Automated verification** — includes local checks and GitHub Actions CI.

---

## Architecture

```mermaid
flowchart LR
    IN[Input / Requests] --> CORE[Rust Engine]
    CORE --> OUT[Response / Output]
```

## Project layout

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

## Quick start

```bash
cargo build --release
```

### Docker

```bash
docker build -t jwt-guard-rs .
```

## Testing

```bash
cargo clippy --all-targets -- -D warnings
cargo test --all
```

## License

[MIT](LICENSE)
