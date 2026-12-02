# What C:/motion_video learned that this channel can use

Read 2026-11-17 at the owner's request, because this channel's scripts read weak. Sources (all in C:/motion_video):
`.claude/skills/motion-reel/reference/SCRIPT.md`, `.claude/skills/no-slop/SKILL.md`, `docs/video_learnings.md`
("Script", "Voice"), `.claude/skills/motion-reel/scripts/voicecheck.py`, `docs/human_decision.md` (H-023, H-033,
H-034, H-037, H-038, H-061, H-067, H-073). That channel makes hand-drawn explainers, and this one makes data charts,
so the rules below are the ones that carry over. What changed in this repo is listed at the end.

## Voice (the owner's ElevenLabs clone) — applied here as D-10
- Use Eleven v4 with `language_code` "hi", stability 0.65 and similarity 0.82. The owner's range is stability
  0.60–0.70 and similarity 0.80–0.85; 0.65 / 0.82 measured best. v4 takes no style, speed or speaker boost
  (speaker boost lifts the hum in the clone's samples).
- The voice reads Devanagari (`text_hi` here, `say_hi` there), word for word with the Roman line. English words
  stay in Latin (petrol, tax, percent) and are read as English.
- v4 reads about 2.6 words/s, which the owner called slow, so every take is sped up 1.12× with atempo, pitch kept.
  Target 2.9–3.4 words/s.
- Pauses come from punctuation (। ? .); v4 has no `<break>` tags. A good take pauses at least 0.2 s after 70 %+ of
  sentence ends, has pitch movement of at least 2 semitones (std of F0; less is monotone), and no clipping.
  `voicecheck.py` measures all three. **Not ported here yet.**
- Voice energy comes from the script, not the stability slider. Turns, punch lines and commas inside a chain
  raised pitch movement; stability 0.60 against 0.65 changed nothing.
- Pronunciation is not checked automatically; the owner's ear is the check.
- Never write a personal history for the owner ("maine bhi yehi bola tha"). His clone reads it out as fact.

## Topic (biggest lever, measured on 840 Shorts of 7 Indian money channels)
- The promise decides views, not the edit. On the same channel, a Short about **the viewer's own money now** got
  20–250× the views of one about how the economy, a company or a product works: 2.9–9.0M against 6k–40k.
- Pick a question the viewer would guess wrong, about their own money or day, with real demand (H-067).
- For this channel, a country ranking ("capital gains tax by country", "inflation by country") is the low-view
  kind. Put the viewer in it: "₹10 lakh ka profit — kis desh mein kitna tax katega?" ranks the same data and
  makes it his.

## Script rules (SCRIPT.md, owner-approved)
1. **One question** the whole video answers, in one sentence. Every line serves it.
2. **Put the viewer in it.** Start from his salary, his bill, his profit, and walk him through what happens to it.
3. **Explain, don't report.** After a number, say what it means for him ("matlab das lakh pe ek lakh tees hazaar
   tax"). "Croatia. Baarah percent. Europe mein bhi kuch jagah thodi raahat hai." only reports.
4. **Full spoken sentences, one new thing each.** No telegraphic fragments ("Chile. Chaalees percent." ✗).
   Sentences of at most 15 words.
5. **Hook = a curiosity gap, answer withheld** (owner pick, 2026-11-08):
   - an impossible-sounding true fact about the viewer;
   - a twist line of at most 6 words;
   - the question said out loud within the first 25 words (~8 s).
   The answer comes at ~60 % or later; for a ranking, that is the winner.
   Example: "Tumhari FD har saal badhti hai… aur tum har saal thode gareeb hote ho. Kaise?"
6. **Reject a hook if:**
   - the answer is in it;
   - it states what he already knows;
   - the question comes late;
   - it fails the gap test: a fresh model reads only the hook and guesses the answer.
   Write 10 hooks and keep the best.
7. **Delete test:** if a sentence can go and the answer still stands, cut it.
8. **Ending:** answer the hook's question in one line, then one line of what it means for him, then stop.
   - No moral, no outro, no "follow karo", no "comment mein batao" (comment bait is a [B] tell).
   - An earned question is fine: one he answers from his own life, never one that asks him to act on the platform.
9. **Numbers:** in words, lakh and crore (never million or billion), one number per sentence, and each says what it
   means. The voice and the screen say the same figure. Say the condition that makes a number true ("2026 mein").
10. **One name per thing** all video (no synonyms for tax, inflation, profit).
11. **Banned AI tells:**
    - English: "game-changer", "masterplan", "unlock", "navigate", "landscape", "crucial", "shocking",
      "you won't believe", "it's not X, it's Y".
    - Hinglish: "doston aaj hum", "kya aap jaante hain", "chaliye shuru karte hain", "video end tak dekhna",
      "experts kehte hain".
    - Patterns: rhetorical triplets ("rang gehra, jeb halka"), a question every sentence, flowery metaphors
      ("global chessboard"), "!", and a bot take any video could end on ("Checkmate", "Game over", "Ise kehte hain
      dhandha").
12. **Length:**
    - ~90 words / ~35 s held 62 % of viewers where 124 words / 49 s held 46 %.
    - The owner's later rule is 120–170 words / 45–60 s (H-038).
    - This channel's geo videos run 73–78 s / 14 segments, which is long.
13. **Persona:** the owner rejected scripts in his own diary voice ("script mein jaan hi nahi", f09). He wants a
    viewer-first explainer that never feels AI-written.

## No-slop flags that hit this repo's new b-roll layer (D-9) — owner's call
The owner's no-slop list (written for motion_video) marks these as AI tells, and `src/broll/` uses them:
- **Stock-finance decoration [B]:** green arrows, gold-coin piles, rupee signs. The `up`, `coins` and `price` motifs.
- **Counting every number up [m].** Every value pop counts up.
- **The CapCut caption look [B]:** bold all-caps with a stroke or shadow, one word popping at a time. The phrase
  pops are all-caps with a glow.
- **Movement with no reason [B]:** sine bobbing, floating particles. The coin bob and the floating "%" signs.
That list belongs to a hand-drawn paper style; this channel is a neon data style. Whether it applies here is the
owner's decision.

## What changed in this repo (2026-11-17, D-12)
`.agent/context/personas/voice_and_scriptcraft.md` §6–7 now carries items 1–11. Its old rules that contradicted
them are corrected:
- the telegraphic example;
- "billion";
- an OUTRO that asks for a comment;
- a hook that answers right away.
Personas and few-shots are untouched (see pending_work). `voicecheck` is not ported.
