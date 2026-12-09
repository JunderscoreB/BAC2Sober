## Project Overview

**BAC2Sober** is a native Pebble smartwatch application written in C (`src/c/`) with a lightweight PebbleKit JS companion (`src/pkjs/index.js`) that tracks estimated blood alcohol content (BAC) using the Widmark formula, provides a live countdown to target BAC / sobriety, renders vector `GPath` drink containers, supports capacitive touch navigation, and optionally pushes target-BAC pins to the Pebble Timeline.

## Supported Platforms & SDK

The watchapp targets all 7 Pebble platforms listed in `package.json` (`sdkVersion: "3"`, `manifestVersion: 2`):
- `aplite` (Pebble Classic — 144×168 B&W, **24 KB RAM limit**; uses static drink storage, single-canvas renderers, and NA-only container presets to preserve heap headroom)
- `basalt` (Pebble Time — 144×168 color)
- `chalk` (Pebble Time Round — 180×180 round color)
- `diorite` (Pebble 2 — 144×168 B&W)
- `emery` (Pebble Time 2 — 200×228 color, capacitive touch supported)
- `flint` (Pebble 2 Duo — 144×168 B&W)
- `gabbro` (Pebble Round 2 — 260×260 round color, capacitive touch supported)

Check the active installed Pebble SDK version locally with `pebble sdk list` (upgraded to SDK 4.44 as of v1.3.0). Alloy (embedded JavaScript) is not used; this project is a C + PebbleKit JS watchapp.

## Commands

```bash
# Check active Pebble SDK version
pebble sdk list

# Build the watchapp for all 7 platforms
pebble build

# Clean build artifacts
pebble clean

# Check binary & RAM footprints (especially Aplite's 24,576 B ceiling)
arm-none-eabi-size build/*/pebble-app.elf
arm-none-eabi-nm --size-sort -S build/aplite/pebble-app.elf | tail -n 30

# Install the app on a specific emulator
pebble install --emulator emery
pebble install --emulator aplite
pebble install --emulator gabbro

# Capture a screenshot of the running emulator
pebble screenshot --emulator emery --scale 6 --no-open screenshot.png

# Recover from a stuck or stale emulator state
pebble kill
pebble wipe

# Validate PKJS syntax locally
node --check src/pkjs/index.js
```

If you need more information on the `pebble` command or any sub-command, append `--help`.

## Verify Your Work

After every watchapp change, build, check the Aplite RAM budget, install on the emulator, visually inspect screenshots, and check logs. Do not stop at a successful build.

```bash
pebble build
arm-none-eabi-size build/*/pebble-app.elf
pebble install --emulator emery --logs   # streams APP_LOG output; Ctrl-C once the app is up
pebble screenshot --emulator emery --scale 6 --no-open screenshot.png   # inspect screenshot.png
pebble emu-button click select                          # drive the app
pebble screenshot --emulator emery --scale 6 --no-open screenshot.png   # check the new state
```

`pebble logs --emulator emery` streams until Ctrl-C, so run it in a second terminal or in the background while interacting with the app, and stop it before moving on.

Only keep a connection open (`pebble logs`, `--logs`) while you actually need its output. On a physical watch (`--phone` / `--cloudpebble`), an open log stream keeps Bluetooth active and drains both watch and phone battery. Leave out `--logs` when you only need to install, and stop any log stream as soon as you have what you need.

If an emulator locks up or serves stale state, run `pebble kill` (and `pebble wipe` if needed) before retrying.

Repeat verification with `--emulator <platform>` across `targetPlatforms` in `package.json`. Round displays (`chalk`, `gabbro`), touch-capable displays (`emery`, `gabbro`), and smaller monochrome screens (`aplite`, `diorite`, `flint`) each need visual checks.

### Headless Environments

If running without a window server (headless Linux, Docker, CI), pass `--vnc` to **all commands that interact with the emulator** (installs, screenshots, button presses, and any `emu-*` commands):

```bash
pebble install --emulator basalt --vnc
pebble screenshot --emulator basalt --vnc --scale 6 --no-open screenshot.png
pebble emu-button --emulator basalt --vnc click select
```

## Project Structure

