# Silhouette Theatre workflow

How we make **Cinematic Silhouette Paper Theatre** reels: 2D paper-puppet films where every frame is rendered by code. The format is 1080x1920, 24 fps, H.264, about 2 minutes, made for Reels and Shorts.

AI is used only for **static art** (puppet masters, sets, props) and as a **creative reviewer**. No generative video is used: a browser canvas renderer draws, animates and lip-syncs every frame.

This repo documents the workflow only, not the engine code or the assets.

---

## The idea in one picture

```
reference reel ──> storyboard (shot list + speakers)
                         │
AI still art ──> master-first puppets + sets  (cast/, sets/)
                         │
shot-data scripts ──> episodes/<ep>/film.json  (shots, cameras, actor keys, mouth cues, captions)
                         │
canvas page (film.js + puppet2.js + paper.js) ──> window.render(t) ──> frame renderer ──> silent MP4
                         │
ffmpeg mux with audio (loudnorm, apad) ──> master MP4
                         │
review gates: owner OK + AI reviewers (ChatGPT / Gemini watch the MP4)
```

## Studio layout

| Folder | What it holds |
|---|---|
| `workflow/` | The method: `SKILL.md` (steps), `USER_RULES.md` (owner orders), `PIPELINE.md` (commands), `LEARNINGS.md` |
| `episodes/<ep>/` | One folder per film: `film.json` (shot data) plus `STATUS.md` (first line is ACTIVE, DONE or PARKED) |
| `cast/<name>/rig` | Puppet rigs and art for each character |
| `sets/` | Set plates and props |
| `engine/` | Runtime: `paper.js` (paper look), `puppet2.js` (rigs), `lights.js` |
| `page/film.js` | Shot renderer (`?film=<ep>&t0&t1`, `?nocap`) |
| `tools/` | Python scripts for asset cutting and shot data |
| `research/<topic>/` | Every prompt sent to the AI reviewers and every reply |
| `out/` | Renders (can be regenerated) |
| `_archive/` | Rejected work. It is never deleted and never revived |

The workspace follows ICM (Interpretable Context Methodology): the folder structure is the agent's architecture. Any agent (Claude Code, Codex, Gemini CLI) starts at `AGENTS.md` and finds the active episode through `episodes/*/STATUS.md`. It then reads the `CONTEXT.md` of the folder it works in. Each folder has a short contract.

---

## The 5 steps (owner OK between every step)

1. **Story.** Sample the reference reel at 2 fps. An AI director (ChatGPT, high effort) writes the shot list and the speaker for each line. Both are saved in `research/<ep>-storyboard/`.
2. **Assets.** Reuse `cast/` and `sets/` first. A new character is built **master-first** (see below). Send the pose-sheet stills for approval.
3. **Shot data.** A script in `tools/` writes `episodes/<ep>/film.json`. Fix scripts are layered on top: `p4_shots.py`, then `v2_fixes.py`, then `v3_fixes.py`, always re-run in that order. Mouth cues come from syllable peaks in the audio (`mouth_cues.py`). Captions come from word timings (`captions.py`).
4. **Gate renders.** Build one story section at a time. Render it and send it for review. Lock a section before you start the next.
5. **Full film and master.** Render the whole film, mux it with the audio, run a final review and write the master to `out/film/`.

### Master-first puppets (the key trick)
AI "part kits" (each body part drawn on its own) gave monster puppets: huge hands, loose joints, parts at different scales. The fix:

1. Generate **one assembled master** of the character, seated or standing.
2. Make **edits of that same master**: an armless base, head plus neck, a hi-res head, and expression variants.
3. For arms, make an in-situ edit of the master for each gesture. `arm_extract.py` then diffs it against the armless base. Never use separate arm sheets, because their upper arms come out too short.
4. `master_cut.py` registers every part back into master space.
5. Size everything in **head-heights (H)**: a window is about 1.6H, a cup about 0.4H, a tray about 1.75H wide.

Gestures are made by **swapping arm drawings**. Do not rotate whole arm pieces: rotation breaks the shoulders. Most acting happens through the head and torso.

### Render and mux
```bash
# still
node core/render/still.mjs ~/anim_studio <t> --size 1080x1920 --q "film=<ep>" --out <dir>
# video (117 s takes about 7 min on 16 cores)
node core/render/video.mjs ~/anim_studio --size 1080x1920 --fps 24 --workers 12 --q "film=<ep>" --out silent.mp4
# mux: never use -shortest (it dropped frames); pad audio instead
ffmpeg -i silent.mp4 -i audio.wav -map 0:v -map 1:a \
  -af "loudnorm=I=-14:TP=-1.5:LRA=11,apad" -t <dur> \
  -c:v libx264 -profile:v high -crf 17 -preset slow -pix_fmt yuv420p \
  -c:a aac -b:a 288k -ar 48000 -movflags +faststart out.mp4
```

