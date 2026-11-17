# Session Log

## 2026-11-18
- **Did:** Claude as the Phase 2 writer. v1 scripts (home loan tenure, SIP start age) rejected as technical; postmortem found the
  cause (writing to the char ceiling). Re-read C:/motion_video in full and rewrote both story-first; owner said "ok".
  Haiku gap test on 6 hooks. `docs/scripts_2026-11-18.md` (final), `docs/scripts_2026-11-17.md` (marked rejected).
- **Decisions:** D-14 (story-first scripts), D-15 (mixed templates = chapter jobs); H-8 opened (char ceiling).
- **Open:** 4 videos next session; Modal ~$1.47 left before the Dec reset; bar_chart with 10-14 s segments not rendered yet.
- **Next:** `docs/pending_work.md` item 0.

## 2026-11-17 (2)
- **Did:** Acted on the owner's handwritten note: the two geo videos are not postable (still screen, empty space, not his voice).
  Measured the problem: freezedetect found 4-9 s still spans, and the hook/setup ran 0-12 s on a near-empty screen. Built the b-roll
  layer `src/broll/` (D-9): free-zone finder, rule planner, HyperFrames motif library with value count-ups and phrase pops, a push-in
  where there is no room, and an ffmpeg overlay. It runs inside the Modal render. Moved Phase 3 to the owner's clone-voice settings
  from C:/motion_video (D-10) and wrote Devanagari `text_hi` for both geo scripts. geo now crowns the narrated winner (D-11).
  Fixed the stale `pad_ms` kwarg in `phase3_audio/tests_offline.py`.
- **Decisions:** D-9, D-10, D-11; H-6 opened (this repo's ElevenLabs key is invalid; copying motion_video's key was blocked).
- **Checks:** pytest pipeline/core/phase2 194 passed. Offline phase3 + handoff kept `text_hi` and wrote `data_csv` with `/`.
  An 18 s local overlay rendered in 55 s and composited with the audio stream-copied and the length the same.
- **Result:** both geo videos re-rendered on Modal with b-roll (old voice): longest still 7.8 -> 1.8 s and 9.0 -> 2.6 s;
  the winner cards match the voice. Modal $21.97 of the $25 stop.
- **Next:** `docs/pending_work.md` item 0.

## 2026-11-17
- **Did:** Phase 4 on Modal (`tools/modal_render.py`, the cartoon project's account). Two finance videos rendered at `-qh` there: `jobs/geo_job/job_geo_universal_2` "Top Inflation 2026" (72.9 s) and `jobs/geo_universal/geo_universal_2` "Global Capital Gains" (78.4 s). Fixed four bugs that hid on Windows or went silent: audio name case, backslash `data_csv`, a missing emoji font, and geo countries without coordinates (8 Capital Gains rows plus "United States" were dropped with no warning).
- **Decisions:** D-8.
- **Open:** `jobs/vs_card/vs_card_2` (401k vs Roth) has an old lowercase CSV (`metric,p1_value`, winner `p1`), so vs_card refuses it. Not rendered. The Modal client hung twice with no container started; rerunning fixed it both times.
- **Next:** the owner watches the two videos; `docs/pending_work.md` item 1.

## 2026-11-09 (session 3)
- **Did:** plan steps 5, 6, 8 done; step 7 done except India map; step 9 started (bar pill, sort pill, geo ticker). Gate green; drift 0.00 s on bar, butterfly, sort_card, geo.
- **Decisions:** D-7; H-5 opened (India map asset).
- **Open:** step 9 probe sweep; step 4 on RunPod; RunPod visual batch for steps 5-9; H-1..H-5.
- **Next:** `docs/pending_work.md` item 1.

## 2026-11-09 (session 2)
- **Did:** verified plan step 3 (bar + donut `-q l` renders, scan_race `-s` probes, segment-end drift 0.00 s in scan_race + butterfly); fixed donut ring/label showing through the hook card.
- **Decisions:** none new.
- **Open:** bar_chart "TOP 3 LOCKED" pill over x-axis ticks (step 9); scan_race 15 fps memory (step 4); H-1..H-4.
- **Next:** `docs/pending_work.md` item 1 (plan step 4).

## 2026-11-09
- **Did:** first finance video (Gold vs Bitcoin, `jobs/vs_job/job_vs_card_2`); `src/fx.py` effects library; vs_card hero re-edit; cold open/loop on bar, donut, scan_race; drift-free sync in scan_race + butterfly; loudnorm -14 LUFS in `main.py`; devsystem tracking set up.
- **Decisions:** D-3, D-4, D-5, D-6 (`docs/decision.md`).
- **Open:** scan_race 15 fps memory growth (plan step 4); H-1..H-4.
- **Next:** `docs/pending_work.md` item 1.
