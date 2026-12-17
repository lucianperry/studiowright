# Google Flow & Flow Music New UI Operation Design Plan

Measured live against `https://flow.google.com/` (`bl=boq_labs-ai-sandbox-frontend_20261215.16_p0`, zh-CN locale) and `https://www.flowmusic.app/` on 2026-12-17 using StudioWright's signed-in Chrome profile (`default`).

Baseline repository: `lucianperry/studiowright` synced with upstream `umutkocak/studiowright@4f260a1` (`v0.2.13`), working on independent branch `feat/flow-new-ui`.

---

## 1. Root-Cause Summary of Breakages

Both Google Flow (`flow.google.com`) and Google Flow Music (`flowmusic.app`) underwent major UI and wire-format redesigns since upstream `v0.2.13`:

### 1.1 Google Flow (`image` and `video`)
1. **Walkthrough click shield**: Project pages open with `.walkthrough-dialog` and `.walkthrough-click-shield` blocking all pointer events until dismissed.
2. **Agent-centric prompt box**: `flow-prompt-box.is-agent-centric` replaces the old agent panel/chip. `.settings-trigger-button` is hidden in the DOM until a direct slash command (`/image`, `/video`, `/animate`) is selected. Old `AGENT_PANEL_CLOSE` (`flow-agent-panel`) and `AGENT_CHIP_ON` (`button.agent-mode-chip-checked`) no longer exist, causing `FlowPage.ready()` and `sw doctor` to time out after 60 s.
3. **Clear-button collision**: Inside direct mode, `flow-direct-command-chip` contains `button.direct-command-chip-remove` with `mat-icon` text `close`. The old `BOX_CLEAR` selector (`flow-prompt-box button:has(mat-icon:text-is('close'))`) matches this button and accidentally exits direct mode.
4. **Redesigned settings pane (`flow-prompt-box-settings`)**:
   - Mode switching (`image` / `videocam`) and video sub-mode radios (`crop_free` / `chrome_extension`) were removed from the settings pane; they are now chosen via `/image`, `/video`, and `/animate` slash commands.
   - Image aspect ratios moved from `[role='radio']` to a menu dropdown (`button.aspect-ratio-menu-trigger` -> `mat-mdc-menu-panel.aspect-ratio-menu-panel`, 14 `menuitemradio` options).
   - Because the aspect-ratio button also contains `mat-icon: arrow_drop_down`, the old `MODEL_MENU_BUTTON` (`button:has(mat-icon:text-is('arrow_drop_down'))`) clicks the aspect ratio menu instead of the model menu.
   - Credit cost text is localized (e.g. zh-CN `生成将消耗 48 个点数`), breaking the old English/European regex `_PRICE`.
5. **Model lineup changes**:
   - Image: added `🍌 Nano Banana 3` (with native `1K`/`2K` and thinking-level toggles); `Nano Banana Pro` is marked retiring Dec 22.
   - Video: `Omni 1.1 Flash`, `Veo 3.1 - Fast`, and `Veo 3.1 - Quality` were retired Dec 5. Active models are `Omni 1.2 Flash` (3–15 s slider) and `Veo 3.1 - Lite`.
6. **Toolbar upload button removed**: The old `TOOLBAR_ADD` (`xpath=//button[.//mat-icon[normalize-space()='add']][not(ancestor::flow-prompt-box)]`) now clicks the left sidebar `"All media +"` button, which creates an untitled collection instead of opening an upload menu.
7. **Media delivery wire change (`flow-content.google` and `as29s` -> `/asb/<token>`)**:
   - `/project/<pid>/edit/<media_id>` no longer calls RPC `as29s`.
   - `Zzl0ze` still loads the full project media list, but its URLs are now `https://lh3.googleusercontent.com/asb/<token>` (which returns JPEG thumbnails by default).
   - Full-resolution media uses `https://lh3.googleusercontent.com/asb/<token>=s0` (or `flow.google.com/asb/<token>=s1600-rw`) for images and `https://flow.google.com/asb/<token>=mm,18,15` (observed on `<video>.currentSrc` in edit view) for videos, alongside edit-view Download menu (`1K`/`2K`/`4K`, `270p`/`360p`/`720p`/`1080p`/`4K`) via `DownloadCatcher`.

### 1.2 Google Flow Music (`music`)
1. **Compose panel removed**: `button[aria-label='Toggle compose panel']` no longer exists. Creation moved to Producer chat plus the `+` menu (`button[aria-label='Add audio or image']` -> `Style` dialog and `Lyrics` dialog).
2. **Music model lineup and length bounds changed**:
   - Models are now `Lyria 4` (new default) and `Lyria 3.5`; `Lyria 3 Pro` is removed.
   - Duration range expanded from `1:00`–`3:00` to `0:30`–`5:00` (`input[type='range'][aria-label='Song length']`).
