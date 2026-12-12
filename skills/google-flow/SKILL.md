---
name: google-flow
description: "Create, configure, prompt, and extend AI videos in Google Flow (flow.google.com). Use when generating clips, adjusting duration, adding dialogue, automating Flow in the browser, or recording video-production learnings."
---

# Google Flow video production

Generate, edit, and extend AI video clips in Google Flow (`flow.google.com`) with predictable settings, pacing, and continuity. Record newly observed UI quirks, model limits, and pacing lessons in [references/field-notes.md](references/field-notes.md) as you iterate.

## 1. Session and credit guardrails

- Reuse an authenticated Flow session; when `local-browser` / `browser-pool` is installed, lease `--slot identity` and pass explicit `--tab TARGET_ID` on every action. Keep unrelated tabs untouched and never log CDP capability URLs or account details.
- Verify model, resolution, duration, output count (`x1`–`x4`), sound setting, and visible watermark toggle before clicking generate so credits are not wasted on misconfigured batches.

## 2. Configure direct generation

- Toggle `Agente de Flow` **off** for deterministic direct-bar control (`Video`, `Ingredientes` vs `Fotogramas`, `16:9` or `9:16`, model, resolution, duration, output count).
- Choose the model intentionally:
  - **`Omni 1.2 Flash`:** default for character acting, spoken dialogue with lip-sync, flexible duration slider, and in-editor timeline `Extender`.
  - **`Veo 3.1 - Lite`:** fixed presets (`4 s`, `6 s`, `8 s`) at much lower credit cost; use for rapid concept checks or atmospheric B-roll without complex acting.
- Open top-bar `Configuración` and confirm `Generar videos sin sonido` is **off** whenever SFX or speech is needed, and confirm `"Marca de agua visible"` matches delivery rules.

## 3. Prompting, pacing, and dialogue

Structure each prompt in five concise parts:
1. **Style, lens, and aspect:** visual realism, lighting palette, camera framing, orientation.
2. **Subject and scene continuity:** exact wardrobe, props, and environment cues.
3. **Paced action beats:** ~1 beat per `2 s`, plus a `1.5–2 s` settling beat so action never cuts mid-motion.
4. **Audio and spoken dialogue:** reserve ~`1 s` lead-in, `2.5–3 s` per 5–8 word line, and a `1.5–2 s` closing gesture/audio tail. Write cinematography in English, specify language/accent/tone and lip-sync, and quote target-language speech verbatim (e.g., `speaks in a cheerful young Latin-American Spanish voice: "¡...!"`) to avoid spoken meta-instructions or baked subtitles.
5. **Clean output constraints:** end with explicit SFX guidance and `no subtitles, no on-screen text, no watermarks` (or `no dialogue` when SFX-only).

## 4. Edit and extend clips (`/edit/<clip-id>`)

- After navigating to an edit view, wait for the SPA timeline to hydrate before capturing snapshots or clicking controls.
- Choose the right edit mode:
  - **In-place edit** (`Describe cómo quieres editar este video…`): alter elements within the existing clip runtime.
  - **Timeline extend** (`+` `Agregar clip` → `Extender` → `¿Qué sucederá ahora?`): add `+3 s` to `+10 s` onto the clip end (`Extender duración` slider).
- Bridge explicitly from the previous clip's final frame (e.g., clearing smoke or sparkles from the lens before starting dialogue) and script a complete closing pose and audio fade.
- Use the `Historial` drawer to compare generated takes non-destructively without losing prior versions.

## 5. Verify and update field notes

- Confirm the updated `Duración total:` matches the target runtime and visually inspect timeline thumbnails for character match, clean transitions, resolved ending frame, and absence of unwanted on-screen text or subtitles.
- When dialogue pronunciation matters, leave the clip ready in the player and ask a human reviewer to verify the audio track.
- Append new empirical UI, pacing, audio, or credit-rate findings to [references/field-notes.md](references/field-notes.md) using generic examples—never record emails, credit balances, project/clip IDs, or private URLs.
