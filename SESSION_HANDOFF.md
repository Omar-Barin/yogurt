# Yogurt Live Meeting Copilot — Session Handoff Context

> Feed this file + `COPILOT_PLAN.md` to a new AI chat so it has complete, accurate context without redoing reconnaissance or breaking quota/environment rules.

---

## 1. Current Phase & Status
- **Active Plan:** `d:\open_source_projects\yogurt\COPILOT_PLAN.md`
- **Current Phase:** **Phase 0 (Reconnaissance & Clean Baseline Run) — setup complete, awaiting human verification of GPU Arabic+English live transcription.**
- **Strict Rule:** Do **NOT** start Phase 1 (do not write copilot feature code) until the user explicitly confirms **Phase 0 passed**!

---

## 2. Repository & Git State
- **Repo Path:** `d:\open_source_projects\yogurt`
- **Remote / Branch:** `origin` = `https://github.com/Omar-Barin/yogurt.git`, branch `main` at commit `369c79c` (`Sidebar: cleaner folder rows`, Yogurt `0.3.110`).
- **Code Changes Made So Far:** **NONE.** Zero tracked files in `app/` or `packages/` were modified.
  - Untracked files added: `COPILOT_PLAN.md` (Architecture Map filled in lines 173–196), `SESSION_HANDOFF.md`, and `HOW_TO_RUN.md`.
  - Gitignored build artifacts generated: `node_modules/`, `app/resources/bin/`, `app/resources/vad/`, `app/resources/dict/`, `app/native/.whisper-build/`, `app/out/`.

---

## 3. Machine, Environment & Isolated Venv
- **OS & Hardware:** Windows 10/11 x64
  - **CPU:** AMD Ryzen 5 PRO 4650G (12 threads)
  - **RAM:** 15.9 GB (~17 GB reported by Node `os.totalmem()`)
  - **GPU:** NVIDIA GeForce RTX 5060 Ti (16,311 MiB VRAM)
- **System Prerequisites Installed:**
  - Visual Studio Build Tools 2022 (`17.14.31`) with MSVC C++ (`19.44`) & Windows SDK (`10.0.26100.0`)
  - `cmake` `4.3.1` (`C:\msys64\mingw64\bin\cmake.exe` — defaults to `Ninja`, so `CMAKE_GENERATOR="Visual Studio 17 2022"` MUST be set when building native C++ targets!)
  - Vulkan SDK `1.4.363.0` installed at `C:\VulkanSDK\1.4.363.0` (`VULKAN_SDK` set at Machine level; also exported in venv activation scripts)
- **Isolated Dev Venv (`d:\open_source_projects\yogurt-venv`):**
  - Node.js `v24.23.0` (`yogurt-venv\node`)
  - `pnpm` `10.7.0` (isolated `pnpm-store` in `yogurt-venv\pnpm-store`)
  - `rustup` `1.29.3` with toolchains `1.90.0-x86_64-pc-windows-msvc` & `1.88.0-x86_64-pc-windows-msvc` (`RUSTUP_HOME=yogurt-venv\rustup`, `CARGO_HOME=yogurt-venv\cargo`)
  - Helper scripts: `activate.cmd`, `activate.ps1`, `run-dev.cmd`
  - **Gotcha #1 (PowerShell Execution Policy):** PowerShell blocks `.ps1` shims like `pnpm.ps1`, so invoke `pnpm.cmd` in PowerShell (or run via `cmd.exe /c "d:\open_source_projects\yogurt-venv\run-dev.cmd"`).
  - **Gotcha #2 (`ELECTRON_RUN_AS_NODE=1`):** Electron-based IDEs/terminals inherit `ELECTRON_RUN_AS_NODE=1`, which causes `import { BrowserWindow } from "electron"` to fail. Both `activate.cmd` and `activate.ps1` explicitly clear `ELECTRON_RUN_AS_NODE`.
- **Native Binaries Built (`app/resources/bin/`):**
  - `yogurt-audio.exe`, `yogurt-system.exe`, `yogurt-mcp.exe`
  - `whisper-server.exe` + `parakeet-server.exe` compiled **with Vulkan GPU enabled** (`ggml-vulkan.dll`, `43.49 MB`)
  - Benchmarked `ggml-large-v3-turbo-q5_0.bin` on `Vulkan0` (`RTX 5060 Ti`): **`rtf: 0.053`** (~19x faster than real-time).

---

## 4. Baseline Checks Observed (Untouched Codebase)
- `pnpm.cmd -C app typecheck`: **Passed** (0 errors).
- `pnpm.cmd test`:
  - `packages/picker`: **4/4 files passed (82/82 tests)**.
  - `app`: **358 passed, 6 skipped, 2 failed** out of 366 files (**4,565 passed, 62 skipped, 2 failed** out of 4,629 tests):
    - `app/test/models.test.ts` (L78): `EPERM: operation not permitted, symlink` (standard Windows non-Developer-Mode symlink restriction).
    - `app/test/systemCerts.test.ts` (L34): `expected 423 to be 986` (`tls.getCACertificates('default')` count under Node `v24.23.0` on Windows).

---