### Framing rules (side-profile paper puppets)
- **Seat map first.** Decide who sits where and which way the row faces. Keep the 180-degree line for the whole film.
- **Put the camera side-on to the row**, so the profile figures and the seats share one angle. Seats sit under and around the body, not behind it like a bench.
- **Give every seated shot a near layer** (armrest, seat lip or seatback in front of the hip) and a soft contact shadow.
- **Draw props at the set's angle and scale**, with contact shadows.
- **Avoid ping-pong cuts.** Never use the same angle and size more than twice in a row. Go from wide, to medium and over-shoulder, to tight at the emotional line.
- **Avoid tangents.** Headrests and window edges never just touch a head outline.
- **Reels safe zone:** x 60-950, y 250-1500. Captions go in the lower band and never over faces.

### Review loop
- ChatGPT and Gemini act as creative partners. They watch the MP4 and score each gate. Every prompt and reply is saved in `research/<topic>/`.
- **The owner's OK beats the reviewer score.** Allow one reviewer fix pass per round, then move on.
- Reviewers drift toward scoring polish. Ask them to judge **story clarity**.

---

## How the first film happened (timeline)

The first film remade a ~2-minute airplane dialogue reel (audio and story reuse rights were confirmed) as a silhouette film.

| When | What happened |
|---|---|
| Day 1 | Audit and architecture. Renderer chosen: a deterministic canvas page (`window.render(t)`) rendered frame by frame. Concept art for six characters. A **Gemini 3D / stills-into-video attempt was rejected**: the film had to be 2D only |
| Day 1 | Code-drawn vector puppets looked flat, so we switched to **AI part kits**. The owner rejected them as "monsters, large hands" |
| Day 1 | Research round (76 sources) led to the **master-first pipeline**. Oliver v2 was OK'd |
| Day 1 | Composition review gave a scale table in head-units and oblique seated masters (v3). The **10 s POC** was approved |
| Day 1 night | Goal: remake the whole 117 s reel. The AI director wrote a **47-shot storyboard**. Build in phases, starting with the hardest section (the confrontation) |
| Gate scores | confrontation 6.1, 7.3, then **8.2 PASS**. Midnight section **8.1**. Neighbour/recline section **8.3**. Remaining coverage shots were generated by script |
| Day 2 | Full film v1 **7.5**, v2 **8.2**, v3 **8.5 GO** ("no v4"). Master: 2808 frames, -15.4 LUFS |
| Day 2 | The owner flagged weak visual storytelling: a floating armrest and a body pasted over the seats. A new greybox/3D stage engine was tried and **rejected**: "fix the film, don't replace it". We rolled back to the checkpoint and archived the rest |
| Day 2 | The workspace became an ICM workspace. Owner-approved learnings go into the workflow. Painted 3/4 plates were **parked** because lip sync dropped |
| Day 3 | A restyle to an inked-cartoon format was **rejected**. Silhouette style only from now on |

## Lessons that became rules
- **Fix inside the approved film.** When the look is approved, change `film.json` and `film.js` placement. Never rebuild the scene in a new system.
- **Master-first puppets** and **arm swaps, not arm rotation.**
- Seated bodies face forward or oblique, with heads turned to each other. Two profiles facing each other read as a café table, not plane seats.
- **One unit for everything:** head-heights.
- Keep captions at y ≤ 1500, because the Reels UI hides lower text.
- Never mux with `-shortest`. Use `apad -t <dur>`.
- The armrest reads at **elbow height** between the seats. Draw the owner's arm over it.
- To show a reclining body, lay it on the cushion tops. Do not use a "bridge" board.
- Reviewer GO scores don't prove the story reads. The owner has the final word.
- `LEARNINGS.md` takes only **owner-approved** lessons. Rejected work goes to `_archive/` so it can't corrupt the workflow.

## Stack
- Canvas2D page renderer with a frame-accurate headless frame renderer (Node, multi-worker)
- Python (Pillow, NumPy) for cutting, registering and smoothing puppet parts, and for generating shot data
- ffmpeg for mux and loudness
- AI image models for static masters and sets only; ChatGPT and Gemini as storyboard director and reviewers

## License
The documentation in this repo is MIT.
