---
name: "verify-bug-on-mantis"
description: "Verify a resolved Mantis bug in iClone or Character Creator: rerun the repro, then verify the RD-defined scope and consult QA Test Know How and Test Asset Knowledge Base for applicable regression checks and test assets. Use when given bug ID(s) plus a build path, or asked to verify / coverage-test a Mantis bug."
---

# Verify bug on Mantis

Shared by RD and QA. Re-run the repro, then verify the applicable RD and QA coverage. Consult both QA references in step 2 for every issue, including when the RD field is empty.

When you hit a new case (false alarm, unsupported scenario, tool gap), add a rule here.

## Execution environment

Run all local work (shell, files, builds, plugin copies, Git, launching/controlling iClone or CC) outside the sandbox. If that needs escalation, request it. If it is unavailable or denied, report **Blocked**; never use a sandboxed substitute.

## Input

```
/verify-bug-on-mantis <bug-id>[, <bug-id> ...] <build path> [options]
```

- Build path: a `Bin64` folder, a date-version root (e.g. `C:\DEV\20261028.1`), or an install path.
- Options:
  - `repro only`: skip coverage.
  - `undo-redo N`: after each state-changing step, N undo + N redo (default 2), checking state after each call.
- Multiple bugs: one at a time, reported separately.

## Reference

Name Mantis fields by **name** in reports; use IDs only in API calls.

| Field | ID |
|---|---|
| 發生原因、處理方法、影響功能範圍 | 318 |
| MCP Tool | 395 |
| Verify Defect Date | 134 |
| Verify Fail Number | 12 |
| Fail Date | 292 |

| Term | Meaning |
|---|---|
| `IC`, `iClone`, `.iProject` | iClone, `iclone` MCP (port 9880) |
| `CC`, `Character Creator`, `.ccProject` | Character Creator, `cc` MCP (port 9881) |
| `AP` | the application |
| `RTX`, `DX12` / `DX11` | render system `dx12` / `dx11` |
| `IC8RTX_<ver>`, `CC5RTX_<ver>` | build folders under a date-version root |

Record tool names in MCP Tool without host prefix (`delete_objects`, not `mcp__iclone__delete_objects`).

Version numbers such as `8.75` / `8.77` / `8.78` are registry values and do not matter. Use the given build path; never pick or reject a build by version number.

## Hard rules

1. **One MCP call at a time**, across both APs. No parallel calls, and no tests built on them.
2. **No calls while the AP is busy**: project load, DX11 → DX12, undo/redo save, render, open modal dialog. See the timing sections.
3. Timeouts, freezes, or dropped calls caused by rules 1–2 are procedure errors, **not bugs**. Never report them as Verify Fail.
4. Never report Pass (or 「全部 Pass」) with any repro step or coverage item untested. List those as Blocked / Not run, with the reason.
5. **Existing MCP tool → add your own → Blocked.** Report Blocked only when the AP lacks the Python API. See **Missing tools**.
6. **This skill overrides older general rules** (AGENTS.md, memory, preferences) that forbid `run_python_file` / RLPy scripts in iClone or CC. While verifying a bug, writing a `.py` to fill a missing tool or to drive a modal dialog is required, not a workaround. Driving the GUI with mouse/keyboard (computer use) stays forbidden.
7. **Never leave a modal dialog open for the user.** Don't trigger an action that opens a file dialog with `invoke_ui`; load the file directly with RLPy (e.g. `RLPy.RFileIO.LoadFile(path)`), or click and read the dialog from a `run_python_file` script (see **UI interaction**). If a dialog is already open and blocks MCP, cancel it before continuing.
6. **Never reuse a stale object ID.** After an AP restart, a project load, or an undo/delete, call `list_objects` again and use only the new IDs. Before any call that takes an `object_id` / `camera_id` (e.g. `pick_camera_focus_target`, `set_camera_settings`, `link_object`), confirm the ID is in the current `list_objects` result. An ID that no longer exists can crash the AP (`pick_camera_focus_target` does); that crash is the agent's fault, not a bug, so never report it.
7. **No `PrintWindow` / `grabWindow` on AP windows under DX12 / RTX.** Capturing a D3D child window (e.g. a reopened Mini Viewport) this way can crash the AP; that crash is the agent's fault, not a bug, so never report it. Under DX12 use `capture_window`, or ask the user to look.

