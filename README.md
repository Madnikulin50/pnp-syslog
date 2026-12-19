# pnp-syslog

Rust-агент платформы Lowcode: journald/syslog → Kafka (идемпотентный producer, курсор с атомарным fsync, шаблонизация сообщений). Работает в контейнере с хостовым journald. Образ: `docker.io/madnikulin50/pnp-syslog:<tag>`. Статус: `GET :8091/healthz`, `GET :8091/status`.

## Сборка и тесты

Требуется Rust stable, `build-essential`, `cmake`, `pkg-config` (rdkafka cmake-build).

```bash
cargo test
docker build -t pnp-syslog:dev .
```

## Локальный запуск

```bash
docker run --rm -v /var/log/journal:/var/log/journal:ro \
  -v syslog-state:/data \
  -e KAFKA_BROKERS=<kafka:9092> \
  -e KAFKA_TOPIC=syslog-events \
  pnp-syslog:dev
```

Курсор хранится в `/data/state.json`; продвигается только после ACK Kafka. Подробности — specs/004-syslog-analysis в монорепе lowcode.

## Релиз

Пуш тега `vX.Y.Z` → GitHub Actions собирает образ (cargo-этап внутри Dockerfile) и публикует `pnp-syslog:X.Y.Z` + `:latest`.

## Отладка в VSCode

GoLand Rust не поддерживает — используйте VSCode (или CLion/RustRover).

1. Расширения: `rust-analyzer` и `CodeLLDB`.
2. Скопируйте `.env.example` в `.env` и задайте `SYSLOG_KAFKA_BROKERS` (стенд test14 публикует `localhost:19092`) и `SYSLOG_STATE_PATH`.
3. F5 по конфигурации «Debug syslog-agent» (`.vscode/launch.json`): предсборка `cargo build` и запуск под LLDB с env из `.env`.
