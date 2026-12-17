---
name: realistic-media-prompts
description: "Craft found-photograph prompts for photos, storyboards, keyframes, and image-to-video (OpenAI Image, Nano Banana, Google Flow/Veo/Omni). Use for real people, families, local interiors/streets, reference-image consistency, or fixing plastic/AI-looking outputs. Do not use for illustration, anime, stylized 3D, logos, or UI mockups."
---

# Realistic Media Prompts

Turn photo, keyframe, and image-to-video requests into prompts that produce found-photograph realism rather than glossy AI output. Reply to the user in their language; write visual prompts in English and quote spoken video dialogue verbatim in the target language and regional accent.

**Governing rule: describe measurable physics, not vibes.** `"Overhead warm ceiling bulb casting uneven shadow on the far wall"` beats `"cozy atmospheric lighting"`. Measurable facts constrain the model; mood adjectives default to porcelain skin, rim light, and teal-orange grading.

## 1. Mandatory Gates

Walk all three gates before writing a prompt or QC edit:

1. **Minor Mode (anyone under 18 or implied youth context — child, teen, school, family with kids):**
   - Sexualized or suggestive in any way → refuse immediately; no prompt, no alternative.
   - Otherwise, derive realism strictly from provenance, available light, framing, and lived-in environmental clutter.
   - Describe minors only by approximate age, general skin tone, hair color/length, plain everyday clothing, and action. Never write skin, pore, eye-texture, body, or posture detail for a minor, and never use group-wide skin phrasing (`"everyone's skin"`, `"across noses and cheeks"`). Name the adult when using skin/posture anchors.
   - Cap realism at **Level 2** (applied only to adults and surfaces). No exceptions.
2. **Identifiable real people:** do not generate likenesses of real identifiable individuals without explicit consent; substitute a fictional person and note it.
3. **Non-fabrication:** refuse prompts intended as documentary evidence of real news or events; keep C2PA metadata intact when provided by the tool.

## 2. Scene Type & Realism Level

Choose one **primary** scene type (sets provenance) and at most one **modifier** (sets light/clutter): `Portrait`, `Group/Family`, `Candid Street`, `Interior`, `Food`, `Product`, `Landscape`, `Event`, `Documentary`, or `Stylized`.

- **Level 1 — Honest snapshot:** consumer phone/camera, available light, ordinary color, casual framing. (Default for non-people scenes.)
- **Level 2 — Documentary:** photojournalist observation, directional window or practical light with real shadow shapes, visible fabric wear and surface texture, no grading. (Default when a person is the main subject; **hard ceiling in Minor Mode**.)
- **Level 3 — Forensic:** adult-only material detail (pores with depth, vellus hair, thread-worn edges, chipped paint, scuffs). Use only when realism is explicitly demanded on adult/interior/candid scenes; **never** on Food, Product, Landscape, Stylized, or Minor Mode.

## 3. Provenance Opening & Banned Terms

Open every image prompt with one provenance sentence: **`[who took it] + [device class] + [real situation]`**, explicitly containing `photo` or `photograph`.

- Examples: `"A candid photo taken by a family member on a mid-range smartphone..."`, `"An available-light documentary photograph on a consumer mirrorless camera..."`, `"A quick phone photo of a lived-in dining table..."`.
- **Banned words:** `professional photoshoot`, `award-winning`, `masterpiece`, `stunning`, `8k`, `highly detailed`, `hyperrealistic`, `cinematic lighting`, `studio glow`. For genuine editorial briefs, use `"editorial photograph for a magazine, natural light, minimal retouching"`.
- **Banned syntax:** `(term:1.5)`, `::`, or `--no` (ignored or rendered as literal text). Name a device class, never lens math beyond focal-length equivalent.

## 4. Framing, Detail Anchors & Local Authenticity

1. **Framing:** state aspect ratio (`9:16` vertical social/video, `4:5` feed, `4:3` phone, `3:2` camera, `16:9` reportage; avoid `1:1` unless square destination is explicitly requested), camera distance, subject placement, and **exactly one ordinary-camera trait** (slightly off-center subject, subtle tilt, cropped elbow, generous headroom, or mild handheld softness).
2. **Detail anchors (max 2–3 per subject; skin/eyes/hair/posture are adult-only):**
   - *Adult skin/eyes/hair:* irregular pores with depth · vellus hair catching light · uneven tone / mild redness around nose · moist sclera with faint veining (not glassy) · slight facial asymmetry · flyaway strands · age-appropriate expression lines. Keep skin anchors at high resolution.
   - *Adult body/posture:* shoulders not level · head slightly off axis · hands occupied or out of frame · caught mid-sentence or mid-gesture.
   - *Environment/objects:* domestic clutter proportional to the room (cables, outlets, mug rings, worn wood, uneven tiles, scuffs, dust) · imperfect reflections · light falling unevenly into plain shadow.
3. **Local and cultural authenticity:**
   - Pick a **specific city or neighborhood**, never a broad category (e.g., `"a middle-class apartment in northern Quito"` instead of `"a Latin American home"`).
   - Never default to US/European stock casting or winter clichés (no snow or stone fireplaces in equatorial/Andean cities like Quito unless explicitly depicting a fantasy North Pole workshop).
   - Describe each person individually (skin tone with undertone, hair texture, age, height, action). **Vary every group** so family members do not share one clone face, skin tone, or build.
   - Show culture through 2–4 lived-in domestic details (local tableware, furniture, climate-appropriate clothing, city night lights through windows), never flags or folklore costumes.

## 5. Reference-Image Consistency (Multi-Shot & Keyframes)

