# Pending Work

Last updated: 2026-11-18
Branch: `finance_launch`
Current focus: make 4 finance videos with the story-first scripts (D-14). Plan step 9 waits behind them.

## Next up
0. **Resume point (2026-11-18): make 4 videos.** Branch `finance_launch`. Read first: `docs/scripts_2026-11-18.md`,
   `docs/motion_video_learnings.md`, D-14, D-15.
   - Videos 1-2 = home loan + SIP, scripts approved ("ok"), bar_chart, 3 rows each. Build the jobs by hand like
     `jobs/vs_job/job_vs_card_2`: `data/best_fit/bar_chart_data.csv` (the CSV block in the scripts file),
     `script/script.json` with `text` + `text_hi` per segment (tags HOOK, SETUP, ITEM_1..3, WINNER, OUTRO).
   - Videos 3-4 = two NEW topics, same method (viewer's own money, a guess he gets wrong, numbers from a formula or a
     primary source). Show the owner the scripts before any voice.
   - Then per job: phase3 -> handoff -> Modal render (commands in item 0b). Phase 3 is a paid ElevenLabs call: tell the
     owner before running it (red line).
   - **Money:** Modal is at $23.53 of the $25 stop (~$1.47 left until 1 Dec); the two geo b-roll renders cost ~$1.56.
     Ask the owner first: wait for the reset, raise the stop, or render one at a time locally (`-q l`, low-RAM rule).
   - First render to check: bar_chart with 10-14 s segments (never rendered); watch for stills (freezedetect).
   - Mixed templates (D-15): only after these, as a two-chapter pilot (donut + bar, loan). Owner may ask for it earlier.
   - Skills: `/gate` before any commit with code, `/handoff` at the end. Not `/myvoice` (owner: scripts are not his
     diary style, motion_video H-033). Open owner questions: H-8.
0b. **Owner's note of 2026-11-17 (videos not postable): still screen, empty space, not his voice.** Built: b-roll layer
   (D-9, `src/broll/`, on by default in Modal renders -> `output/final_broll.mp4`), clone-voice settings (D-10),
   geo winner = the narrated country (D-11). Waiting on **H-6** (valid ElevenLabs key in `.env`). Then re-voice
   both geo jobs (their scripts already carry `text_hi`) and render:
   ```
   .venv/Scripts/python.exe -m src.cli.autoshorts phase3 --job jobs/geo_job/job_geo_universal_2
   .venv/Scripts/python.exe -m src.cli.autoshorts handoff --job jobs/geo_job/job_geo_universal_2
   .venv/Scripts/python.exe -m src.cli.autoshorts phase3 --job jobs/geo_universal/geo_universal_2
   .venv/Scripts/python.exe -m src.cli.autoshorts handoff --job jobs/geo_universal/geo_universal_2
   .venv/Scripts/python.exe -m modal run tools/modal_render.py --jobs jobs/geo_job/job_geo_universal_2,jobs/geo_universal/geo_universal_2 --quality h
   ```
   **Re-voiced in the owner's clone (H-6 done, key fixed by owner) and rendered 2026-11-17 with the no-slop b-roll:**
   `output/final_broll.mp4` in both jobs (Inflation 78.7 s, longest still 0.0 s; Capital Gains 67.8 s, 1.9 s).
   Open: the scripts are the OLD ones, so 'Checkmate' / 'Ise kehte hain dhandha' are still spoken and shown; the Capital
   Gains middle (node4-node10, ~30-60 s) has no b-roll box (tighter free-zone margin). Modal at $23.53 of $25.
   Earlier: rendered 2026-11-17 with b-roll, old voice, for the owner to look at: `jobs/geo_job/job_geo_universal_2/output/final_broll.mp4`
   (longest still 7.8 s -> 1.8 s), `jobs/geo_universal/geo_universal_2/output/final_broll.mp4` (9.0 s -> 2.6 s).
   If phase3 stops on an under-run (the faster v4 read is shorter than a template minimum), add `--skip-underrun`.
   Open: Phase 2 should write `text_hi` itself (D-10); vs_card_2's CSV is in the old lowercase format.
   Script quality (D-12): the motion_video rules are in the Phase 2 craft guide; personas cleaned and b-roll
   redone to no-slop (D-13); port motion_video `voicecheck.py` (pace 2.9–3.4 w/s, pauses, pitch) to check each take.
1. **Resume point.** Plan step 9, In progress, branch `finance_launch` (stay on it). Skills: `/gate`
   before commits, `/handoff` at session end, `/ship` once the owner has seen the RunPod batch.
   - Left in step 9: probe every template's busiest frames for overlaps / Shorts safe zones
     (bottom ~20% UI band). Probe tools: copy the skip-mode sync probe pattern from item 2 below;
     a mid-video frame can be saved from a wrapped `sync_hold` with
     `scene.renderer.update_frame(scene, ignore_skipping=True)` + `scene.renderer.camera.get_image()`.
   - Pre-existing, not fixed: donut hook overruns its slot by 0.79 s and slice3 by 0.13 s (absorbed
     at the next anchor, same at HEAD 1ed3af1a).
   - Not done (out of plan scope): butterfly and sort_card have no cold open / loop card; butterfly
     has no `set_source` (its CSV parser reads only P1/P2).
2. **Modal render is ready (D-8).** The batch below can run on Modal instead of RunPod, in parallel:
   `.venv/Scripts/python.exe -m modal run tools/modal_render.py --jobs jobs/a,jobs/b --quality h`.
   Smoke run: `jobs/_modal_smoke/` (copies; vs_card_2 matches its local render frame for frame).
   Rendered on Modal 2026-11-17, waiting for the owner to watch: `jobs/geo_job/job_geo_universal_2/output/final.mp4`,
   `jobs/geo_universal/geo_universal_2/output/final.mp4`. `jobs/vs_card/vs_card_2` needs its CSV re-extracted (old lowercase format).
   GPU path tested too: `MODAL_GPU=T4` gave a Tesla T4 (logged in `logs/modal_render.log`). It adds cost, not speed.
   Modal was at $21.68 of the $25 stop on 2026-11-17. That leaves about $3 until the month resets.
   **Owner: RunPod visual batch** (steps 5-9, one render each; SFX/captions are now off by default):
   - `python main.py --job jobs/job_0001/job_bar_chart_3 --template bar_chart -q h`
   - `python main.py --job jobs/donut_job/job_donut_breakdown_1 --template donut_breakdown -q h`
   - `python main.py --job jobs/butterfly_job/job_butterfly_chart_1 --template butterfly_chart -q h`
   - `python main.py --job jobs/sort_job/job_sort_card_1 --template sort_card -q h`
   - `python main.py --job jobs/geo_job/job_geo_universal_2 --template geo_universal -q h`
   Look for: winner flash/shake (bar, butterfly), donut centre % rolling up, sort_card HITS/FLOPS
   bins + pill below the underline, geo decimals (33.5%) and the slow map sweep.
   sort_card's value pill only shows when the CSV has a `Value` column (old job has none).
3. Plan step 4 (scan_race 15 fps memory growth): diagnose on RunPod. Notes from the last session:
   3 fps full run is fine and mobject count stays flat; suspect the frame writer queue or Cairo
   buffers. Sweep zero-byte SVGs after any killed render (`find jobs -name "*.svg" -size 0 -delete`).
4. Step 7 India map after H-5; step 10 after H-1.

## Waiting on the owner
H-1 OpenAI billing, H-2 Gemini key, H-3 brand name, H-4 two historical prices, H-5 India map asset, H-8 Phase 2 char ceiling
(`docs/human_decision.md`).