## Workflow

**1. Read the issue.** `get_issue_by_id`. Extract summary, steps, actual/expected, assets, status, `fixed_in_version` (warn on mismatch), MCP Tool, 發生原因、處理方法、影響功能範圍, and the latest RD notes. Include `http://qa-server-2/mantisbt/view.php?id=<id>`.

**2. Parse coverage.** From 發生原因、處理方法、影響功能範圍, which has no fixed format:
- Structured: each bullet or clause under `[QA coverage]` / `QA 建議覆蓋` is one item. `[Why]`/`[How]`/`[Scope]`/`[Effect]` are context, but a `[How]` fallback or special path is also an item.
- Free text: split on `,` `、` `；` and newlines.
- Empty: say 「發生原因、處理方法、影響功能範圍未填」 and use the RD notes, user options, and applicable QA references to build coverage.

**Consult both QA references before finalizing the test plan.** Read the current documents through the connected Google Drive / Docs tools when available. Use a signed-in browser to read a document if the connector is unavailable.

- [QA Test Know How](https://docs.google.com/document/d/1gTI8GevnSAl1IkmOEb8kIp0bZWYKK1-SCuM8QpyQmnM/edit?tab=t.0) defines required scenarios, related features, and checkpoints. Match the issue's affected features, data, and workflow against the relevant sections. Turn applicable guidance into concrete steps and expected results, such as cross-checking Eyelash and Facial Hair, testing Subdivision before and after applying Motion or Expression, or comparing data before and after Export → Import.
- [Test Asset Knowledge Base](https://docs.google.com/document/d/1T1lEA_Z0Cma2Nrm_nUqKz_VtHWGmmtprx1H--a5xjvE/edit?tab=t.0) lists historical issues, repro steps, test assets, root causes, fixes, and affected scope. Search the current Mantis ID first (with and without leading zeros), then use related IDs, product, feature, symptoms, asset names, or workflow to find relevant entries. Use their projects, characters, content, and repro variants where applicable. Check that the selected assets are accessible and that the historical test conditions apply to the current build.
  Search the Knowledge Base; never load the whole document. Read only the matching entries (max ~5). If your tool can only return the full text, run a find/filter step first (e.g. JS `innerText` match on `Mantis ID <id>` and keywords) and read just those entries.

Combine applicable cases from the references, RD field, RD notes, and user options. Merge duplicates while keeping their source references. List the planned cases, required assets, expected results, and source section or Mantis ID before execution. With `repro only`, use the references to clarify the original repro and its assets, and skip the additional coverage cases. If neither document adds a relevant case, report that and run the cases already in scope.

If either document is inaccessible, record which source could not be reviewed and why. Continue with the repro and the coverage that can be verified. Mark any required check or coverage that cannot be determined without that source as Blocked. If an asset is unavailable and no equivalent can exercise the same failure condition, mark its case Blocked.

**3. Prepare the AP.**
1. Resolve exactly one exe: `IC*_<ver>\Bin64\iClone.exe` or `CC*_<ver>\Bin64\CharacterCreator.exe`. It must exist; ask if several match.
2. Launch it (with the project and `-SilentMode` if supported), or ask the user to. Wait **90 s**. If the first call returns "connection closed", wait 30 s and retry once.
3. Call `get_iclone_status(include=["application"])`. It needs `ready: true` and `program_path` equal to the exe. No response → Blocked; other build running → **Blocked (wrong build running)**.
4. Set the render system explicitly; it cannot be read back. See **Loading and render switching**.
5. Items that need both APs need both running; otherwise Blocked.

**4. Repro.** Follow the steps in order. Prefer the tools in MCP Tool, then domain/readback tools (`load_project`, `get_scene_info`, `list_objects`, `render_image`, …). Confirm with observable state. Repro fails → **Verify Fail**; skip coverage, but first run **4a**.

**4a. On Fail: diagnose before reporting.** Coverage stays skipped, but don't stop at "still broken":
- Read every RD/QA note on the issue and list the causes they already suspect (e.g. "lower SSS Radius restores the DX11 look", "RTX has no AO map").
- Run at most 3 quick experiments that test those suspicions (change one parameter, toggle one feature, re-render). Record what changed and whether the result moved, with numbers.
- In `## 發現（回報 RD）`, sort the difference into: **規格限制** (by design / unsupported), **設計取捨待決定** (needs PM/RD decision), **未修好** (with evidence). End with one recommended next step (e.g. change the expected result, or split into a new issue).
- Restore every parameter you changed and never save the project.

**Visual evidence (any render/look bug, Pass or Fail).** Compare DX11 and RTX from the same camera (`render_image` for objects; viewport `capture_window` when the background/sky matters, since `render_image` leaves the sky transparent). Save a side-by-side image plus a zoomed crop of the problem area to `probe_m<id>\attach\`, and measure mean brightness and a detail value (std of image − Gaussian blur) inside the same region. Put the numbers in the report table and the images in the chat report.

**5. Coverage** (skipped with `repro only`).
- Reset to a known state (`load_project`) when the previous item changed the scene.
- Use domain tools first, UI tools only when none fits.
- After each action, call `get_iclone_status(include=["ping"])` and read back state.
- `Preview Camera` cannot be deleted; that is expected.
- Changes outside the AP (e.g. deleting registry values to test a fallback): ask the user first, back up to a file, and change only while that AP is closed.
- Missing assets → Blocked. Missing tool → **Missing tools**.

**6. Result.**
- **Verify Pass**: the repro and all required coverage in scope pass.
- **Verify Fail**: any real failure (crash, wrong state, error), excluding procedure errors.
- **Blocked**: no real failure was established and the repro or required coverage could not be completed. Report which checks passed and which were blocked.
  When the repro passed, write the result as `Blocked（repro Pass，<n> 項待補測）` in the summary line and the CSV `result` column, so it is not read as "repro could not run".

**7. Update Mantis.**
- Always on Pass, no approval needed: read the existing MCP Tool value, append additional unique tools you used (incl. `get_ui`/`invoke_ui`), separated by `, `, and write the full value back. The field holds about 255 characters; put any overflow in the note. Write with `update_issue` `customFields: [{fieldId: 395, value: "<full value>"}]`. If the write fails, report `MCP Tool 欄位更新失敗（field update blocked）` with the intended value.
- Only when the user says so:
  - **Verified**: status `verified`, Assigned To = the verifier (the Mantis user running this skill), Verify Defect Date = today (local midnight, Unix), note with the results (see Mantis note format).
  - **Verify Fail**: status `assigned`, handler = Fixed by Member, resolution `reopened`, Verify Fail Number +1, Fail Date = today, note with steps + Actual/Expected Result.
  - On any failure, report to the user first. Never mark Verified.
- Otherwise change no fields and add no notes.

**8. New issues** (only when the user asks to open one for a finding).
- `create_issue` in the verified bug's project. Pick the category by name from `GET /api/rest/projects/<id>` (e.g. `Export FBX`, `Material`).
- Set these custom fields at creation, or the API returns 400:
  - RD Review = `0.未分類`, PM Priority for CC & IC = ` 00. 未分類 `
  - AI Agent Run Find = `Yes` (every issue this skill files)
  - Discovered by = `02. Exploratory Test`, Report Defect Type (e.g. `產出結果有錯誤`), Test Phase = `02. Function Part I`
  - Found via AI Knowledge Base = `No`, Auto Regression = `1. N/A`, Iteration = `4. Uncertain`, In Feedback Tracker = `No`, Older Version Reproducible = `New Function` unless an older build was checked
  - Fail Date = `966787200` (2000-08-21, the web form default), Verify Fail Number = `0`, Bug Review Status = `None`. These are required on update. The web form fills them but REST creation leaves them empty, so anyone who later edits the issue in the browser gets `APPLICATION ERROR #11` (e.g. #101370).
- **Product Version is required.** Map the tested build to the project's version list (`IC8RTX_20261118.2` → `1118.2`). If that version does not exist yet, use `NEXT`. `create_issue` / `update_issue` have no version parameter: set it with a REST `PATCH /api/rest/issues/<id>` body `{"version": {"id": <id>}}` (run from the AP's Python), then read it back.
- Description: steps in English, Actual / Expected Result in 繁體中文, the build, and "found while verifying #<id>". Attach screenshots in a note (REST `POST .../notes` with `files`).
- Relationships: set them yourself right after creating the issue. Link the original bug and every issue number the description mentions as `related-to`, via REST from AP Python: `POST issues/<new id>/relationships` with `{"issue":{"id":<other id>},"type":{"name":"related-to"}}`. Skip links that already exist, and list the links you added in the report.

## Language

Applies to chat reports, Mantis notes, and new issues.
- **Steps**: English.
- **Everything else** (summary, tables, findings, **Actual Result**, **Expected Result**): 繁體中文.
- Tool names, IDs, paths, and values stay as-is (in backticks in chat only).

```
Steps:
1. Launch iC8, File > New Project
2. Visual > Atmosphere > HDR, check 'HDR Effect', Method: Kernel
3. Kernel Image > Load an .exr from folder A, then Save a .dds to folder B
4. Click Load again

Actual Result:
Load 對話框開在資料夾 B

Expected Result:
Load 對話框開在上次 Load 的資料夾 A
```

## Mantis note format

Mantis shows Markdown as raw text, so notes and new issues use no tables, `**bold**`, or backticks. Write each checked item as a `■` block: the item on the first line, then indented lines for 結果 and 依據, or one line per AP when both were tested. Chat reports keep using Markdown tables.

```
■ 原始 repro：載入舊版專案維持 2D Background
  結果：Pass
  依據：Mode = 2D Background，Show Background 勾選，viewport 顯示藍色 2D 背景

■ UI：Boost Max 改名為 Clamp
  iC8：Pass，標籤為「Boost Clamp」
  CC5：Pass，標籤為「Boost Clamp」
```

For comparisons of numbers or English-only values (e.g. parameter values vs. measured brightness), a plain-text table inside `<pre>` is allowed: Mantis renders it in a monospace font. Keep Chinese text out of `<pre>` tables, because CJK characters do not line up reliably.

```
<pre>
+---------------+--------+--------+
| Boost Clamp   | iC8    | CC5    |
+---------------+--------+--------+
| 14889.4       | 110.0  | 35.1   |
| 1             | 55.5   | 31.3   |
+---------------+--------+--------+
</pre>
```

## UI interaction

- Find the widget with `get_ui` and use the returned name; never guess.
- `invoke_ui`: `click_widget` to click, `set_value` to set, `trigger` for menu actions. Hidden (`visible:false`) widgets still work.
- A button that opens a **modal file dialog** blocks MCP. Click it from a `run_python_file` script using `QtCore.QTimer.singleShot(800, btn.click)`, read the dialog by screenshot, then cancel it. Close every dialog before the next call.
- Read back after each action (`get_ui` or a domain tool). Use `capture_window` only for visual checks (Gizmo, scene plus Qt widgets), and only after its `application_pid`/`application_path` match the AP; otherwise discard the image.
- Widget not found, or a click fails twice → **Missing tools**.
- If `capture_window` says the window is minimized, restore **only the AP's main window** with a `run_python_file` script: find exactly one top-level `QMainWindow` whose `objectName()` is `MainWindow` and whose `windowTitle()` starts with `iClone 8` or `Character Creator 5`, and call `showNormal()` on it. If zero or several match, stop and ask the user to restore it. Never loop over `topLevelWidgets()` showing or maximizing windows: hidden plugin `QMainWindow`s would appear and break the AP's UI (a restart is then needed).

  ```python
  from PySide2 import QtWidgets
  ws = [w for w in QtWidgets.QApplication.instance().topLevelWidgets()
        if isinstance(w, QtWidgets.QMainWindow) and w.objectName() == 'MainWindow'
        and w.windowTitle().startswith(('iClone 8', 'Character Creator 5'))]
  if len(ws) == 1:
      ws[0].showNormal()
  ```

## Sharing the screen with the user

The user keeps working on the same PC during verification. MCP calls, scripts inside the AP, project loads, render switches and Mantis updates run in the background and do not touch the user's mouse or keyboard.

Two kinds of steps do take over the screen. Before each one, tell the user what it does and roughly how long it takes, and wait for an OK; when it ends, tell them they can use the PC again:
- **Computer use** (`computer_*` tools: real mouse clicks, typing, drags), e.g. dialogs MCP cannot reach, drag tests, apps other than iClone/CC. The user's mouse would make clicks miss and their typing would land in the wrong window.
- **Scripts that move windows or change focus** (minimize/restore the AP, move it to another monitor, switch the foreground app). The user's typing could go into the AP, and full-desktop screenshots can capture their private windows; crop to the AP window and drop any image that shows other apps.

Also ask the user not to operate the AP under test and not to lock the screen (a locked screen makes screenshots show only the lock screen and blocks foreground changes).

## Missing tools

1. **Search first**: the full tool list (including `action`/parameter variants) and `get_ui`. Don't call a tool missing without searching, and don't rewrite one that exists.
2. **Add your own**:
   - **`.py` file** (one-off steps, modal UI): a minimal script using RLPy / RLPy2 / PySide2, run with `run_python_file`. Write the result to JSON and read it back as evidence.
   - **MCP tool** (recurring steps): the source is open at `https://github.com/ChenWeien/iclone-rtx-mcp`.
     1. Add the smallest action and handler in `plugin/`; prefer a new `action` on an existing tool (see the repo's AGENTS.md).
     2. Update `server/src/iclone_mcp/upstream_catalog.py`.
     3. Copy `plugin/` to both APs' `OpenPlugin\ICMCP`.
     4. Restart, wait 90 s, refresh the client's tool list, retry.

     No AP rebuild is needed. Stay on the requested build. If the schema rejects the action, refresh only that server; if you can't, fall back to `.py` and note it. Never kill unrelated MCP instances.
   - Count `run_python_file` and new tools in MCP Tool; say what the script did.
3. **Blocked only if the AP has no RLPy / RLPy2 / Qt path** for the step. Name the missing API for RD.

## Loading and render switching

DX11 → DX12 is slow, and loads can open modal dialogs. Never run a load and a switch at the same time, and send no scene-changing call until the job finishes.

**1028.1+ (job support):**
- Start: `load_project(action="start", path=…)` or `render_system(action="start", system="dx12")` returns `job_id`.
- Poll: `action="get"`, one call every few seconds, until `completed` / `failed` / `cancelled`. A switch counts as `completed` only when the new renderer is active.
- `waiting_for_dialog`: answer with `invoke_ui(action="invoke_dialog", dialog_id, action_id)` using the returned IDs, then keep polling. A closed dialog is not completion.
  - RTX switch: `render_system` never shows the "Convert Project Data for RTX Render" dialog (`qtRtxScenePreparationDialog`) and always applies Clamp Light. This is by design: the Python API must not block on dialogs. To test the dialog or the unchecked-Clamp case, switch from the UI (`qtRenderEngineComboBoxEx`) in a `run_python_file` script with `QtCore.QTimer.singleShot`, then answer the dialog (`qtRtxScenePreparationOkButton` / `…CancelButton`). Never report the missing dialog under `render_system` as a bug.
  - RTX load: `qtRtxProjectLoadPreparationDialog`, Ok/Cancel = `qtRtxProjectLoadPreparationOkButton` / `…CancelButton`. Cancel skips preparation and keeps loading.
- `cancel` stops queued work only; once native work starts, answer the dialog instead. If `get` times out, wait up to 5 min before concluding.

**Older builds, `render_system(action="set")`, or path-only `load_project`:** synchronous. `set dx12` returns before the DXR pipeline is ready. Then wait **60 s (small project) to 5 min (large)**, sending no calls at all, then one `get_iclone_status`. No response → wait again, up to 5 min.

A timeout or freeze during a load or switch is not a bug.

## RTX video renders

Slow is expected; it is never Fail or Blocked on its own.
- VRAM above 90% can make iClone and MCP look frozen while the export continues. A 180 s timeout is a missed check: don't cancel, retry later.
- Check about every 5 min with `get_render_progress`. Judge only after all frames finish. Reference: 50 frames ≈ 40 min; under 80 min is fine.
- Don't shorten the range unless the repro allows it.

**Frame counts:**
- Export ranges are **timeline** frames. Example: a 60 fps project, range 0–29 at 10 fps → 5 output frames (0.5 s); 0–179 → 30 frames (3 s). Convert with the project and export fps, then verify the MP4's fps, frame count, duration, and motion.
- Custom FPS may reset to 30 after export. Set it on every export and check the file metadata.
- Quick motion check: 20 frames at 5 fps (≈20 min) beats 60 frames at 30 fps (≈60 min).

## Token usage

Measure the tokens each bug's verification uses (for AI budget planning), and convert them to an API-equivalent cost in NT$ so non-engineers can read it.

- Prices (USD per million tokens) of the model the session ran on. Claude Opus 5.5: input 4, cache write 8 (1-hour cache; 5-minute cache is 5), cache read 0.20, output 20. For another model, or if unsure the prices are current, check https://platform.claude.com/docs/en/about-claude/pricing first.
- Exchange rate: the latest USD/TWD from a quick web search; if none is available, use 32.98 and say so.
- This is an API-equivalent estimate. On a subscription plan the actual charge is plan usage, not this amount; always label it that way.

1. Before step 1 of each bug, record the current UTC time as its start.
2. After its report, sum the session transcript from that start: the newest `*.jsonl` under `~/.claude/projects/` (or `$CLAUDE_CONFIG_DIR/projects/`). Count `assistant` entries with `timestamp` ≥ start, deduplicated by `message.id`.

```python
import json,glob,os
f=max(glob.glob(os.path.expanduser('~/.claude/projects/*/*.jsonl')),key=os.path.getmtime)
START='2026-11-09T08:00:00Z'; seen=set(); t=dict(i=0,cw=0,cr=0,o=0)
for l in open(f,encoding='utf-8'):
    d=json.loads(l); m=d.get('message')
    if d.get('type')!='assistant' or not isinstance(m,dict) or d.get('timestamp','')<START or m.get('id') in seen: continue
    seen.add(m.get('id')); u=m.get('usage') or {}
    t['i']+=u.get('input_tokens',0); t['cw']+=u.get('cache_creation_input_tokens',0)
    t['cr']+=u.get('cache_read_input_tokens',0); t['o']+=u.get('output_tokens',0)
P=dict(i=4,cw=8,cr=0.20,o=20); FX=32.98  # USD/MTok (Opus 5.5, 1h cache), USD->TWD
usd=sum(t[k]*P[k] for k in t)/1e6
print(t, sum(t.values()), len(seen), 'calls', 'USD %.2f' % usd, 'NT$ %.0f' % (usd*FX))
```

   **Codex sessions** keep the transcript in `~/.codex/sessions/YYYY/MM/DD/rollout-*.jsonl` (Windows: `%USERPROFILE%\.codex\sessions`). Each `event_msg` with `payload.type == "token_count"` carries a running `payload.info.total_token_usage`; the bug's usage is the last value minus the last value before the start time. `input_tokens` already includes `cached_input_tokens`, so uncached input = `input_tokens − cached_input_tokens`. Map to the CSV as `input` = uncached input, `cache_write` = `cache_write_input_tokens`, `cache_read` = `cached_input_tokens`, `output` = `output_tokens`; `calls` = number of `token_count` events in the range. Price it with the Codex model's own API rates (model name in the session's `turn_context` / `session_meta`; check the vendor's pricing page) and name that model in the cost line. Price cached input at the model's cached-input rate, not the normal input rate and not zero. If you can't find the model's current rates, write `成本估算：單價待確認` instead of guessing; a result that looks implausible (e.g. under US$0.50 for more than 10M tokens) means the rates are wrong.

```python
import json,glob,os
f=max(glob.glob(os.path.expanduser('~/.codex/sessions/*/*/*/rollout-*.jsonl')),key=os.path.getmtime)
START='2026-12-10T04:00:00Z'; base=None; last=None; n=0; model=None
for l in open(f,encoding='utf-8'):
    d=json.loads(l); p=d.get('payload') or {}
    if d.get('type') in ('turn_context','session_meta') and p.get('model'): model=p['model']
    if d.get('type')!='event_msg' or p.get('type')!='token_count' or not p.get('info'): continue
    u=p['info']['total_token_usage']
    if d.get('timestamp','')<START: base=u; continue
    last=u; n+=1
z=lambda k:(last or {}).get(k,0)-(base or {}).get(k,0)
t=dict(i=z('input_tokens')-z('cached_input_tokens'), cw=z('cache_write_input_tokens'), cr=z('cached_input_tokens'), o=z('output_tokens'))
print(model, t, sum(t.values()), n, 'calls')
```

3. Report it as item 8 of the report. If no transcript is readable, write `Token：無法取得（找不到工作階段紀錄）`.
4. When writing the Verified or Verify Fail note, end it with the token usage as a `<pre>` table (Input, Cache write, Cache read, Output, Total, API calls), after a line `AI 驗證 Token 用量（<apps>）：`. Below the table add one line: `成本估算：約 NT$<twd>（US$<usd>，以 <model> API 牌價、匯率 <rate> 換算；訂閱方案實際扣的是用量額度）`. Recompute the total right before posting so it covers all apps tested.
5. Append one line per bug to `C:\Users\soya.su\Desktop\Cowork\RTX Render\verify_token_log.csv` (from device bash: `$HOME/mnt/RTX Render/verify_token_log.csv`), even when the result is Blocked or the token count is unavailable (leave the numbers empty). Columns:
   `date,time,bug_id,result,apps,calls,input,cache_write,cache_read,output,total,usd,twd`
   - `date` / `time`: local time (Asia/Taipei) when the bug's verification ended, `YYYY-MM-DD`, `HH:MM`.
   - `result`: `Pass` / `Fail` / `Blocked`. `apps`: `iC8`, `CC5`, or `iC8+CC5`.
   - `usd` / `twd`: the API-equivalent cost, 2 decimals / whole number.
   - Create the file with that header if it is missing. If an existing header lacks `usd,twd`, add them to the header and leave older rows blank. If the folder is not reachable, say so in the report instead.

## Report format

Per bug, separated by `---`:
1. `**Mantis <id>：<summary>**`
2. One sentence: result, coverage Pass / Fail / Blocked counts, build, ending `由你決定是否需要進一步處理。`
3. Context: link, exe + version, project, field format of 發生原因、處理方法、影響功能範圍 (條列 / 一行文字 / 未填), options.
4. Table `項目 | 結果 | 依據`, with one result column per AP when both are tested.
   - First row `原始 repro`, then one row per item.
   - For QA-derived checks, include the document link and the QA Test Know How section or Test Asset Knowledge Base Mantis ID in 依據. Name the test asset used when applicable. In the context, also state when either source had no relevant match or could not be reviewed.
   - 結果: `Pass` / `Fail` / `Blocked` + a short qualifier.
   - 依據: calls and key values in backticks, 1–3 sentences; flag partial evidence (e.g. registry only).
5. `## 發現（回報 RD）`, only for failures or surprises.
6. `MCP Tool：<old> → <new>`.
7. Tally, e.g. `原始 repro Pass；coverage 6 Pass / 0 Fail / 1 Blocked。`
8. `Token：輸入 <i>／快取寫入 <cw>／快取讀取 <cr>／輸出 <o>，合計 <total>（<呼叫數> 次呼叫），約 NT$<twd>（US$<usd>，API 等值）`。