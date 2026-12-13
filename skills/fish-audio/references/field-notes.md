# Field notes

Update this file when a live Fish Audio API call or voice-cloning run reveals an undocumented constraint, scope boundary, or audio lesson. Keep notes strictly generic: never record API keys, voice/model IDs, emails, credit balances, or private URLs.

## 2026-12-13 — API scopes, separate wallets, MessagePack zero-shot, and accent cloning

### Observed API scope and wallet probes

| Call | Observed result |
|---|---|
| `GET /model?self=true&page_size=5` with standard read/TTS key | `200`, returns owned voice items |
| `POST /model` without `models:write` scope | `403`, `{"code":"api_key_scope_forbidden","required_scope":"models:write"}` |
| `GET /wallet/self/api-credit` and `/wallet/self/package` without `billing:read` | `403`, `{"code":"api_key_scope_forbidden","required_scope":"billing:read"}` |
| `POST /v1/tts` (`model: s3-pro`) with zero Developer API balance | `402`, insufficient API credit (message notes API credit is separate from web subscription and points to `s3-pro-free` / `s2.1-pro-free`) |
| `POST /v1/tts` (`model: s3-pro-free`, JSON `reference_id`) | `200`, valid 64 kbps MP3 audio |
| `POST /v1/tts` (`model: s3-pro-free`, `Content-Type: application/msgpack` inline `references`) | `200`, valid 64 kbps MP3 audio without `models:write` |

### Zero-shot MessagePack preview and cloning lessons

- **Raw `bin` bytes in MessagePack:** `POST /v1/tts` with `Content-Type: application/msgpack` accepts inline `references: [{ audio: <Uint8Array/Buffer>, text: "<transcript>" }]` directly using a ~`13 s` mono 48 kHz PCM `.wav` reference (`enhance` happens server-side on persistent clones, so clean input audio matters even more for zero-shot previews).
- **Regional accent follows the reference, not the text prompt:** Fish Audio inherits regional cadence (e.g., Ecuadorian/Quiteño Spanish) from the reference speaker. Ensure the reference sample itself carries the desired accent and vocal warmth before cloning.
- **Strip ambient beds before cloning:** AI video clips often embed fireplace crackling, chimes, or room reverb; even subtle non-speech beds degrade clone clarity. Prompt video/audio sources for a dry studio room and trim edge silences >`1.0 s` while preserving ~`0.3 s` lead-in and tail margins (`>= 10 s` total).
- **Verbatim transcription alignment:** Verify the exact spoken text (spelling out numerals such as `"veinticuatro"`) before passing `texts` / `references[].text` so text-to-audio alignment does not drift.
- **Emotion tags raise pitch on zero-shot clones:** High-energy tags such as `[happy]` at sentence start can lift vocal pitch noticeably on zero-shot clones; audition deep or elderly voices with a neutral lead-in first.
- **Audition existing catalog voices before cloning:** Query `GET /model?language=<lang>&tag=<tag>&sort_by=task_count` to audition community-trained voices directly via `reference_id` on `s3-pro-free` before spending time or credits building a custom clone.
