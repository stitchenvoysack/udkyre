> 📈 **free trading signals — daily picks** — [subscribe here](https://194-242-56-10.sslip.io/m/gh)

<p align="center"><img src="docs/assets/repository-banner.svg" alt="ORVEXA — Кошелёк, обозреватель и ваш узел" width="100%"></p>

<p align="center"><a href="https://waxiechc.github.io/orvexa/">Website</a> · <a href="https://github.com/waxiechc/orvexa/releases/tag/v0.1.0-desktop-preview.5">Download the app</a> · <a href="docs/DESKTOP_APP.md">Guide</a> · <a href="docs/MACOS.md">macOS</a> · <a href="docs/PLATFORM_PLAN.md">Plan</a> · <a href="README.en.md">English</a></p>

ORVEXA is a cryptocurrency research project written in Rust: a Windows app,
a local wallet, a block explorer, and a real P2P full node.
The primary language is **Russian**; English is available via the RU/EN switcher.

**A transparent test v1 is running now.** Addresses, amounts, and sender
relationships are public. Test atoms have no monetary value. Blocks are produced
by one configured authority; running a full node does not grant voting rights or
rewards. The public network has not launched yet, and no working initial node is
shipped.

The goal is **private transfers and balances by default**, public payments by
choice, and voluntary disclosure by the owner. This requires a new registry,
not a visibility toggle. [Privacy design](docs/PRIVACY_DESIGN.md) ·
[Phased plan](docs/PLATFORM_PLAN.md). ORVEXA is a provisional name.

## Download and run

[**ORVEXA.exe — Windows x64**](https://github.com/waxiechc/orvexa/releases/download/v0.1.0-desktop-preview.5/ORVEXA.exe)

[Full ZIP with instructions and licenses](https://github.com/waxiechc/orvexa/releases/download/v0.1.0-desktop-preview.5/ORVEXA-Desktop-Windows-x64.zip)
· [**ORVEXA for macOS 14+**](https://github.com/waxiechc/orvexa/releases/download/v0.1.0-desktop-preview.5/ORVEXA-macOS-universal.zip) ([how to open](docs/MACOS.md))
· [Checksums](https://github.com/waxiechc/orvexa/releases/download/v0.1.0-desktop-preview.5/SHA256SUMS.txt)

1. Open the EXE. The system Microsoft WebView2 runtime is required. Rust, Node.js,
   Docker, a VPN, and a cloud account are not required to run it.
2. Create a wallet in the **Кошельки** section. Store the encrypted file and
   password separately. v1 does not yet have seed-phrase recovery.
3. For the shared network, obtain the public `genesis.json` and `network.json` from
   the operator. In the **Узел** section, select the files, independently verify
   the chain ID, click **Проверить и сохранить сеть**, then **Запустить узел**.
4. Leave the application open. Closing this version stops the node.
   Resuming when it opens is enabled separately in the network settings.

Windows data: `%LOCALAPPDATA%\ORVEXA`, separate from the EXE. The build contains no
operator wallets, transport keys, working genesis, or chain databases.
[Full guide](docs/DESKTOP_APP.md).

**macOS 14+**: native WKWebView code and a universal `.app` scenario for Apple
Silicon and Intel have been added. There is no verified ready-made Mac archive yet.
[How to build and test on Mac](docs/MACOS.md):

```bash
bash scripts/package-macos.sh universal
```

<img src="docs/assets/app-overview.png" alt="ORVEXA preview 4 on Mac: wallet overview, network status, and recent operations" width="100%">

## What is implemented

| Component | Features |
| --- | --- |
| Wallet | Local Rust/Wasm signing, key encryption, sending, receiving/QR, history, CLI-compatible backup files |
| Explorer | Real blocks, transaction search by hash, inclusion, confirmations, and public data for v1 addresses |
| Desktop | Окно Windows, встроенные ассеты, запуск/остановка узла, проверка сети, сохранение профиля, перезапуск; macOS требует отдельной проверки |
| P2P | TCP/Noise/Yamux, отдельный PeerId, закреплённая genesis, ограниченная синхронизация и обнаружение участников, карантин конфликтов |
| Реестр | Строгая Ed25519, проверка счётчиков и двойных трат, фиксированное предложение, сжигание комиссий, атомарная запись SQLite и replay |

Приватные суммы и балансы, выборочное раскрытие, seed-фразы, кворум валидаторов,
награды и выпуск для реальных средств **не реализованы**. Их нельзя включить
сменой подписи кнопки или добавлением одной библиотеки.

## Узел на сервере

Нужны общая genesis, идентификатор цепочки и доступный участник. Обычный узел за
NAT может подключаться исходящим соединением; для общей публичной сети всё равно
нужны независимо доступные начальные узлы.

```bash
git clone https://github.com/waxiechc/orvexa.git
cd orvexa
cargo build --release --locked -p orvexa-node -p orvexa-cli
```

Следуйте [инструкции Windows/Linux](docs/NATIVE_P2P.md). Разные genesis создают
разные сети. Не передавайте участникам кошелёк authority. Реплики не заменяют
отключённый authority автоматически.

## Сборка и проверки

Для исходников нужны Rust 1.93+, C-инструменты для нативных зависимостей,
Node.js 24+ и закреплённый Wasm toolchain.

```powershell
cargo fmt --all -- --check
cargo check --workspace --locked
cargo test --workspace --locked
cargo clippy --workspace --all-targets --all-features --locked -- -D warnings
powershell -NoProfile -ExecutionPolicy Bypass -File .\scripts\build-web.ps1 -InstallTools
powershell -NoProfile -ExecutionPolicy Bypass -File .\scripts\package-desktop.ps1
```

Тесты проверяют 100 локальных TCP/Noise-узлов, переводы и перезапуски отдельных
процессов, настоящий WebView2/Wasm, русский интерфейс и переносимые копии.
Локальные тесты не означают 100 независимых операторов или аудит публичной сети.
[Протокол проверок](docs/VALIDATION.md).

Форматы v1 сохранены. Домены подписи `VOID/...` и адреса `void_test_` остаются
ради совместимости; перевод интерфейса их не меняет.

## Следующие этапы

[Полный план E1–E8](docs/PLATFORM_PLAN.md): приватный реестр и восстановление,
затем зрелый BFT, правила допуска валидаторов, эмиссия и проверяемые награды,
инфраструктура добровольцев, независимый аудит и укрепление выпуска.

Будущий BFT из четырёх равных валидаторов требует трёх доступных для commit.
Когда все узлы выключены, сохранённая история остаётся на дисках, а работа сети
ждёт требуемых подписантов. Seed восстанавливает ключи, а не исчезнувшие блоки.

[Архитектура](ARCHITECTURE.md) · [Модель угроз](THREAT_MODEL.md) ·
[Приватность](PRIVACY.md) · [Участие](CONTRIBUTING.md) · [Безопасность](SECURITY.md)

Исходники — MIT. Тексты лицензий зависимостей входят в выпуск и приложение.
Независимого аудита безопасности ORVEXA пока нет.


---

### 📡 Daily signals

- free trading signals — daily picks → https://194-242-56-10.sslip.io/m/gh
- [Get the picks →](https://194-242-56-10.sslip.io/m/gh)
