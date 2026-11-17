# Decisions

## D-1 (2026-11-03) Single niche: finance, Hinglish, India-first
Owner decision. Chart engines kept, hacker/leak skin replaced. Plan: `~/.claude/plans/pasted-content-id-3a71-mein-chatha-linear-beacon.md`.

## D-2 (2026-11-06) Hook-first: no brand intro card
`INTRO_ENABLED = False` in `src/config.py`; title/data on screen at t=0. Commit b1d3d9c5.

## D-3 (2026-11-08) One shared effects library, driven by CSV meta
`src/fx.py` holds count-up, shake, slam, pop, flash, fly, progress pips, cold open, loop card.
Templates opt in through CSV meta keys `HOOK_STAT/HOOK_LINE/HOOK_SUB` and `OUTRO_Q/OUTRO_SUB`.
Effects only on beats (reveal, twist, winner), never on every line.

## D-4 (2026-11-08) Captions, SFX and BGM are out of this repo
Owner decision: the owner's separate system adds them. This repo delivers animation + voice.

## D-5 (2026-11-08) Every template anchors segment ends to the master clock
`sync_hold` / absolute `TL.target_elapsed` instead of relative `TL.remaining()` holds, so an
animation overrun cannot drift later segments. Done for vs_card, bar, donut, scan_race, butterfly.

## D-6 (2026-11-09) devsystem tracking, tier standard
Owner decision. Context: `docs/project_context.md`. Config: `.claude/devsystem.json`.

## D-7 (2026-11-09) Captions and SFX are opt-in flags; sort_card carries a numeric Value
Reversible default by Claude. `main.py` mixes SFX / burns captions only with `--sfx` / `--captions`
(every existing job.json still says `enabled: true`, so a handoff-only change could not honour D-4).
sort_card rows get a `value` (number, required in the extraction schema, optional in the CSV) and
meta `UNIT`, shown as a count-up on the card.


## D-8 (2026-11-17) Phase 4 renders run on Modal, CPU by default
Owner asked to render on the Modal GPU from `C:/AI_CARTOON_0_COST`. `tools/modal_render.py`
uses that account (shared $25/month stop, the cartoon project's D-110; it refuses to start at $24),
one CPU container per job, in parallel. GPU is opt-in (`MODAL_GPU=T4`). It is not the default
because Manim's Cairo renderer is 100% CPU, so a GPU only idles and bills.
Linux showed two Windows-only bugs, now fixed. In `main.py`, audio is aliased when its case
differs (HOOK.mp3 vs hook.mp3). In `main.py` and `handoff.py`, a backslash `data_csv` becomes
forward slashes. The backslash path had made templates silently render the demo CSV.

## D-9 (2026-11-17) B-roll is a HyperFrames overlay on the finished render, placed where the frame is empty
Owner note (2026-11-17): the videos cannot be posted while the screen sits still. The fixed templates
leave space empty and hold for 4-9 s between reveals. Build supporting b-roll (Remotion or HyperFrames,
our pick) and put text and b-roll in the empty side. `src/broll/` (run as `python -m src.broll --job ...`,
and by default inside `tools/modal_render.py`) reads the rendered `final.mp4`. Its parts:
- `zones.py` finds the largest rectangle the template leaves empty for each segment. It works under
  the title and above the caption band (y 230-1340), because captions always sit at the bottom
  (subtitle_engine H-108).
- `plan.py` picks, per segment, a motif from the line's words and the numbers said in it (counted up
  from the data row). It adds phrases of 6 words or fewer (10 for the hook), timed by the audio's pauses.
- `build.py` writes a HyperFrames page (`web/`: motif library, GSAP runtime, template fonts and
  palette). It renders transparent PNG frames and overlays them with ffmpeg; the audio is stream-copied.
  Where no rectangle is free, it pushes in 5 % slowly instead.
- The last two segments (the result card over a dim) may use the dimmed area on a dark panel.
No LLM, no API cost; the overlay is about 10 frames/s per Chrome worker.
Tuned after the first Modal run (the longest still went from 9.3 s to 4.7 s, not under 2.5 s):
- Every box gets a motif beat (a punch and a ring burst) at least every 2 s that no pop fills.
- A segment with no room tries its later or earlier half; the winner's dim lands late in the segment.
- The push-in is a 6 s in-and-out breath instead of one long creep.
- A segment with no number in its name takes the data row its text names, so the winner shows
  "33.5%"; a number read out with no data row is never shown spelled out.
Rejected: Manim b-roll scenes (the old plan; slower and weaker typography), stock footage (off-brand),
editing each of the 7 templates (one generic layer fixes all of them), and Remotion (React project
plus licence terms, where HyperFrames was already installed).