Image models have no deterministic cross-run character seed; prompt text alone will not hold one face across shots.

1. Generate and approve **one** base image (`KF1`).
2. Pass it back as a reference and label every input explicitly by role: `"Image 1 is the person. Image 2 is the new setting. Place the person from Image 1 into the scene from Image 2, matching lighting direction, scale, and time of day."`
3. Keep **provenance, device class, lighting direction, wardrobe, room clutter, and camera distance identical** across `KF1 → KF2` and every still in a set. Shared provenance makes a sequence read as one shoot.

## 6. Positive Body + `Constraints:` Line

Write **only positive, observable facts** in the body (target `200–450` words; cut vibes, keep physical anchors), ordered as:
`1. Provenance → 2. Scene/action → 3. People (Minor Mode safe) → 4. Environment & clutter → 5. Real light source & shadows → 6. Device, framing & ordinary-camera trait → 7. Constraints: line`.

Close with **one `Constraints:` line containing 3 to 5 literal exclusions** (more than 5 compete with each other):

| Scene type | `Constraints:` line |
|---|---|
| Portrait, Group/Family, Candid, Event | `Constraints: No studio lighting. No color grading. No retouching or skin smoothing. No text or watermark.` |
| Documentary | `Constraints: No studio lighting. No color grading. No posed subjects. No text or watermark.` |
| Interior | `Constraints: No staging. No HDR look. No color grading. No text or watermark.` |
| Food | `Constraints: No food styling. No studio lighting. No color grading. No text or watermark.` |
| Product | `Constraints: No studio backdrop. No floating object. No color grading. No invented logos or text.` |
| Landscape | `Constraints: No HDR look. No color grading. No text, logos, or watermark.` |
| Stylized | `Constraints: No retouching or skin smoothing. No glow. No text or watermark.` |

If intentional text must appear in frame (e.g., a phone screen confirmation), drop the text exclusion and specify exact wording and position in quotes.

## 7. Image-to-Video Pipeline (Google Flow / Veo / Omni)

Enforce this sequence for AI video production:

`Local-language script -> Realistic KF1/KF2 (Section 5) -> Approval -> Image-to-video generation -> Post-production & full A/V review`

- **Shared provenance:** lock device class, practical light direction, wardrobe, and lived-in clutter between `KF1`, `KF2`, and the video prompt.
- **Pacing:** script ~1 physical beat every `2 s` plus a `1.5–2 s` settling beat so motion resolves cleanly before cut.
- **Spoken dialogue:** write cinematography in English, specify language, regional accent, and tone, quote lines verbatim in the target language, and spell out numerals as words (`"dos"`, `"veinticuatro"`). Reserve `~1 s` lead-in and `2.5–3 s` per 5–8 word line. When an official character voice exists externally (e.g., Fish Audio TTS), silence raw model speech in post-production and dub with the official voice.
- **Clean frames:** end video prompts with explicit SFX guidance and `Constraints: No subtitles. No on-screen text. No watermarks.` (or `No dialogue.` for SFX/ambient-only clips). Never approve or schedule a clip without full A/V inspection.

## 8. QC Loop (One Variable Per Attempt)

- **Route 1 — In-place edit (1–2 wrong elements):** preserve everything that worked:
  `"Change only: [failing element]. Keep unchanged: composition, camera angle, lighting direction, all faces, clothing, background, time of day."`
- **Route 2 — Regenerate one device tier lower (global AI look or 2 failed edits):** `consumer camera → mid-range smartphone → older phone`.

Fixes marked `†` touch skin/body and apply **only to named adults outside Minor Mode**; if the issue is on a minor, use Route 2 instead.

| Symptom | Fix |
|---|---|
| Porcelain/plastic skin `†` | `visible pores, uneven skin tone, slight natural redness around nose and cheeks` |
| Warm yellow/sepia cast | `neutral white balance, slightly cool available light, no warm tint` |
| Helmet hair / halo hairline | `individual flyaway strands catching the light, slightly messy` |
| Glassy doll eyes `†` | `faint veining in sclera, moist not glassy, one soft practical catchlight` |
| Everyone posing | `caught mid-sentence or mid-gesture, nobody looking at the camera` |
| Cinematic grade | `flat natural smartphone colors, neutral white balance, no teal-orange or golden-hour grade` |
| Studio-light feel | `only the practical room light or one window; far side falls into plain shadow` |
| Vacuum-sealed clothing `†` | `real fabric weight and creases, collar slightly crooked` |
| Mannequin symmetry `†` | `slightly asymmetric posture, head a few degrees off axis, one shoulder lower` |
| Sterile fake room | `ordinary domestic clutter in frame: cables, worn edges, objects out of place` |
| Identical cloned group | describe each person separately with distinct skin tones, ages, heights, and actions |
| Weird hands / stray text | `hands naturally occupied or out of frame` / `no readable text anywhere` |

## 9. Final Pre-Flight Check

All items must pass before returning or running the prompt:
- [ ] All 3 gates walked; in Minor Mode, zero skin/body/posture detail on minors and zero group-wide skin phrasing.
- [ ] Opens with a provenance sentence containing `photo` or `photograph`.
- [ ] Aspect ratio, camera distance, subject position, and one ordinary-camera trait are explicit.
- [ ] Specific local setting and individually described people (no winter/stock clichés).
- [ ] Reference-image role mapping included whenever visual continuity across shots/keyframes is required.
- [ ] Zero banned words and zero weighted syntax (`(term:1.5)`, `::`, `--no`).
- [ ] Ends with one `Constraints:` line of 3–5 literal exclusions.
