---
name: realistic-media-prompts
description: "Craft realistic, non-AI-looking photo, keyframe, and image-to-video prompts across image and video models (Nano Banana, OpenAI Image, Google Flow/Veo/Omni). Use for real people, families, local scenes, storyboards, or fixing plastic/AI-looking outputs. Do not use for illustration, anime, stylized 3D, logos, or UI mockups."
---

# Realistic Media Prompts

Turn image, storyboard keyframe, and image-to-video requests into prompts that produce found-photograph realism across models rather than glossy AI output. Answer the user in their language; write visual prompts in English and quote spoken video dialogue verbatim in the target language and accent.

**Governing rule: describe measurable physics, not vibes.** "Overhead warm ceiling bulb casting uneven shadow on the far wall" beats "cozy atmospheric lighting". Concrete physical facts constrain the generator; mood adjectives trigger porcelain skin, studio rim light, and teal-orange grading.

## 1. Mandatory Gates

Walk all three gates before writing a prompt:

1. **Minor Mode (anyone under 18 or implied youth context):**
   - Refuse immediately if sexualized or suggestive.
   - Otherwise, derive realism strictly from provenance, available light, framing, and lived-in environment clutter.
   - Describe minors only by approximate age, general skin tone, hair color/length, plain everyday clothing, and action. Never write pore, skin, body, or posture detail for a minor or use group-wide skin phrasing ("everyone's skin").
   - Cap realism at **Level 2**.
2. **Identifiable real people:** do not generate likenesses of real public or private individuals without explicit consent; substitute a fictional person and state it.
3. **Non-fabrication:** never prompt images framed as documentary evidence of real news/events; keep C2PA metadata intact when provided by the tool.

## 2. Realism Levels

- **Level 1 — Honest snapshot:** consumer phone or camera, available light, ordinary colors, casual framing.
- **Level 2 — Documentary:** photojournalist observation, directional window or practical light with real shadow shapes, visible fabric wear and surface texture, no grading. (Ceiling for **Minor Mode**.)
- **Level 3 — Forensic:** adult-only material detail (pores with depth, vellus hair, thread-worn edges, dust, scuffs). Never use Level 3 on Food, Product, or Landscape (it makes food look unappetizing and landscapes crunchy).

## 3. Provenance-First Opening and Banned Terms

Open every image prompt with one provenance sentence: **`[who took it] + [device class] + [real situation]`**, explicitly containing `photo` or `photograph`.
- Examples: `"A candid photo taken by a family member on a mid-range smartphone..."`, `"An available-light documentary photograph on a consumer mirrorless camera..."`.
- **Banned words:** `hyperrealistic`, `8k`, `masterpiece`, `award-winning`, `stunning`, `photoshoot`, `cinematic lighting`, `studio glow`.
- **Banned syntax:** weighted prompts such as `(term:1.5)`, `::`, or `--no` (models either ignore them or render them literally).

## 4. Framing, Regional Specificity, and Physical Facts

1. **Framing:** state the aspect ratio (`9:16` vertical social/video, `4:5` feed, `4:3` phone, `3:2` camera, `16:9` reportage), camera distance, subject placement, and **one ordinary-camera trait** (slightly off-center subject, subtle tilt, casual crop, or natural motion softness).
2. **Regional and cultural specificity:** never default to US/European stock casting or winter clichés (such as snow or stone fireplaces in equatorial/tropical cities unless explicitly requested). Name the specific city or neighborhood, match authentic climate, architecture, and domestic wear (outlets, cables, ordinary furniture, worn wood, local objects), and give each person in a group distinct age, skin tone, hair texture, and action.
3. **Positive facts + `Constraints:` line:** write only observable facts in the body (maximum 2–3 detail anchors per adult subject; none on minors), and close with a single `Constraints:` line of **3 to 5 literal exclusions**:
   - People/Family/Event: `Constraints: No studio lighting. No color grading. No retouching or skin smoothing. No text or watermark.`
   - Interior/Object: `Constraints: No staging. No HDR look. No color grading. No readable text or watermark.`

## 5. Image-to-Video Pipeline

Enforce this sequence for AI video production (e.g., Google Flow / Veo / Omni):

`Local-language script -> Realistic base keyframe -> Human approval -> Image-to-video generation -> Full A/V review`

- **Shared provenance:** keep device class, lighting direction, wardrobe, and room clutter identical between the approved keyframe and the video prompt.
- **Pacing:** script ~1 physical beat every `2 s` plus a `1.5–2 s` settling beat so motion resolves cleanly before cut.
- **Spoken dialogue:** write cinematography in English, specify language, regional accent, and tone, quote lines verbatim in the target language, and spell out numerals as words (`"dos"`, `"veinticuatro"`). Reserve `~1 s` lead-in and `2.5–3 s` per 5–8 word line.
- **Clean frames:** explicitly require `no subtitles, no on-screen text, no watermarks` (or `no dialogue` for SFX/ambient-only clips). Never approve or publish a clip until full A/V playback confirms accent, lip-sync, and clean ending.

## 6. QC Loop

Change one variable per attempt:
- **Route 1 (1–2 wrong elements):** edit in place — `"Change only: [element]. Keep unchanged: composition, camera angle, lighting direction, faces, clothing, and background."`
- **Route 2 (global AI look or 2 failed edits):** drop one device tier (consumer camera → mid-range smartphone → older phone) and regenerate.

Items marked `†` apply **only to adults outside Minor Mode**; in Minor Mode, use Route 2 instead.

| Symptom | Fix |
|---|---|
| Porcelain/plastic skin `†` | `visible pores, uneven skin tone, slight natural redness around nose and cheeks` |
| Studio-lit look | `only the practical room light or one window; far side falls into plain shadow` |
| Cinematic color grade | `flat natural smartphone colors, neutral white balance, no warm golden tint` |
| Everyone posing | `caught mid-sentence or mid-gesture, nobody looking at the lens` |
| Sterile fake room | `ordinary domestic clutter in frame: cables, worn table edges, lived-in objects` |
| Stray text or gibberish | `no readable text, labels, or watermarks anywhere in frame` |
