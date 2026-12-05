# How to Run Yogurt (Local Dev Setup)

## 1. Quick Start (Run Yogurt)
Make sure any previous Yogurt window is closed first (`Ctrl+Q`, or right-click the Yogurt tray icon → **Quit**) so you don't hit a profile lock error.

- **From PowerShell:**
  ```powershell
  cmd.exe /c "d:\open_source_projects\yogurt-venv\run-dev.cmd"
  ```
- **From Command Prompt (`cmd.exe`):**
  ```bat
  d:\open_source_projects\yogurt-venv\run-dev.cmd
  ```

This automatically uses:
- The isolated Node `24.23.0` + `pnpm 10.7.0` + Rust + Vulkan SDK (`C:\VulkanSDK\1.4.363.0`) toolchain in `d:\open_source_projects\yogurt-venv`
- The isolated dev profile `C:\Users\obari\AppData\Local\yogurt-dev` (`YOGURT_USER_DATA`)
- `ELECTRON_RUN_AS_NODE` cleared (prevents IDE terminal crashes)

---

## 2. Where Live Transcription Appears
When you start a recording in Yogurt, the note opens on **My notes** by default.
- Click the **`Transcript`** tab at the top of the note to watch live transcription stream in real time.

---

## 3. Tips for Arabic + English Technical Calls
1. **Spoken language:** Keep **Spoken language** set to **`Arabic`** (already configured in `Settings → Recording & notes → Language`, or pick it from the footer bar of a note).
2. **Custom technical words:** Add English terms you use often (`Docker`, `algorithms`, `Kubernetes`, `API`, etc.) under **Settings → Recording & notes → Language → Custom words**. Yogurt passes these to Whisper's prompt so they appear in English instead of Arabic transliteration.
3. **Summary setting:** Keep **Summary** (near the top of **Settings → Recording & notes**, right under **Transcribe**) set to **`Manually`** until Ollama/API support is wired in, so stopping a call never freezes trying to load the local GGUF.

---

## 4. Running Dev Commands Manually (Typecheck, Tests, Build)
In **PowerShell**, script execution policy blocks `pnpm.ps1`, so activate the venv and use `pnpm.cmd`:
```powershell
. d:\open_source_projects\yogurt-venv\activate.ps1
cd d:\open_source_projects\yogurt
pnpm.cmd -C app typecheck
pnpm.cmd test
pnpm.cmd -C app native     # only needed if C++/Rust helper code changes
```
*(In `cmd.exe`, run `call d:\open_source_projects\yogurt-venv\activate.cmd` then normal `pnpm ...`.)*

---

## 5. Checking Ollama (Used for Copilot AI in Upcoming Phases)
Verify Ollama is running locally:
```powershell
curl.exe http://localhost:11434/api/tags
```
*(If not running, start the Ollama app or `ollama serve`.)*
