# Waiting on the owner

## H-1 (open) Turn on OpenAI billing
OpenAI returns `billing_not_active` on every call, so Phase 1 (topic/data) and Phase 2 (script)
cannot run. Blocks plan step 10. Fix at platform.openai.com -> Billing.

## H-2 (open) Gemini key is invalid
Returns "API key not valid". Renew it, or drop the Gemini A/B option.

## H-3 (open) Brand name and handle
Top-left still says "BIGDATA LEAK". Set `BRAND_NAME` / `BRAND_HANDLE` in `src/config.py`.

## H-4 (open) Check two historical prices before posting the Gold vs Bitcoin video
Nov 2016 and Nov 2021 gold/BTC prices in `jobs/vs_job/job_vs_card_2` came from model knowledge,
not a fetched source (`data/best_fit/sources_audit.json`). Red line #1.

## H-5 (open) India states map asset
`assets/svgs/world.svg` is a 21 KB single-outline map; zoomed to India it is a blob, and Indian
state data all pins to one point. Needs an India states map asset: pick the source and licence,
and confirm it shows the official Survey of India boundary (J&K, Ladakh, Arunachal) before any
India map is published. Blocks the rest of plan step 7.


## H-6 (decided 2026-11-17: owner replaced the key) This repo's ElevenLabs key is invalid (401)
`.env` `ELEVENLABS_API_KEY` returns "Invalid API key". C:/motion_video's key works (creator plan,
about 159k characters left on 2026-11-17), but copying a key between projects was blocked, so
the clone voice (D-10) has not been made yet. Put a valid key in this repo's `.env`, then run the
two re-voice commands in `docs/pending_work.md` item 1.

## H-7 (decided 2026-11-17: (a), D-13) Clean the personas of the tells the new script rules ban?
`witty_strategist` and `savage_roast_master` (lexicons and system-prompt few-shots) teach "Checkmate", "Game over",
"asli masterplan", "chessboard" and "billion". Those are the lines that made the Capital Gains script read weak,
and D-12's guide now bans them. Because the persona sits beside the guide in the same prompt, the model gets both.
Options: (a) Claude rewrites the few-shots and lexicons to the new rules; (b) keep the personas and accept the
mixed signal; (c) the owner rewrites them.

## H-8 (open) Phase 2 char ceiling for the OpenAI writer
Story-first scripts (D-14) run 45-83 chars over `max_chars` in every segment. Hand-written scripts are fine; the OpenAI
writer path is not. Options: (a) raise `max_extra_sec` (3.0 now, `.agent/context/template_timing_registry.yaml`) to ~8,
(b) drop the ceiling and keep the floor. Not verified: how bar_chart renders a 10-14 s segment.

