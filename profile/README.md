# QXV — Quantum X Vault

> Квантовая ИИ-криптовалюта: сеть, контракты, биржи, кошелёк, мессенджер, NFT, фиат, формальная верификация.
> **Доказано математикой. Защищено физикой. Проверено формально.**

## ⚠️ Статус (честно)

**Stage 0 (Foundation) — идёт разработка.** Часть модулей реализована и покрыта тестами. **Ядро сети (`qxv-core`, `qxv-zkvm`) и кошелёк (`qxv-wallet`) — в разработке.** Внешний security-аудит **не проводился**. Все цифры ниже — самоотчёт организации (проверяемо: открытый код + CI).

## Что готово (Stage 0, декабрь 2026)

- **Контракты:** 9 контрактов (QC20, QC721, wQXV, Clin, NameRegistry, Commitments, PolicyRegistry, P2PEscrow, OfframpEscrow) + DeployScript + AttackSim — **225 тестов**
- **Сервисы:** 7 Rust (policy, fiat-gateway, chat, exchange, p2p, dex, bridge) + 1 Python (qrng-oracle) — **106 тестов**
- **SDK:** TypeScript (client + fiat) — **14 тестов**
- **Frontend:** explorer (7 страниц + RPC mock + Vitest 7), nft (marketplace mock) — Next.js 16.5.3, 0 vulns в зависимостях
- **Формалка:** A1–A5, TLA+ (I1/I5/I6), Coq (I2), **Z3: I4, I7, I8 — proven (unsat)**
- **Инфра:** Terraform (Hetzner, 15 нод) + 9 Helm-чартов

**Итого:** 19 репозиториев, ~360 тестов, 3 доказанных инварианта, все CI зелёные.

## Консенсус

**BABE (block authoring) + GRANDPA (finality)**, block time 6 сек, finality 2–3 блока, validators: MVP 15–20 → Mainnet 50–100. Детали — [docs/05-consensus.md](https://github.com/QXVault/qxv-docs/blob/main/docs/05-consensus.md).

## Пять столпов защиты

- 🛡️ **Квантовая броня** — PQC (ML-DSA FIPS 204 — production; Falcon FIPS 206 — draft, тест/гибрид) + zk-STARK
- 🎲 **Квантовая честность** — NTRU-VRF (наша конструкция, не NIST, аудит не проводился — см. [assumptions.md](https://github.com/QXVault/qxv-formal/blob/main/assumptions.md)) + commit-reveal
- 🤖 **Квантовая автономия** — двухслойная политика ИИ-агентов (I4)
- 🔐 **Нераскрываемый секрет** — commit-to-future + Merkle + reveal_epoch (I2)
- ✅ **Проверяемая защита** — формальные инварианты I1–I8 + [THREAT_MODEL.md](https://github.com/QXVault/qxv-docs/blob/main/THREAT_MODEL.md)

## Навигация

| Слой | Репозитории |
|------|-------------|
| **Ядро** | [`qxv-core`](https://github.com/QXVault/qxv-core) · [`qxv-zkvm`](https://github.com/QXVault/qxv-zkvm) *(в разработке)* |
| **Протокол** | [`qxv-contracts`](https://github.com/QXVault/qxv-contracts) · [`qxv-sdk`](https://github.com/QXVault/qxv-sdk) · [`qxv-qrng-oracle`](https://github.com/QXVault/qxv-qrng-oracle) · [`qxv-policy-service`](https://github.com/QXVault/qxv-policy-service) |
| **Финансы** | [`qxv-dex`](https://github.com/QXVault/qxv-dex) · [`qxv-exchange`](https://github.com/QXVault/qxv-exchange) · [`qxv-p2p`](https://github.com/QXVault/qxv-p2p) · [`qxv-bridge`](https://github.com/QXVault/qxv-bridge) · [`qxv-nft`](https://github.com/QXVault/qxv-nft) |
| **Фиат** | [`qxv-fiat-gateway`](https://github.com/QXVault/qxv-fiat-gateway) *(партнёрская модель, не своя лицензия)* |
| **Приложения** | [`qxv-wallet`](https://github.com/QXVault/qxv-wallet) *(в разработке)* · [`qxv-chat`](https://github.com/QXVault/qxv-chat) · [`qxv-explorer`](https://github.com/QXVault/qxv-explorer) |
| **Инфра** | [`qxv-infra`](https://github.com/QXVault/qxv-infra) · [`qxv-formal`](https://github.com/QXVault/qxv-formal) · [`qxv-docs`](https://github.com/QXVault/qxv-docs) |

## Безопасность

- Политика раскрытия: [SECURITY.md](https://github.com/QXVault/qxv-docs/blob/main/SECURITY.md)
- Модель угроз (включая ИИ-агентов): [THREAT_MODEL.md](https://github.com/QXVault/qxv-docs/blob/main/THREAT_MODEL.md)

## Быстрый вход

- 📋 [PROJECT_SUMMARY.md](https://github.com/QXVault/qxv-docs/blob/main/PROJECT_SUMMARY.md)
- 📊 [STATUS.md](https://github.com/QXVault/qxv-docs/blob/main/STATUS.md)
- ⚙️ [CONFIGURATION.md](https://github.com/QXVault/qxv-docs/blob/main/CONFIGURATION.md)
- 🗺️ [30-roadmap.md](https://github.com/QXVault/qxv-docs/blob/main/docs/30-roadmap.md)