3. **New `op_type` values**: Generated clips now carry `op_type: "lyria__generate_song"` (and `"create_song"`), so `SONG_KINDS = {"audio__create_song"}` filters out every newly generated track.
4. **Song menu restructured (`/song/<id>`)**:
   - `Remix` is no longer a submenu (`Extend`/`Cover`/`Replace`/`Variation`/`Trim`). Clicking `Remix` attaches a Remix chip in Producer chat, and `Open in editor BETA` opens the waveform editor (`Extend`, `Make another`, section/whole-track edits).
   - `Trim` moved to top-level menu and changed from text `<input>` fields to ARIA sliders (`div[role='slider'][aria-label='Trim start']` and `Trim end`) with `button[aria-label='Save trim']`.
   - `Create video` moved from `Download -> Download video` to top-level `Create video`, opening the `"Make a video"` dialog (`Music video`, `Social video`, `Modern`, `Player`, `Simple`).
   - `Download` submenu still offers `M4A`, `MP3`, `WAV` (plus `As stems`), and `Split stems` remains top-level.

---

## 2. Redesigned Operation Plan: Google Flow (`image` & `video`)

### 2.1 Locale-Proof Selectors (`src/studiowright/flow/selectors.py`)
All selectors continue to avoid translated text and rely on component tags, classes, ARIA roles, and Material icon ligatures:

| Role | New Selector | Notes |
| --- | --- | --- |
| Walkthrough dismiss | `.walkthrough-dialog button.walkthrough-action-button` (click `.last`) | Clears `.walkthrough-click-shield` on first load |
| Page ready | `.settings-trigger-button, flow-prompt-box [contenteditable='true']` | Ready in either Agent or Direct mode |
| Slash command menu | `.cdk-overlay-pane button.direct-command-option` | Opened by typing `/` in empty composer |
| Slash option by icon | `.cdk-overlay-pane button.direct-command-option:has(mat-icon:text-is('{icon}'))` | `image`, `videocam`, `motion_blur` |
| Active direct chip | `flow-direct-command-chip` | Icon inside: `mat-icon.direct-command-chip-icon` |
| Remove direct chip | `button.direct-command-chip-remove` | Must be excluded from `BOX_CLEAR` |
| Clear prompt/attachments | `flow-prompt-box button:has(mat-icon:text-is('close')):not(.direct-command-chip-remove)` | Preserves direct mode chip |
| Settings trigger | `.settings-trigger-button` | Visible once direct mode is active |
| Settings pane | `.cdk-overlay-pane:has(flow-prompt-box-settings), .cdk-overlay-pane:has([role='radiogroup'])` | Works for new and legacy panes |
| Image aspect trigger | `button.aspect-ratio-menu-trigger` | Opens `mat-mdc-menu-panel.aspect-ratio-menu-panel` |
| Image aspect item | `mat-mdc-menu-panel.aspect-ratio-menu-panel [role='menuitemradio']` | Match leading ratio token `^\s*{ratio}(?!\d|:)` |
| Model dropdown trigger | `button:has(span.model-select-trigger-content)` | Fallback: `button:has(mat-icon:text-is('arrow_drop_down')):not(.aspect-ratio-menu-trigger)` |
| Credit cost link | `flow-credit-cost-label a.credit-cost-link` | Locale-proof; extract `\d+` directly |
| Upload trigger (fallback) | `flow-prompt-box button.add-menu-trigger` -> `.cdk-overlay-pane button:has(mat-icon:text-is('upload'))` | Primary remains `Ctrl+U` after blur |
| Edit view download | `button.mat-mdc-menu-trigger:has(mat-icon:text-is('download'))` (fallback `button:has(mat-icon:text-is('download'))`) | Avoids ambiguity between toolbar & stage bar |

### 2.2 Direct Mode State Machine (`FlowPage`)
Replace `_leave_agent_mode()` with explicit direct-mode transitions:

1. **`ready()`**: Wait for `COMPOSER` or `READY` to become visible, then call `clear_blockers()` (which dismisses `.walkthrough-dialog`, `COOKIE_REJECT`, and `DIALOG_CLOSE`).
2. **`_ensure_direct_mode(mode_icon: str)`** (`"image"`, `"videocam"`, or `"motion_blur"`):
   - Check if `flow-direct-command-chip mat-icon.direct-command-chip-icon` already matches `mode_icon` AND `.settings-trigger-button` is visible. If so, return.
   - If a different direct command chip is active, click `button.direct-command-chip-remove` and wait briefly.
   - Clear any stray text in `COMPOSER`, focus `COMPOSER`, type `/`, wait for `.cdk-overlay-pane button.direct-command-option`, and click the option matching `mode_icon`.
   - Wait for `.settings-trigger-button` to become visible.
