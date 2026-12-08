# AGENTS.md — resymbian

Instructions for agents working in this workspace:

## 1. Mandatory testing in Qembian
* **Every modified or newly created Symbian (`.sisx`) or J2ME (`.jar` / `.jad`) application must be tested in `qembian/`** (the Nokia E51 emulator in `qembian/`) before marking it as done or publishing a release.
* See [QEMBIAN.md](QEMBIAN.md) to boot the instance (`e51-test`), install `.sisx` or `.jar`/`.jad`, capture screenshots (`screenshot`), inject keys (`key`), and inspect `serial.log`.
* For interactive testing with a window and audio, use `./run-e51.sh`.

## 2. Workspace structure
* `qembian/`: Symbian / S60 3rd emulator (Nokia E51).
* `resygram/`: J2ME Telegram client.
* `discord/Discofi/`: J2ME Discord client (SymCord).
* `stube/`: J2ME YouTube client + HTTP proxy in `stube/proxy/`.
* `symtimer/`, `symfeed/`, `sym2fa/`, `snake/`: J2ME utilities and games.
* `notihelper/`, `sydb/`, `taskadmin/`: native Symbian C++ binaries.
* `symtheme/`: web-based S60 theme generator.

## 3. Build and release rules
* Each subproject has its own Git repository and workflow in `.github/workflows/`.
* Bump the project version when preparing a new release and verify the local build before pushing, testing with Qembian.

## 4. Documentation
Do not hardcode personal information, and keep READMEs concise and easy to understand without unnecessary details.