## D-10 (2026-11-17) Phase 3 speaks with the owner's clone, using C:/motion_video's settings
Eleven v4, `language_code` hi, stability 0.65 and similarity 0.82 (motion_video H-034/D-040 and its
best-measured take). There is no style, speed, speaker boost or request stitching on v3/v4. Each take
is sped up 1.12x with atempo. Each script segment may carry `text_hi`, the same words in Devanagari
with English words kept in Latin; Phase 3 speaks it when present and falls back to the Roman `text`.
The internal pause cap goes from 260 to 400 ms, keeping v4's sentence pauses. The voice id defaults
to `.env` `ELEVENLABS_VOICE_ID`. Not done yet: Phase 2 does not write `text_hi` itself (an LLM call;
OpenAI billing is off, H-1). For now Claude writes it per job.

## D-11 (2026-11-17) geo_universal crowns the country the winner line names
The template always crowned the maximum and labelled it "HIGHEST". The Capital Gains script crowned
Papua New Guinea (0 %, the lowest), so the screen said "HIGHEST CHILE" while the voice named another
country. The winner card now takes the data country named in the winner segment's text, labelled
LOWEST, HIGHEST or WINNER by its value; with no name in the text it falls back to the maximum.
`src/geo_data/map_coords.py` gained the 8 Capital Gains countries, "United States" and "Taiwan".
An unknown country now prints a warning instead of disappearing silently.

## D-12 (2026-11-17) Phase 2's craft guide takes the owner's script rules from C:/motion_video
The owner asked for motion_video's voice and script rules to be read and the useful ones saved, because this
channel's scripts read weak. Full notes: `docs/motion_video_learnings.md`.
`.agent/context/personas/voice_and_scriptcraft.md` (v1.1), which goes first into every Phase 2 system prompt, now adds:
- put the viewer in it, and explain rather than report;
- full sentences of at most 15 words, and the delete test;
- the hook is a curiosity gap whose answer is held until the winner;
- lakh and crore, never billion;
- an outro with no comment bait and no slogan;
- the banned AI tells.
Its telegraphic example ("NVIDIA. Ninety-five. Sabse upar.") is now marked wrong. The file is hashed into the
Phase 2 inputs, so the next run re-writes instead of reusing a cache. Untested against a real LLM (H-1).
Not changed (owner's material): the personas still teach "Checkmate", "Game over", "masterplan", "chessboard" and
"billion", which contradicts §7 (H-7).

## D-13 (2026-11-17) Personas cleaned; the b-roll follows the owner's no-slop list
Owner, asked whether to apply both: "yes do both".
- **Personas (closes H-7):** the three lexicons and system prompts lose "Checkmate", "Game over", "masterplan",
  "chessboard", "billion" and the bot closers. Their hooks are now curiosity gaps about the viewer's money, and their
  closes say what it means for him. The six few-shots are rewritten in full sentences of at most 15 words, with
  numbers in words and lakh/crore. The witty sort_card example is now two bins, not tiers (sort_card is a two-group
  sorter).
- **B-roll (supersedes D-9's look; placement, timing and the overlay pipeline stay):**
  - stock icons are gone (arrows, coin stacks, rupee tag, globe, crown, warning, "?") along with every count-up;
  - a number is a bar from a zero line, its length the value, at one px-per-unit for the whole video;
  - a phrase is sentence case with no glow or shadow, and a seeded pen line underlines its key word;
  - the winner gets ONE red verdict stamp;
  - the metronome beats and gap push-in are replaced by camera reframes on the spoken words plus a slow breath
    (no-slop "nl": a camera that never fully stops);
  - one accent (blue) and one red (the stamp).

## D-14 (2026-11-18) Scripts are written story-first, then cut into segments
Owner rejected the 2026-11-17 scripts as "technical, no person behind it"; the cause was writing to the per-segment char
ceiling (`llm_writer.py` HARD CEILING, `timing.py` max = (mnd + 0.2 + 3.0 s) x 15 cps). The method from C:/motion_video
`SCRIPT.md` now applies: one flow of 120-170 words in the second person, hook question within 25 words, answer at ~60 %+,
a turn before it, every term explained once, an earned last question, no advice. Spoken numbers are the floor of the exact
value and the CSV shows the same floor. Hand-written scripts skip the ceiling (only `llm_writer.py` reads `max_chars`).
Postmortem and the approved scripts: `docs/scripts_2026-11-18.md`. Owner: "ok".

## D-15 (2026-11-18) A mixed-template video is chapter jobs joined by ffmpeg, not full renders cut by hand
Owner's idea: render all templates, cut pieces by hand, join with ffmpeg, "agar ye idea acha nhi hai tou skip karo".
Claude's call: keep the idea, change the method. A full render's voice belongs to its own script, so a cut piece carries
lines from a different story, and rendering whole videos to keep a slice spends Modal money (at $23.53 of $25).
Instead each chapter is its own small job with only its part of the script, rendered alone, then joined with ffmpeg
concat (same pipeline, same codec and fps). Cold open only in chapter 1 (HOOK_STAT meta), loop card only in the last
(OUTRO_Q meta). Every chapter still needs the template's full tag order (HOOK..OUTRO), so a chapter is ~15-20 s at least.
Not built yet; first a two-chapter pilot (donut + bar, loan topic) after the single-template videos.