3. **`reset()`**:
   - Press `Escape`, clear composer text and attachments using `BOX_CLEAR` (never clicking `COMMAND_REMOVE` unintentionally, or if attachments remain, reload project page).
4. **Mode mapping**:
   - Image generation (`apply_image_options`) -> `_ensure_direct_mode("image")`.
   - Video text-only or `VideoMode.INGREDIENTS` -> `_ensure_direct_mode("videocam")`.
   - Video with start/end frames (`VideoMode.FRAMES` when frames provided, or `set_start_frame` via tile `motion_blur`) -> `_ensure_direct_mode("motion_blur")`.

### 2.3 Options & Models (`src/studiowright/flow/options.py` & `page.py`)
- **ImageOptions**:
  - Add `ImageModel.NANO_BANANA_3 = "nano-banana-3"` (label `"Nano Banana 3"`). Keep `NANO_BANANA_2_1`, `NANO_BANANA_PRO`, `NANO_BANANA_2_LITE`.
  - Keep existing 5 `Aspect` members (`16:9`, `4:3`, `1:1`, `3:4`, `9:16`) and optionally support additional ratios offered by Flow's dropdown (`21:9`, `3:2`, `2:3`, `4:5`, `5:4`, etc.) cleanly.
  - In `apply_image_options()`: enter `/image`, open settings pane, pick aspect via `button.aspect-ratio-menu-trigger` + `aspect-ratio-menu-panel` `[role='menuitemradio']` (with radio fallback if legacy UI), pick model via `MODEL_MENU_BUTTON`, pick count `x1`–`x4`, close pane.
- **VideoOptions**:
  - Default `VideoModel` -> `VideoModel.OMNI_FLASH_1_2` (`"omni-flash-1.2"`), since `Omni 1.1 Flash`, `Veo 3.1 - Fast`, and `Veo 3.1 - Quality` retired on Dec 5. Retain retired enum values in `VideoModel` for backward CLI/API parsing, failing loudly with a clear message if Flow no longer offers them.
  - In `apply_video_options(options, has_frames=False)`: enter `/animate` when `has_frames` (or already in `/animate`), else `/video`. Open settings pane, pick aspect radio (`crop_16_9` / `crop_9_16`), pick model via `MODEL_MENU_BUTTON`, pick resolution (`360p`/`720p`) and duration (slider `flow-duration-slider` or radio) for Omni models, pick count `x1`–`x4`, read credit cost from `flow-credit-cost-label a.credit-cost-link` (fallback `credit_price()` with Chinese `个?点数|积分` support), close pane.
- **Attachments & Frames**:
  - Upload: blur composer -> `Ctrl+U`; fallback `PICKER_OPEN` -> `.cdk-overlay-pane button:has(mat-icon:text-is('upload'))`.
  - Image & Video Ingredients refs: in `/image` or `/video`, use picker search (`PICKER_OPEN` -> `PICKER_SEARCH`) or tile `more_vert` -> `add_2`.
  - Start & End frames: `set_start_frame()` via tile `more_vert` -> `motion_blur` (or `/animate` -> first `empty-chip` picker), `set_end_frame()` via `.empty-chip` `.last` picker. Verify both uploaded refs and generated media work in live tests.

### 2.4 Wire Parsing & Media Downloads (`src/studiowright/flow/replies.py` & `page.py`)
During live credit-backed tests, capture actual `batchexecute` replies for image submit, video submit, video poll, and project media list (`Zzl0ze`), then ensure:
1. **Image & Video URL extraction (`replies.py`)**:
   - Support both legacy `https://flow-content.google/{image,video}/<uuid>...` AND new `/asb/<token>` URLs (`https://lh3.googleusercontent.com/asb/<token>` and `https://flow.google.com/asb/<token>`).
   - Map image `/asb/<token>` -> full-resolution `https://lh3.googleusercontent.com/asb/<token>=s0` (verified HTTP 200 full JPEG, vs thumbnail without `=s0`).
   - Map video `/asb/<token>` -> `https://flow.google.com/asb/<token>=mm,18,15` (verified HTTP 200 `video/mp4` `ftypmp42`), AND verify against real newly generated clips whether submit/poll replies return `flow-content.google` or `/asb/<token>`.
   - Reject thumbnail-only JPEG bytes when downloading a video (verify `ftyp` MP4 header or fall back to edit-view `<video>.currentSrc` / Download menu via `DownloadCatcher`).