## 5. Dev Profile, Models & Quota Constraints
- **User Quota Constraint:** **Do NOT download any single item > 5 GB without asking the user first!** User wanted total extra downloads kept under ~4 GB and wants to reuse existing local Ollama models rather than downloading Yogurt's `5.15 GB` (`gemma-4-e4b`) or `14.44 GB` (`gemma-4-26b-a4b`) GGUFs.
- **Dev Profile Path:** `YOGURT_USER_DATA=C:\Users\obari\AppData\Local\yogurt-dev`
- **Models Downloaded (`~1.56 GB` total in `yogurt-dev\models`):**
  - `asr\ggml-parakeet-tdt-0.6b-v3-q8_0.bin` (`637.78 MB`) + `.ok`
  - `asr\ggml-large-v3-turbo-q5_0.bin` (`547.45 MB`) + `.ok`
  - `asr\ggml-base-q5_1.bin` (`56.94 MB`) + `.ok`
  - `embed\embeddinggemma-300M-Q8_0.gguf` (`318.14 MB`) + `.ok`
  - *(Note: `asr\ggml-small-q5_1.bin.part` `12.5 MB` is a leftover partial from before Vulkan was built; once `large-v3-turbo` finishes GPU speed check it won't be needed.)*
- **Ollama & LLM Workaround State:**
  - **Ollama is installed and running on `http://localhost:11434`** with models: `gemma4:e4b`, `qwen3.5:9b`, `omar-architect:latest`.
  - To stop `SetupController` (`app/src/main/setup.ts`) from automatically downloading `gemma-4-e4b` (`5.15 GB`) or `gemma-4-26b-a4b` (`14.44 GB`):
    1. `settings.json` has `"notesUpgradeSkipped": true`.
    2. `models\llm\gemma-4-E4B_q4_0-it.gguf` (+ `.ok`) is an NTFS hardlink to Ollama's `9.16 GB` blob (`C:\Users\obari\.ollama\models\blobs\sha256-4c27e0f5...`).
  - **Known incompatibility discovered:** `node-llama-cpp` **cannot** load Ollama's `gemma4:e4b` blob directly (`llama_model_load: wrong number of tensors; expected 2131, got 720`).
  - Therefore, `"summaryTiming": "manual"` is set in `C:\Users\obari\AppData\Local\yogurt-dev\settings.json` so stopping a recording does not freeze/retry loading that GGUF in `node-llama-cpp`.
- **Current `settings.json` keys:** `notesUpgradeSkipped: true`, `introSeen: true`, `welcomed: true`, `spoken: "ar"`, `summaryTiming: "manual"`, `asrReread: [...]`.

---

## 6. User Requirements & Preferences Captured for Upcoming Phases
1. **Language / Speech-to-Text:**
   - Calls are primarily in **Arabic (Egyptian dialect)** mixed with **English technical terms** (`Docker`, `algorithms`, `Kubernetes`, etc.).
   - `"spoken": "ar"` is enabled so `whisper-large-v3-turbo` on RTX 5060 Ti (Vulkan) handles Arabic + English rather than Parakeet (which only knows 25 European languages).
   - User should add common English tech terms to **Custom words / Jargon** (`Settings → Recording & notes → Language → Custom words`), which `app/src/main/vocab.ts` feeds into Whisper's `--prompt`.
2. **AI Provider Choice (Option A — Ollama + Custom API):**
   - User chose **Option A**: **no** new 5+ GB GGUF downloads; wants to use **local Ollama (`gemma4:e4b` / `qwen3.5:9b` at `http://localhost:11434/v1`) OR any OpenAI-compatible API** (for cloud speed when needed).
   - **Action item to clarify when starting Phase 1 / Phase 4:** Confirm whether the user only wants this provider selector in the **Copilot Answer Engine (Phase 4)** or *also* wants a lightweight adapter so Yogurt's built-in **Summary / Ask** buttons (`app/src/main/engine.ts`) can route through Ollama / OpenAI-compatible APIs instead of failing on the incompatible Ollama hardlink.
3. **Architecture Map:** Already documented in `COPILOT_PLAN.md` (L173–196). Key note: `app/electron.vite.config.ts` sets strict production CSP (`connect-src 'self'`), so all Ollama / external API HTTP requests must run in the **Electron main process** (`app/src/main/...`).

---

## 7. Immediate Next Steps
1. Ask the user to verify the **Phase 0 Test** with the newly rebuilt GPU `whisper-server.exe`:
   - Launch via `cmd.exe /c "d:\open_source_projects\yogurt-venv\run-dev.cmd"`.
   - Wait ~15–20s on first open for `ggml-large-v3-turbo-q5_0.bin` Vulkan speed check (`speech-speed.json` should update from `whisperTimed: false` to `whisper-large-v3-turbo-q5_0`).
   - Open a new note, click the **`Transcript`** tab, record ~10 seconds of Egyptian Arabic + English technical terms, and click **Stop** (should not freeze since `summaryTiming: "manual"`).
2. Wait for user confirmation **"Phase 0 passed"** before creating any code for **Phase 1: Floating Mini-HUD Window**.
