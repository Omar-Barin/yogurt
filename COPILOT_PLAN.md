# Live Meeting Copilot Mod for Yogurt — Step-by-Step Implementation Plan

## Goal
Modify this fork of `frigadehq/yogurt` so a user can attach a reference document (e.g., a Q3 sales report) before a call, have the app monitor Yogurt's live transcript for questions during the meeting, and automatically display a concise, report-grounded answer inside a small always-on-top floating HUD window—without breaking any existing Yogurt recording or note-taking features.

---

## Strict Operating Rules for the AI Coding Agent
1. **One phase at a time:** Execute ONLY the currently requested phase. Do NOT write code for future phases until the user explicitly confirms the current phase's Verification Test passed.
2. **Inspect before editing:** Do not guess file paths or architecture. Always read the relevant files in `app/` and root config files first.
3. **Keep changes isolated:** Put all new copilot logic inside a dedicated module/folder (e.g., `app/src/copilot/` or matching the repo's existing structure) with minimal hooks into existing Yogurt files.
4. **Preserve baseline behavior:** Existing Yogurt recording, live transcription, note saving, and Ask Q&A must continue working normally.
5. **Plain-English handoff:** At the end of every phase, tell the user:
   - What files were created or changed (brief summary).
   - The exact command to run/restart the app.
   - The exact steps to run that phase's Verification Test.

---

## Phase 0: Reconnaissance & Clean Baseline Run
**Goal:** Confirm the forked repo builds and runs locally untouched, and map the exact integration points in the codebase.

### Tasks for AI
1. Check `.nvmrc`, `package.json`, `pnpm-workspace.yaml`, and `CONTRIBUTING.md` (or `docs/`) to determine exact Node/pnpm versions and dev launch commands.
2. Guide the user (or run if permitted) to install dependencies and launch the desktop app in dev mode.
3. Inspect the codebase (`app/`) without modifying any files and produce a short **Architecture Map** appended to the bottom of this file identifying:
   - Where Electron `BrowserWindow` instances are created and managed (main process).
   - Where IPC channels between main and renderer processes are registered.
   - Where live transcript chunks are emitted/stored during an active recording.
   - Where the existing "Ask" / `llama.cpp` inference pipeline lives.
   - Where UI settings or per-meeting controls live.

### Verification Test (Human)
- Run the dev launch command.
- Yogurt opens normally.
- Start a short 10-second mic recording, say two sentences, and confirm live transcription still appears.
- Review the Architecture Map the AI generated.

### Pass Criteria
- App launches with zero new errors, live transcription works, and all 5 integration points are identified. **STOP and wait for user confirmation.**

---

## Phase 1: Floating Mini-HUD Window (Mock Data Only)
**Goal:** Create a small, frameless, always-on-top floating Electron window that displays short answer cards and can be toggled on/off.

### Tasks for AI
1. Create a new `CopilotHudWindow` controller in the Electron main process:
   - Small compact size (e.g., ~360x160 px, resizable/draggable), `alwaysOnTop: true`, `skipTaskbar: true`, frameless with a clean dark translucent card UI.
   - Enable `win.setContentProtection(true)` to hide the HUD from standard screen-sharing tools (note: behavior can vary by OS/capture method, so keep a toggle in settings).
   - Provide a minimal HUD renderer view showing:
     - Status pill (`Listening` / `Thinking...` / `Paused`).
     - Detected question (1 muted line).
     - Answer text (max 3–4 crisp bullet/short lines).
     - Small `Close` and `Clear` buttons.
2. Wire an IPC trigger and a simple button or menu/shortcut (e.g., `Ctrl+Shift+H` / `Cmd+Shift+H`) to open/close the HUD and send a hardcoded test card ("Q: What were Q3 sales? / A: $4.2M, up 14% YoY — test mock").

### Verification Test (Human)
1. Launch Yogurt and press the HUD toggle shortcut/button.
2. Confirm the tiny HUD window floats on top when you click into another app (like a browser or Zoom/Meet).
3. Trigger the mock card and verify the text updates cleanly and is easy to glance at.
4. Test screen-sharing your screen (e.g., in a private Meet/Zoom/Discord preview) to check whether the HUD stays hidden on your OS.

### Pass Criteria
- HUD opens, floats over other windows, displays the mock answer cleanly, and closes without crashing Yogurt. **STOP and wait for user confirmation.**

---

## Phase 2: Reference Report Loader (Document Context Store)
**Goal:** Allow the user to attach one or more reference files (reports) before or during a meeting and extract their text cleanly into memory.

### Tasks for AI
1. Build a `ContextStore` module in the copilot folder that:
   - Accepts `.txt`, `.md`, and `.csv` natively, plus `.pdf` (using a lightweight Node PDF text extractor compatible with Electron).
   - Parses and stores extracted text cleanly with filename metadata and character/token count.
   - Handles large documents gracefully: if the text exceeds a safe context budget (e.g., ~25,000 characters), split it into overlapping chunks with a simple keyword/BM25-style retriever so only the most relevant excerpts are passed to the LLM; if small, pass the whole document directly.
2. Add a minimal UI control in Yogurt (e.g., a "Copilot Context" button/panel in the meeting view or toolbar) to:
   - Attach/replace/clear reference file(s).
   - Show loaded file name(s) and word/character count.
   - Include a "Test Search" input (dev/debug only for this phase) that displays the top matching snippet from the loaded file.

### Verification Test (Human)
1. Create a sample file called `q3_sales.txt` (or use a real PDF/CSV report) containing fake numbers like `"Q3 total revenue was $4.2M. North region led with $1.8M. Churn dropped to 2.1%."`
2. Attach the file in Yogurt's Copilot Context panel.
3. Confirm the filename and word count appear.
4. Type `"Q3 revenue"` into the debug test box and confirm it pulls the exact matching text from the file.

### Pass Criteria
- `.txt` and `.pdf` (or `.csv`) files load cleanly and return accurate text snippets without freezing the UI. **STOP and wait for user confirmation.**

---

## Phase 3: Live Transcript Hook & Question Detector (Dry-Run Mode)
**Goal:** Tap into Yogurt's live transcript stream and reliably detect when a question is asked, without spamming triggers.

### Tasks for AI
1. Subscribe to Yogurt's live transcript event stream (read-only tap—do not alter how Yogurt saves transcripts).
2. Maintain a rolling buffer of the last 45–60 seconds of transcript text (with speaker labels if available).
3. Implement a lightweight, fast `QuestionDetector` with two layers:
   - **Fast rule filter:** Triggers when a completed utterance ends with `?` OR starts/contains strong question/request phrasing (`what`, `how much`, `how many`, `why`, `when`, `can you check`, `do we have`, `what were`, `tell me about`, etc.) and has at least 4 words.
   - **Anti-spam controls:**
     - Debounce/wait ~1.2 seconds of speech pause (or utterance finalization) so partial sentences do not trigger early.
     - Cooldown timer (default 8 seconds) between auto-triggers.
     - Duplicate check so the same question does not re-trigger twice.
4. Connect the detector to the Phase 1 HUD in **Dry-Run Mode**: whenever a question is detected, show `"Detected Question: <text>"` in the HUD (do not call the LLM yet).
5. Also add a **Manual Trigger Hotkey** (e.g., `Ctrl+Shift+Space`) that immediately grabs the last 20 seconds of transcript regardless of whether the detector caught a question.

### Verification Test (Human)
1. Start a live recording in Yogurt with the HUD open.
2. Speak 3 normal statements (e.g., *"Let's review the agenda today. Everything looks on track."*). Confirm the HUD does NOT trigger.
3. Ask a clear question aloud (e.g., *"What were our Q3 sales in the North region?"*). Confirm the HUD displays the detected question within a few seconds.
4. Press the manual trigger hotkey after making a statement and confirm the HUD captures the last ~20 seconds of speech.

### Pass Criteria
- Normal chatter stays quiet; spoken questions appear in the HUD reliably; manual hotkey works on demand. **STOP and wait for user confirmation.**

---

## Phase 4: Answer Engine (Grounded Report Q&A → HUD)
**Goal:** Send the detected question + rolling conversation context + attached report to an LLM and display a fast, accurate, concise answer in the HUD.

### Tasks for AI
1. Create an `AnswerProvider` interface with two selectable backends in Copilot Settings:
   - **Option A — Local (Yogurt's existing `llama.cpp`):** Zero external API calls, fully private.
   - **Option B — Fast Cloud API (OpenAI-compatible endpoint + API key + model name):** Optional toggle for ultra-low latency (1–2 seconds) during live meetings where local hardware may lag.
2. Build a strict, anti-hallucination system prompt:
   - Input: Attached report (or top retrieved chunks) + last ~30 seconds of meeting transcript + detected question.
   - Rules:
     - Answer ONLY using facts explicitly present in the attached report.
     - Keep answers ultra-scannable: 1 to 3 short bullet points or 1 direct sentence (under 40 words) with exact numbers/dates bolded.
     - If the report does NOT contain the answer, respond strictly with `SKIP` (and suppress updating the HUD on auto-triggers, or display `"Not found in report"` on manual hotkey triggers).
3. Wire Phase 3 (Question Detector + Manual Hotkey) → Phase 4 (Answer Engine) → Phase 1 (HUD):
   - Show `Thinking...` in the HUD while generating.
   - Stream or display the final answer card cleanly and log latency (ms) in the console for tuning.

### Verification Test (Human)
1. Attach `q3_sales.txt` from Phase 2.
2. Start a recording, open the HUD, and ask aloud: *"What were Q3 sales and how did the North region do?"*
3. Confirm the HUD switches to `Thinking...` and then displays the exact `$4.2M` and `$1.8M` figures concisely.
4. Ask an unrelated question NOT in the report (e.g., *"What is the weather in Tokyo?"*). Confirm the HUD either ignores it cleanly or says `"Not found in report"` instead of hallucinating.
5. Check response speed; if local `llama.cpp` feels too slow on your hardware, test switching to the Fast Cloud API option in settings.

### Pass Criteria
- Accurate numbers appear from the report in short, glanceable form; out-of-scope questions do not hallucinate. **STOP and wait for user confirmation.**

---

## Phase 5: Meeting Polish & End-to-End Rehearsal
**Goal:** Make the copilot safe and practical for a real call.

### Tasks for AI
1. Add quick controls directly on the HUD or tray/toolbar:
   - **Pause / Resume Copilot** toggle (stops auto-triggers without stopping Yogurt's recording).
   - **Answer History arrows (`Prev` / `Next`)** inside the HUD so the user can glance back at the last 5 answers if a new one overwrites it.
   - **Latency & Provider badge** (subtle footer showing `Local` or `API` + response time).
2. Ensure clean teardown: when a Yogurt recording stops, pause the copilot listener cleanly without memory leaks or orphaned HUD windows on app quit.
3. Verify `pnpm build` (or the repo's production check/typecheck script) passes without TypeScript or lint errors.

### Verification Test (Human)
1. Play a 3-minute recorded/YouTube business call (or have a friend call you on Meet/Zoom) while a sample report is loaded.
2. Have the other person ask 2 questions covered by the report and 1 question not covered.
3. Verify:
   - Both covered questions pop up accurately while you stay on the call window.
   - You can click `Prev` to re-read the first answer.
   - Clicking `Pause` stops new popups while Yogurt keeps recording your meeting notes normally.
   - Closing Yogurt exits cleanly with no lingering background windows.

### Pass Criteria
- Clean build, smooth end-to-end call rehearsal, and normal Yogurt note-taking remains intact.

---

## Architecture Map (To Be Filled by AI in Phase 0)
- **Window management:**
  - Main window (`win`): `createWindow()` in `app/src/main/index.ts` (L183–236), lifecycle/hide-to-tray via `keepMainWindow()` and `closeAction()` in `app/src/main/mainWindow.ts` (L8–45), bounds via `app/src/main/windowState.ts`, chrome via `app/src/main/windowChrome.ts`.
  - Floating recording pill (`#widget`): `createWidget()` / `createWindow()` in `app/src/main/widget.ts` (L30–50, L67–319), UI in `app/src/renderer/src/windows/Widget.tsx`.
  - Floating prompt cards (`#prompt`): `createPrompts()` / `createCard()` in `app/src/main/prompts.ts` (L15–37, L43–161), UI in `app/src/renderer/src/windows/Prompt.tsx`.
  - Shared floating helpers: `floatOverFullScreen()` and `floatingType()` in `app/src/main/float.ts` (L7–19) (`panel` on macOS, `toolbar` on Windows).
  - Renderer hash router: `app/src/renderer/src/main.tsx` (L17–19) switches between `Prompt` (`#prompt`), `Widget` (`#widget`), and `App` (default). Note: `app/electron.vite.config.ts` (L25–31) sets strict production CSP (`connect-src 'self'`), so any Phase 4 external HTTP requests must run in the main process (or adjust CSP).
- **IPC bridge:**
  - Preload surface (`window.yogurt`): `app/src/preload/index.ts` (L11–381) exposes typed `YogurtApi` (`app/src/shared/types.ts` L36+) via `contextBridge.exposeInMainWorld('yogurt', api)`.
  - Main-process `ipcMain.handle` / `ipcMain.on` registrations: core channels in `app/src/main/index.ts` (`meetings:*`, `transcript:*`, `notes:*`, `conversations:*`, `chat:*`, `audio:*`, `calendar:*`, `models:*`, `setup:*`, `voices:*`, `nav:*`, `pre-call:*`), plus module-scoped IPC in `app/src/main/widget.ts` (`widget:*`), `app/src/main/prompts.ts` (`prompt:*`), `app/src/main/preferences.ts` (`settings:*`, `onboarding:*`, `permissions:*`), `app/src/main/appMenu.ts` (`sidebar:*`), and feature IPC modules (`mics.ts`, `share.ts`, `foldersIpc.ts`, `searchIpc.ts`, `backupIpc.ts`, `autoExportIpc.ts`, `audioUploadIpc.ts`, `granolaIpc.ts`, `companion/ipc.ts`, `rendererErrors.ts`).
  - Push updates: `win?.webContents.send(...)` in `app/src/main/index.ts` and `BrowserWindow.getAllWindows()` (`broadcast()`) in `app/src/main/widget.ts` (L61).
- **Live transcript stream:**
  - Capture & ASR wiring: `hookTranscription()` in `app/src/main/asr/index.ts` (L200–650) connects `onCaptureStart` (`app/src/main/capture.ts`) and meeting lifecycle (`onMeetingStart` / `onMeetingStop` in `app/src/main/meeting.ts`) to `createPipeline()` in `app/src/main/asr/pipeline.ts` (L26–302).
  - Storage & emission: `createPipeline()` persists finalized lines via `p.save(segs)` → `store.addSegments(segs)` (SQLite in `app/src/main/store.ts`), emits finalized segments via `p.emit(seg)` (`pipeline.ts` L116–122), and emits live in-progress text via `p.emitPartial(part)` (`pipeline.ts` L93–98).
  - Main → Renderer delivery: `app/src/main/index.ts` (L833–840) enriches segments with `speakerColor` and sends `'transcript:segment'` and `'transcript:partial'` to `win?.webContents` and `sendWidgetTranscript` (`widget.transcript`); `transcript:get` (L859–866) reads saved segments from `store.segments()`.
  - Preload/UI listeners: `window.yogurt.transcript.onSegment` / `onPartial` / `onSpeakers` / `get` (`app/src/preload/index.ts` L116–140), used in `app/src/renderer/src/components/Transcript.tsx`, `Note.tsx` (L104–107), and `windows/Widget.tsx`.
- **LLM / Ask pipeline:**
  - Inference worker (`node-llama-cpp`): `app/src/engine/worker.ts` → `app/src/engine/handler.ts` → `createLlm()` in `app/src/engine/llm.ts` (L25–278), spawned as an Electron `utilityProcess` by `UtilityEngine` in `app/src/main/engine.ts` (L72–304) using `app/src/shared/engine-protocol.ts`.
  - Model & queue management: `createNotesModel()` in `app/src/main/notes/model.ts` (L30–107) coordinates with `createQueue()` in `app/src/main/notes/queue.ts` (`'chat'` jobs take priority while respecting recording/backlog constraints).
  - Ask / Q&A orchestration: `hookConversations()` in `app/src/main/library/conversations.ts` (L56–352, wired to `conversations:*` and `chat:*` IPC in `index.ts` L1113–1175) delegates single-meeting Q&A to `ask()` in `app/src/main/chat.ts` (with `chatContext()` windowing) and cross-meeting/agent Q&A to `retrieve()` (`app/src/main/library/retrieve.ts`) and `runAgent()` (`app/src/main/library/agent.ts`).
- **UI settings / meeting toolbar:**
  - Settings storage & IPC: `Settings` type, `loadSettings()`, `updateSettings()` in `app/src/main/settings.ts` (saved to `<userData>/settings.json`); IPC handlers in `hookPreferences()` (`app/src/main/preferences.ts` L22–241); preload bridge `window.yogurt.settings.*` (`app/src/preload/index.ts` L315–339).
  - Settings UI & shortcuts: `app/src/renderer/src/screens/Settings.tsx` + `app/src/renderer/src/settingsSections.ts` + `app/src/shared/routes.ts` (`general`, `notifications`, `recording`, `connections`, `storage`, `beta`); app menu accelerators in `app/src/main/appMenu.ts` and renderer shortcuts in `app/src/renderer/src/components/Shortcuts.tsx` / `keys.ts`.
  - Per-meeting controls & toolbar: `app/src/renderer/src/screens/Note.tsx` — top bar menu (`note-topbar` / `NoteMenu`, L401–406), header recording controls (`note-header-actions` with `MicToggle`, pause/resume/stop `RecordingAction`, `ShareMenu`, L416–448), view tabs & `transcriptToolbar` portal (`note-primary-tabs`, L459–480), and footer bar (`note-footer-bar` with `MicMenu`, `SpokenMenu`, and `<Ask />` from `app/src/renderer/src/components/Chat.tsx`, L540–554).