2. **`edit_view_urls(media_id)` & `fresh_media_urls()`**:
   - Listen to BOTH `as29s` and `Zzl0ze` while navigating to `/project/<pid>/edit/<media_id>`.
   - If `as29s` is absent (new UI), extract signed URLs from `Zzl0ze` media records (upgrading image URL to `=s0` and video URL to `=mm,18,15`) and/or read `<video>.currentSrc` and the main edit-stage `<img>` directly from the DOM.
3. **Sized / Upscaled downloads (`download_size`)**:
   - Open `/project/<pid>/edit/<item_id>`, click `button.mat-mdc-menu-trigger:has(mat-icon:text-is('download'))`, match menu item by leading token (`1K`/`2K`/`4K` or `270p`/`360p`/`720p`/`1080p`/`4K`), capture via `DownloadCatcher`, and keep `SPrCad` refusal monitoring.
4. **Doctor (`src/studiowright/doctor.py`)**:
   - Update `check_project_page` to test: walkthrough dismissal, `/image` direct mode + aspect dropdown + image models (warn on retiring models, pass on active ones), `/video` direct mode + video options + credit price + active video models, `/animate` direct mode (start/end slots), upload trigger (`PICKER_OPEN` -> `upload` menu entry), grid tiles & tile menu, `Zzl0ze` media list, and edit view (download menu, `EDIT_TITLE`, and valid downloadable URL).

---

## 3. Redesigned Operation Plan: Google Flow Music (`music`)

### 3.1 Options & Wire Updates (`src/studiowright/music/options.py`, `wire.py`, `page.py`)
1. **Models**: Add `MusicModel.LYRIA_4 = "lyria-4"` (label `"Lyria 4"`) as the new default. Retain `LYRIA_3_5 = "lyria-3.5"` and `LYRIA_3_PRO = "lyria-3-pro"` (if `lyria-3-pro` is requested and absent in UI, raise a clear `FlowError`).
2. **Duration bounds**: Expand `MIN_LENGTH_S = 30` (0:30) and `MAX_LENGTH_S = 300` (5:00).
3. **`op_type` matching (`music/page.py`)**:
   - Update `SONG_KINDS` to `{"audio__create_song", "create_song", "lyria__generate_song"}`.
   - Verify actual `op_type` values for `edit` (extend/cover/replace/variation), `trim`, and `stems` during live credit tests and update `EDIT_KINDS`, `TRIM_KINDS`, `STEM_KINDS` accordingly.

### 3.2 New Song Creation Flow (`MusicPage.compose` + `generate`)
Since `Toggle compose panel` is gone:
1. Navigate to `/session` (or start a fresh chat via `button[aria-label='New side chat']` if needed to avoid stale context).
2. Open `+` menu (`button[aria-label='Add audio or image']`) -> click `menuitem "Style"`:
   - Fill style description textarea (`[role='dialog'] textarea`).
   - Select model (`Lyria 4` / `Lyria 3.5`) via the model dropdown button inside `[role='dialog']`.
   - If `bpm` given: click `BPM` button -> fill `<input placeholder="Auto">` inside popover -> press Enter/Escape.
   - If `length_s` given: click `Duration` button -> set `input[type='range'][aria-label='Song length']` (or click matching preset / keyboard steps) -> close popover.
   - If `seed` given: fill `input[aria-label='Seed']`.
   - Close `Style` dialog cleanly.
3. Open `+` menu -> click `menuitem "Lyrics"`:
   - Toggle `button[role='switch'][aria-label='Toggle instrumental mode']` to match `request.instrumental`.
   - If vocal (`not request.instrumental`), fill `[role='dialog'] textarea` with lyrics.
   - Close `Lyrics` dialog.
4. Submit generation:
   - Verify live whether closing Style/Lyrics enables Send or requires a short trigger prompt in `textarea[aria-label='Chat message']` (e.g. concise instruction including title/sound/instrumental constraints) and clicking `Send message`.
   - Verify via `Watch` that `/__api/conversation` or `/__api/producer/tool-call` fires, SSE stream completes, and resulting clip appears in `/__api/clips` (and/or `/__api/clips/auth-user` fallback) with valid audio download!

