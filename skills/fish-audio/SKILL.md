---
name: fish-audio
description: "Synthesize speech, clone voices, and troubleshoot Fish Audio API and web Voice Cloning (TTS models s3-pro / s3-pro-free, S3 expressive tags, zero-shot MessagePack references, POST /model scopes, and separate API vs web credits). Use when integrating Fish Audio TTS, cloning a voice from audio/video, debugging 402/403 errors, or recording Fish Audio field learnings."
---

# Fish Audio TTS and Voice Cloning

Synthesize expressive speech and clone voices with Fish Audio (`api.fish.audio` and `fish.audio/app`). Record newly observed endpoint behaviors, scope boundaries, and audio quirks in [references/field-notes.md](references/field-notes.md) as you iterate.

## 1. Credentials, scopes, and credit separation

- Keep `FISH_API_KEY` and target `reference_id` strictly server-side; never expose them in client bundles, logs, or tracked files.
- Use least-privilege API key scopes and handle scope errors cleanly:
  - `POST https://api.fish.audio/model` requires `models:write` (missing scope returns HTTP `403` `api_key_scope_forbidden`).
  - `GET https://api.fish.audio/wallet/self/api-credit` and `/wallet/self/package` require `billing:read` (missing scope returns HTTP `403` `api_key_scope_forbidden`).
  - `GET https://api.fish.audio/model?self=true` and `POST https://api.fish.audio/v1/tts` work with read/TTS scopes.
- **Developer API credits and web/Creative subscription credits are separate wallets:**
  - `model: s3-pro` over `api.fish.audio/v1/tts` consumes **Developer API credit** (`fish.audio/app/developers/billing`); without API credit it returns HTTP `402` even when the user's web/Creative subscription has credits.
  - Fall back to `model: s3-pro-free` over the API (note `402` error text may still cite the legacy alias `s2.1-pro-free`), or add Developer API credit before enabling `s3-pro` in production.

## 2. Text-to-speech (`POST https://api.fish.audio/v1/tts`)

- Send `POST https://api.fish.audio/v1/tts` with headers:
  - `Authorization: Bearer <FISH_API_KEY>`
  - `model: s3-pro` or `s3-pro-free`
  - `Content-Type: application/json`
- Send JSON body: `{ "text": "...", "reference_id": "<voice_id>", "format": "mp3", "mp3_bitrate": 64, "latency": "balanced" }`.
- Validate the audio response before caching or streaming: enforce bounded byte length, verify `Content-Type` (`audio/*` or `application/octet-stream`), and check MP3 magic bytes (`ID3` or 11-bit frame sync: `byte[0] === 0xFF` and `(byte[1] & 0xE0) === 0xE0`).
- **S3 expressive tags (recommended LLM-sanitizer guardrails):** Enforce a strict allowlist of English bracketed tags in the text generator and sanitize before sending to Fish Audio:
  - Primary emotions (`[happy]`, `[excited]`, `[delighted]`, `[proud]`, `[moved]`, `[grateful]`, `[calm]`, `[empathetic]`, `[hopeful]`, etc.) belong only at sentence start (max 1 per sentence, never contradictory emotions together).
  - Tone and audio effects (`[emphasis]`, `[whispering]`, `[soft tone]`, `[laughing]`, `[chuckling]`, `[break]`, `[long-break]`): place `[emphasis]` directly before the target word, keep `[break]`/`[long-break]` strictly between spoken words (never leading or trailing), and always follow `[laughing]` or `[chuckling]` with spoken text (never emit bare laughter tags).

## 3. Voice cloning (zero-shot preview vs persistent model)

- **Prepare clean reference audio first:**
  - Isolate a single speaker with zero background music, room reverb, crackling, or SFX.
  - Export mono 48 kHz PCM `.wav` (`ffmpeg -i input.mp4 -vn -ac 1 -ar 48000 -c:a pcm_s16le sample.wav`). Provide at least `10 s` of clear speech (ideally `15–30 s` with ~`0.5 s` pauses between sentences); trim dead edge silence longer than `1.0 s` while preserving ~`0.3 s` lead-in and tail margins.
  - Produce a verbatim transcript of the spoken reference audio with numerals spelled out in the target language (for example `"veinticuatro"` instead of `"24"`). Fish Audio inherits regional cadence and accent directly from the reference speaker.
- **Zero-shot preview without saving a model (`POST /v1/tts` with `Content-Type: application/msgpack`):**
  - Use MessagePack binary encoding (not JSON/base64) to send `{ text, format, mp3_bitrate, latency, references: [{ audio: <raw binary bytes>, text: "<verbatim transcript>" }] }` where `audio` is a MessagePack `bin` payload.
  - Works on `s3-pro-free` with a TTS-only API key (no `models:write` needed) for A/B listening before creating a permanent model. If the WAV upload returns HTTP `413` or `400`, retry with 128 kbps MP3 bytes.
- **Persistent model via API (requires `models:write`):**
  - Send `POST https://api.fish.audio/model` as `multipart/form-data` (let the HTTP client generate the boundary) with `type=tts`, `title`, `train_mode=fast`, `visibility=private`, `enhance_audio_quality=true`, `voices=@sample.wav`, and `texts="<verbatim transcript>"`.
  - Capture `_id` (or `id`) and poll `GET https://api.fish.audio/model/<id>` until `state === "trained"`.
- **Persistent model via web UI (uses web/Creative credits):**
  - When the API key lacks `models:write` or credits live in the web subscription, ask the human to sign in at `https://fish.audio/app/voice-cloning/` (never bypass login or 2FA), upload the prepared `.wav` and verbatim transcript, save the voice, and record the resulting voice ID (`reference_id`).

## 4. Verify and update field notes

- Verify synthesized or extracted `.mp3`/`.wav` tracks locally with `ffprobe` (confirm expected duration, codec, sample rate, and channel count) and `ffmpeg -i <file> -af volumedetect -f null -` (confirm non-silent speech `max_volume > -30 dB` without clipping).
- Append new generic API quirks, HTTP error behaviors, or voice-cloning findings to [references/field-notes.md](references/field-notes.md) — never record API keys, voice/model IDs, emails, credit balances, or private URLs.
