---
name: google-flow
description: "Create, configure, prompt, and extend AI videos in Google Flow (flow.google.com). Use when generating clips, adjusting duration, adding dialogue, automating Flow in the browser, or recording video-production learnings."
---

# Google Flow video production

Generate, edit, and extend AI video clips in Google Flow (`flow.google.com`) with predictable settings, pacing, and continuity. Record newly observed UI quirks, model limits, and pacing lessons in [references/field-notes.md](references/field-notes.md) as you iterate.

## 1. Session and credit guardrails

- Reuse an authenticated Flow session; when `local-browser` / `browser-pool` is installed, lease `--slot identity` and target the reused Flow tab explicitly on every action.
- **Default tab preference in the shared `identity` browser:** Inspect `context.pages()` first; if one or more Google Flow tabs (`flow.google.com`) are already open, **reuse an existing Flow tab and leave it open after disconnecting** (`await browser.close()` only — never `page.close()` on reused/human-observable Flow tabs) so the user can monitor generations continuously without cold-reloading Flow or wasting resources. Only open a new Flow tab when none exists (and leave it open on exit once Flow is active); never navigate, alter, or close unrelated non-Flow tabs.
- Verify model, resolution, duration, output count (`x1`–`x4`), sound setting, and visible watermark toggle before clicking generate so credits are not wasted on misconfigured batches.

## 2. Configure direct generation

- Toggle `Agente de Flow` **off** for deterministic direct-bar control (`Video`, `Ingredientes` vs `Fotogramas`, `16:9` or `9:16`, model, resolution, duration, output count).
- Choose the model intentionally:
  - **`Omni 1.2 Flash`:** supports direct `3–15 s` generation (`Longitud`) and in-editor `Extender`; default for character acting and spoken dialogue with lip-sync. Choose `10–12 s` directly (with `x2` takes for spoken dialogue) when regenerating a full scene, reserving `Extender` for lengthening an already-approved clip.
  - **`Veo 3.1 - Lite`:** fixed presets (`4 s`, `6 s`, `8 s`) at much lower credit cost; use for rapid concept checks or atmospheric B-roll without complex acting.
- Open top-bar `Configuración` and confirm `Generar videos sin sonido` is **off** whenever SFX or speech is needed, and confirm `"Marca de agua visible"` matches delivery rules.

## 3. Prompting, pacing, and dialogue

Structure each prompt in five concise parts:
1. **Style, lens, and aspect:** visual realism, lighting palette, camera framing, orientation.
2. **Subject and scene continuity:** exact wardrobe, props, and environment cues.
3. **Paced action beats:** ~1 beat per `2 s`, plus a `1.5–2 s` settling beat so action never cuts mid-motion.
4. **Audio and spoken dialogue:** reserve ~`1 s` lead-in, `2.5–3 s` per 5–8 word line (or budget ~`4–5` spoken syllables/second for longer multi-clause lines—`~5–6 s` for 25–30 syllables—plus entry action and a `2 s` closing beat), and a closing gesture/audio tail. Write cinematography in English, specify language/accent/tone and lip-sync, quote target-language speech verbatim (e.g., `speaks in a cheerful young Latin-American Spanish voice: "¡...!"`), and spell out numerals as target-language words (e.g., `"uno, dos, tres"` instead of `"1, 2, 3"`) so speech stays in the target language without rendered digits, spoken meta-instructions, or baked subtitles.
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