### 3.3 Song Actions (`download`, `trim`, `stems`, `video`, `edit`)
- **Download (`WAV` / `M4A` / `MP3`)**: Storage URL first (when HTTP 200), else `/song/<id>` -> `SONG_MENU` -> `Download` -> `WAV`/`M4A`/`MP3` (still works on new UI).
- **Split stems**: `/song/<id>` -> `SONG_MENU` -> `Split stems` (still top-level). Verify live `op_type` and 4-stem capture.
- **Create video**: `/song/<id>` -> `SONG_MENU` -> **`Create video`** (moved out of `Download` submenu) -> click template (`Modern`, `Player`, `Simple`) inside `"Make a video"` dialog -> capture download.
- **Trim**: `/song/<id>` -> `SONG_MENU` -> **`Trim`** (moved out of `Remix` submenu).
  - Read `aria-valuemin` / `aria-valuemax` / `aria-valuenow` from `div[role='slider'][aria-label='Trim start']` and `Trim end`.
  - Drag handles horizontally across `parentRect` (or use keyboard arrows on focused slider) until `aria-valuenow` matches requested `start` and `end`, then click `button[aria-label='Save trim']`.
- **Edit (`extend`, `cover`, `replace`, `variation`)**:
  - Use `/song/<id>` -> `Remix` (attaches song chip in Producer chat) or `Open in editor BETA` (`Extend` button, `Make another` button, section comment / whole-track prompt) — verify exact live workflow and wire `op_type` during credit-backed testing so all edit modes work reliably.

---

## 4. Upstream PR & MyMontage Compatibility Strategy

1. **Upstream-PR-clean branch (`lucianperry/studiowright` -> `feat/flow-new-ui`)**:
   - Contains only general StudioWright fixes for the redesigned Google Flow and Flow Music UIs, updated docs (`docs/notes/flow.md`, `docs/notes/flow-music.md`), and unit tests (`pytest`).
   - Keeps `main` cleanly synced with `umutkocak/studiowright@main` (`4f260a1`), so `feat/flow-new-ui` can be submitted directly as a clean upstream PR.
2. **Legacy `iron6909/studiowright` deprecation & MyMontage handoff**:
   - The legacy fork (`~/projects/studiowright`, commits `5287c7a` & `d2aec12`) added `--job-id`, `stage`, and `file_by_media_id` fields consumed by `mymontage-dev/custom/plugins/studiowright/client.py`.
   - Those MyMontage-specific job-delivery extensions stay out of the upstream PR branch `feat/flow-new-ui` so upstream PR review stays clean. After `feat/flow-new-ui` passes all unit tests and real-credit E2E verification, we can either layer the MyMontage adapter updates or a dedicated `mymontage` branch referencing `lucianperry/studiowright`.

---

## 5. Verification Bar (Required Before Sign-Off)

All checks must pass on `feat/flow-new-ui` (with `DISPLAY=:0 WAYLAND_DISPLAY=wayland-0 XAUTHORITY=...`):
1. **Unit tests**: `uv run pytest` passes 100% (including new unit tests for slash-mode selectors, image aspect dropdown, credit link parsing, `/asb/` URL extraction, and Flow Music new `op_type` / `Lyria 4` / `Trim` / `Create video` paths).
2. **Live `sw doctor`**: `uv run sw doctor --project e646530b-a6cb-491a-b9fd-0287b1ff5ae8 --json` returns `"ok": true` with zero `fail` checks.
3. **Live Image E2E (real credits/quota)**:
   - Text-to-image (`sw image --model nano-banana-3 --aspect 16:9 --count 1 ...`) generates and downloads a valid non-thumbnail image file (verified magic bytes + dimensions).
   - Reference image / upload (`--ref <local_image>`) uploads, attaches, generates, and downloads cleanly.
   - Upscaled download (`--size 2K`) downloads via edit view cleanly.
4. **Live Video E2E (real credits)**:
   - Dry-run price quote (`sw video --model omni-flash-1.2 --duration 4 --resolution 360p --dry-run --json`) returns exact integer credit price without submitting.
   - Text-to-video (`sw video --model omni-flash-1.2 --duration 4 --resolution 360p ...`) submits, polls to completion, and downloads a valid MP4 (`ftyp` header, verified with `ffprobe`).
   - Start-frame video (`--start <media_id_or_file>`) enters `/animate`, attaches start frame, generates, and downloads a valid MP4.
5. **Live Music E2E (real credits)**:
   - `sw music list --limit 3 --json` works and reports credits.
   - `sw music create --model lyria-4 --length 1:00 --format mp3 ...` generates and downloads a valid audio file (verified header + `ffprobe`).
   - At least one song edit/download/trim check (`sw music download` / `sw music trim`) succeeds cleanly.
6. **MCP parity**: `sw mcp` tool schemas (`flow_options`, `flow_generate_image`, `flow_generate_video`, `music_generate`, `music_edit`, etc.) reflect the updated models/defaults and pass smoke import/invocation checks.