```
src/c/
  BAC2Sober.c              - Main window & BAC dashboard, minute tick & idle timeout, AppMessage
                             Timeline pin push, non-Aplite wizard router, drink edit & value-edit windows
  core/
    bac_math.c/.h          - Widmark BAC formula (`calculate_current_bac`), `Drink`, `DrinkShape`, `UserProfile`
    storage.c/.h           - Persistent settings & drink log, legacy migration (non-Aplite), NaN/range
                             sanitization, timestamp sorting (`storage_sort_drinks`), Light/Dark/Auto theme colors
    touch_menu.c/.h        - Capacitive touch kinetic scrolling, back-swipe gesture, tap-to-select hit-testing,
                             and Emery/Gabbro row/header height macros (`UI_ROW_HEIGHT`, `UI_HEADER_HEIGHT`)
    ui_utils.c/.h          - Dynamic menu cell heights (`PreferredContentSize`), marquee scrolling, round layout
  windows/
    container_menu.c/.h    - Drink container presets (Custom / Repeat Last, Liquor, Beer, Wine; NA/UK/EU/AU)
    custom_volume_window.c/.h - Custom drink volume picker (ml / oz) with button repeat & touch drag/hold
    portion_menu.c/.h      - Split-drink portion selector (10%–100%) with `GPath` vector container graphics
    abv_window.c/.h        - ABV percentage adjuster (0.0%–75.0%) with accelerated hold stepping
    time_offset_menu.c/.h  - Finish-time offset menu ("Now" to "2 hours ago") & Drink Log Full overflow prompt
    big_time_window.c/.h   - Full-screen Current Time & Target BAC / Sober By display (back button only)
    settings_menu.c/.h     - Settings menu (Weight, Sex, Units, Split Drinks, Back Gesture, Target BAC,
                             Region, Idle Timeout, Theme, Clear All Drinks confirmation)
    weight_window.c/.h     - User weight adjuster (kg / lbs)
src/pkjs/
  index.js                 - PebbleKit JS companion: listens for `SOBER_TIME`/`TARGET_BAC` and PUTs
                             `bac2sober-target-pin` to `https://timeline-api.rebble.io/v1/user/pins/...`
resources/
  icon.png                 - App menu icon (`IMAGE_MENU_ICON`)
package.json               - Pebble app manifest (`manifestVersion: 2`, `usesPermissions`, `messageKeys`, resources)
wscript                    - Standard Pebble Waf build script
```

## Architecture & Important Invariants

1. **Manifest v2 Permissions (`package.json`):** This app uses `"manifestVersion": 2` with optional (`"required": false`) `"Timeline"` and domain-scoped `"Internet"` (`"domains": ["timeline-api.rebble.io"]`) permissions so `src/pkjs/index.js` can call `Pebble.getTimelineToken()` and push optional Timeline pins while keeping core watch tracking 100% offline-capable. Verify `build/appinfo.json` and `appinfo.json` inside `build/BAC2Sober.pbw` after manifest changes.
2. **Aplite 24 KB RAM Budget & Compile-Time Split:** `PBL_PLATFORM_APLITE` has a strict 24,576 B RAM limit. It intentionally uses a static `Drink s_drinks[MAX_DRINKS]` (`MAX_DRINKS = 15`, vs heap-allocated `MAX_DRINKS = 50` on other platforms), single-canvas `Layer` draw procs instead of multiple `TextLayer`s, NA-only container presets, and no marquee timers.
   - Always check `APLITE APP MEMORY USAGE` and `arm-none-eabi-size` after edits.
   - Avoid stack-array string initializers (`char buf[48] = "--:--";`) — GCC emits zero-padded `.rodata` blobs + `memset`/`memcpy`; assign fallbacks only in error/`else` branches with `strcpy()`.
   - Guard all diagnostic `APP_LOG` calls behind `#ifdef DEBUG` so release builds compile them out.
