# Field notes

Update this file whenever a live Google Flow run reveals a UI quirk, model constraint, credit rate, or prompting/pacing lesson. Keep all notes generic: never record emails, credit balances, project IDs, clip IDs, or capability URLs.

## 2026-12-12 — Browser automation, UI, and pricing observations (Spanish locale)

### Browser automation and UI quirks

- **SPA edit-view hydration:** Navigating directly to `/edit/<clip-id>` renders an empty shell immediately after load; wait for timeline controls before snapshotting or interacting.
- **Overlays vs popovers:** Angular Material modal backdrops (`div.cdk-overlay-backdrop`) in project view can intercept clicks and ignore `Escape` — dismiss them by clicking `.cdk-overlay-backdrop` only when an overlay is open. By contrast, both the direct-bar `Botón de configuración` popover and timeline `Extender duración` popover close cleanly with `Escape`.
- **TipTap/ProseMirror prompt inputs:** Flow uses `contenteditable` paragraphs inside named ARIA `textbox` roles (`¿Qué quieres crear?`, `Describe cómo quieres editar este video…`, `¿Qué sucederá ahora?`). Target via `--role textbox --name "..."` rather than `<textarea>`.
- **Duration sliders:** CSS attribute selectors such as `[role='slider'][aria-label=...]` time out; target via `--role slider --name "Longitud"` (direct bar) or `--role slider --name "Extender duración"` (timeline extend), and adjust with `ArrowLeft`, `ArrowRight`, `Home`, and `End`.
- **Prompt clearing:** Direct generation can clear the prompt box automatically even when `Borrar la instrucción al enviar` appears off in top-bar settings.

### Models, duration bounds, and credit scaling

| Mode / Model | Observed Durations | Observed Credit Rate | Best Fit |
|---|---|---|---|
| Direct / `Omni 1.2 Flash` (720p) | `Longitud` slider: `3 s` (`"0"`) to `15 s` (`"12"`), linear `value = seconds - 3` | Scales non-linearly by runtime: `18` for `3 s x2` (`3`/s/out), `36` for `6 s x2` (`3`/s/out), `48` for `8 s x2` (`3`/s/out), `84` for `12 s x2` (`3.5`/s/out), `120` for `15 s x2` (`4`/s/out) | Full `10–12 s` scenes with character acting, lip-sync, rich lighting |
| Direct / `Veo 3.1 - Lite` | Presets: `4 s`, `6 s`, `8 s` | `10` credits for `8 s x2` | Fast concept drafts, scenic B-roll |
| Timeline `Extender` / `Omni 1.2 Flash` | `Extender duración` slider: `3 s` (`Home`) to `10 s` (`End`) in `1 s` steps | `3` credits/s (`9` credits for `3 s`, `18` for `6 s`, `30` for `10 s`) | Lengthening clipped endings and adding spoken closing beats |

### Pacing and dialogue learnings

- **Avoid packing 4–5 action beats into `6 s`:** The final beat gets clipped mid-motion or mid-effect (e.g., cutting right as magic sparkles hit the lens without time to settle).
- **Bridge last-frame transitions in `Extender`:** When extending past a heavy visual effect (sparkles, snow burst, camera flare), explicitly instruct the foreground effect to drift aside and clear in the first ~1 s before the character delivers a quoted line and resolves cleanly.
- **Video `Extender` verification (`6 s` → `12 s`):** Extending `+6 s` (`18` credits on `Omni 1.2 Flash`) finished in under ~60 s, updating `Duración total:` to `00:12:00` while preserving the active `/edit/<clip-id>` view (the extended version appears as the active card in `Historial` with a `"Volver a extender"` retry chip on the tail, while the original clip stays preserved in `Historial`). Visual timeline inspection confirmed seamless subject/wardrobe/cabin continuity from the sparkle transition (`06–08 s`) into expressive talking frames (`08–10 s`) with no subtitles or watermarks burned into the visible frames. Because headless browser checks cannot verify audio, direct the human reviewer to play the active `Historial` take from `00:00:00` to judge Spanish pronunciation and closing-beat timing.
- **Spell out numerals inside quoted target-language dialogue:** Write `"uno, dos, tres"` instead of `"1, 2, 3"` inside English-directed prompts so TTS/lip-sync does not switch to English digits or bake visible numeric overlays onto the frame.
- **Direct `12 s x2` generation verification:** Direct `12 s x2` generation (`84` credits on `Omni 1.2 Flash`, `720p`, `9:16`) produced an approved single-shot character-entry + spoken-Spanish-dialogue clip cleanly without needing `Extender`, confirming that regenerating at `10–12 s` directly is more reliable and simpler than extending a clipped `6 s` take when the whole pacing or script changes.

## 2026-12-13 — Consistent Characters, `Fotogramas` Loops, Popovers, and CDP Downloads (Spanish locale)

- **Native Character workflow (`Imagen` / `Nano Banana 3`):** Uploading a clean portrait reference under `/character` creates a reusable Flow Character ingredient selectable as `<Name> Carácter`, preserving identical face, eyewear, wardrobe, and scene across `0`-credit `Nano Banana 3` (`9:16`, `2K`) expression keyframes.
- **Seamless `Start=End` loops in `Fotogramas`:** Both `Veo 3.1 - Lite` (`4 s`/`6 s`/`8 s`) and `Omni 1.2 Flash` (`3–15 s` slider `Longitud`) support locking both `Iniciar` and `Finalizar` to the same canonical anchor keyframe. In Playwright, pass `{ exact: true }` for `getByRole('button', { name: 'Iniciar', exact: true })` so it does not collide with `Iniciar generación`.
- **Settings popover locators (`Fotogramas`, `9:16`, `720p`, `x2`):** Segmented options inside the settings overlay (`div.cdk-overlay-container`) do not reliably expose ARIA `role="button"`; match exact visible labels inside `div.cdk-overlay-container` (`getByText("Fotogramas", { exact: true })`) instead of `getByRole("button")`.
- **Progress overlay completion detection:** Tile cards render inline percentage overlays (`0%`–`99%`) while generating rather than a global `[role="progressbar"]`; poll `/(^|\\s)\\d{1,3}%(\\s|$)/.test(document.body.innerText)` to wait reliably for card completion.
- **Disambiguating identically truncated titles:** Project tiles truncate prompts in `aria-label`; when multiple generations share a prefix, target `[role="group"]` by index from the top after scrolling all scrollable containers to `scrollTop = 0`.
- **Containerized CDP downloads (`Descargar`):** Right-click `Menú contextual` -> `Descargar` initiates a `blob:` (or `http:`) download. Over a containerized `connectOverCDP` session where `download.saveAs()` cannot reach container-local `/tmp/playwright-artifacts-*`, check `dl.url()` and fetch `blob:` bytes directly via in-page `fetch()` -> base64, then cancel the Playwright download handle.
- **Video `Ingredientes` duration lock:** Attaching a video clip in `Ingredientes` mode replaces the model selector and `Longitud` slider with `Duración basada en el ingrediente · <N> s`; always re-verify `Botón de configuración` *after* attaching a video ingredient so the output matches the intended duration.
- **Virtual scroll inside `Agrega recursos al proyecto`:** The `Lista de recursos` picker uses `cdk-virtual-scroll-viewport`; use `Buscar activos` or dispatch `scroll` events while scrolling the viewport to reach older clips.
- **Opening `/edit/<clip-id>` from the project grid:** Click the center of a `[role="group"]` tile (rather than its `play_circle` overlay button) to navigate into the clip's `/edit/` player view.