3. **Drink Sorting & Widmark Math Invariants (`storage.c`, `bac_math.c`):** Drinks MUST remain sorted ascending by `timestamp` across all platforms (enforced in `storage_add_drink()`, `storage_load_drinks()`, and `storage_sort_drinks()` after editing). `calculate_current_bac()` relies on chronological order and guards against `NULL` pointers, non-positive `weight_kg`/`gender_constant`, and negative elapsed time deltas. `storage_drop_oldest_drink()` assumes index `0` is the oldest drink.
4. **Settings & Persistence Sanitization (`storage.c`):** Validate persisted floats with negated range checks (`!(x >= lo && x <= hi)`) rather than `x < lo || x > hi` so `NaN` values cannot bypass validation and poison division (`weight`, `gender_constant`, `target_bac`, drink `abv`/`volume_ml`).
5. **ABV Unit Boundary:** `Drink.abv` is stored as a decimal fraction (`0.00`–`1.00`, e.g., `0.05f` for 5%), whereas `abv_window.c`, `container_menu.c`, `g_wizard_abv`, and `AppSettings.last_custom_abv` use percentage points (`0.0`–`75.0`). Conversion occurs at `time_offset_menu_push(..., abv / 100.0f, ...)`.
6. **Touch Menu & Platform Macros (`touch_menu.h/.c`):** Always use exact SDK platform macros (`PBL_PLATFORM_EMERY`, `PBL_PLATFORM_GABBRO` — never shorthand like `PBL_EMERY`). Both `emery` (200×228) and `gabbro` (260×260) share scaled `UI_ROW_HEIGHT` (`60`) and `UI_HEADER_HEIGHT` (`22`). In `MenuLayer` touch hit-testing, when `get_header_height == NULL`, the effective header height is `0` (not `MENU_CELL_BASIC_HEADER_HEIGHT`).
7. **OOM Deferral, NULL Safety & Timer Lifecycle:**
   - Never call `window_stack_pop()` synchronously inside `window_load`; defer with an `AppTimer` (`oom_pop_callback`) passing `window` and calling `window_stack_remove(win, false)`.
   - NULL-check `gpath_create()`, `malloc()`, layer/window creation, and `localtime()` (always populate buffers on the `NULL` path).
   - Check `app_message_open()` (`s_app_message_ready`) and `dict_write_uint32()` return statuses before `app_message_outbox_send()`.
   - Track and cancel every reusable `AppTimer*` (`s_wizard_timer`, `s_pin_push_timer`, `s_click_lock_timer`, marquee/kinetic/touch-hold/gesture timers) before re-registering, on `window_disappear`, and on `deinit()`.
8. **Non-Aplite Wizard Stack Router (`BAC2Sober.c`):** Adding a drink transitions through `container_menu` → (`custom_volume_window` | `portion_menu`) → `abv_window` → `time_offset_menu` via deferred `wizard_advance()` and cleans up intermediate screens via `*_remove_from_stack()` upon logging.

## SDK Documentation

The official Pebble SDK documentation is available at https://developer.repebble.com.

- **Agent Index:** https://developer.repebble.com/llms.txt — machine-readable index of every documentation page with summaries, SDK versions, and platforms. Use this to discover relevant guides.
- **API Symbol Index:** https://developer.repebble.com/api-index.json — structured C/SDK symbol index for verifying exact function signatures, types, and platform availability.
- **Markdown Pages:** Append `.md` to any documentation URL (replacing the trailing `/` or `/index.html`) to fetch clean Markdown without HTML navigation clutter, e.g. `https://developer.repebble.com/guides/events-and-services/buttons.md`. Prefer `.md` when fetching docs.
- **AI Agents Guide:** https://developer.repebble.com/guides/ai-agents/ (`https://developer.repebble.com/guides/ai-agents.md`)
- **Official Pebble Agent Skill:** https://github.com/coredevices/pebble-watchface-agent-skill

Key Entry Points:
- https://developer.repebble.com/guides/events-and-services/buttons.md — Button handling
- https://developer.repebble.com/guides/user-interfaces/layers.md — UI foundations
- https://developer.repebble.com/guides/communication/using-pebblekit-js.md — PebbleKit JS & AppMessage

## Emulator Button Control

Control emulator buttons programmatically with `pebble emu-button`:

```bash
# Click a button (press and release)
pebble emu-button click select

# Navigate menus or adjust volume/ABV/weight
pebble emu-button click down --repeat 2 --interval 150
pebble emu-button click up --duration 600

# Go back
pebble emu-button click back
```

**Actions:** `click` (press & release, optional `--duration`), `push` (hold down), `release` (release all)  
**Buttons:** `back`, `up`, `select`, `down`

## AI Interaction & Code Review Guidelines

- Cross-check Pebble C APIs against the live SDK headers (`/home/dq/.pebble-sdk/SDKs/current/sdk-core/pebble/`), `https://developer.repebble.com/api-index.json`, and `https://developer.repebble.com/llms.txt` (`.md` docs) rather than guessing function signatures or platform macros.
- After UI changes, inspect `pebble screenshot --emulator <platform> --scale 6 --no-open screenshot.png` across `aplite`, `emery`, `chalk`, and `gabbro` in both Light and Dark themes, checking alignment, clipping, vector container scaling, and contrast.
- After any C change, verify zero compiler/bundle warnings across all 7 platforms and verify Aplite RAM headroom with `arm-none-eabi-size`.
- Do not commit temporary screenshots, `ignore/`, or `build/` outputs.
