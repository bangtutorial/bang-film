<div align="center">

<img src="icon.svg" width="112" alt="Bang Film icon">

# Bang Film

**Plan an AI film like a production — and get prompts that hold up on screen.**

An agent skill that designs AI video — live-action or 3D fruit cartoon — as vertical microdrama series, short films or single scenes, and writes every prompt you paste into your image and video models.

[![Version](https://img.shields.io/badge/version-1.5.0-2f6fd6?style=flat-square)](CHANGELOG.md)
[![License: MIT](https://img.shields.io/badge/license-MIT-3fa34d?style=flat-square)](LICENSE)
[![Agent Skills](https://img.shields.io/badge/format-Agent%20Skills-1c2a4a?style=flat-square)](#install)
[![Works with](https://img.shields.io/badge/works%20with-Claude%20Code%20%C2%B7%20Codex%20%C2%B7%20Gemini%20CLI%20%C2%B7%20Cursor-7a5af5?style=flat-square)](#install)

[What it makes](#what-it-makes) · [How it works](#how-it-works) · [Quick start](#quick-start) · [Install](#install)

</div>

<br>

<p align="center">
  <img src="docs/ep01-stills.jpg" alt="Five shots from one 30-second generation: a dusty floor, a courier arriving by scooter, a reverse angle from the door, a profile close-up, a view through the fence" width="100%">
</p>
<p align="center"><sub><b>Alamat yang Sama</b>, episode 1 — five of the seven shots in a <b>single 30-second generation</b> (Kling 4.0, 9:16), written by Bang Film. Not retouched.</sub></p>

---

## Why

AI video falls apart in predictable ways: the lead's face changes between clips, extras nod in unison like a choir, a shipping label turns into gibberish, the scene plays like a trailer montage, and a scooter parked in the lane is inside the gate after the next cut.

Bang Film encodes what a director and a script supervisor would insist on — character blocks copied letter for letter, one continuous moment covered from many camera positions, no beat told through on-screen text, props that stay where they were left — as **gates the agent has to pass** and **a checker it has to run** before anything reaches you.

It never generates media itself. You get a folder of text files, and you generate in the models you already use.

## What it makes

### Character sheets

Three panels — close-up on the left, full body front and back on the right — with the character's name printed on the image, so sheets never get swapped when you attach them as references.

<p align="center">
  <img src="docs/sheet-rafa.jpg" alt="Character sheet: Rafa, a technician in a navy uniform" width="49%">
  <img src="docs/sheet-bu-dian.jpg" alt="Character sheet: Bu Dian, an office manager in a cream blazer" width="49%">
</p>

### Set and prop plates

One empty reference image per location — composed from the angle of the scene's most important wide shot, because video models tend to copy a plate's composition.

<p align="center">
  <img src="docs/plate-ruang-rapat.jpg" alt="Set plate: a high-floor Jakarta meeting room with an open air-conditioner panel" width="70%">
</p>
<p align="center"><sub>Both sheets and the plate were generated unedited from the skill's sheet and plate prompts for the "Unit 7" example (GPT Image 2.5).</sub></p>

### Fruit cartoon style

Ask for a *drama buah* and the cast becomes fruit: one whole, smooth-skinned fruit per head, with eyes, nose and mouth sitting directly on the peel — no human face, no fruit costume. The story stays a straight human drama.

<p align="center">
  <img src="assets/contoh/gaya-buah/cuplikan_video.jpg" alt="Eight frames: a banana fake-crying into a headset, grinning with his watermelon boss, a panicked papaya on the phone, a green thumbs-up, the papaya smirking, the banana frozen, a surveillance room across the street, the papaya closing a curtain" width="100%">
</p>
<p align="center"><sub><b>Halo, Ma</b> — eight frames from a <b>single 45-second generation</b> across two locations (Happy Wan, 480p). Not retouched.</sub></p>

<p align="center">
  <img src="assets/contoh/gaya-buah/bu_pepaya_sheet.jpg" alt="Character sheet: Bu Pepaya, a papaya mother in a batik dress and cardigan" width="49%">
  <img src="assets/contoh/gaya-buah/bos_semangka_sheet.jpg" alt="Character sheet: Bos Semangka, a watermelon boss in a black shirt" width="49%">
</p>
<p align="center"><sub>Every new sheet is generated with the banana sheet attached as a style anchor, so the whole cast shares one world (Seedream 5.5).</sub></p>

Fruits with clustered dots, scales or spikes are avoided by default: many viewers have trypophobia.

### Video prompts

One block per generation, 4–45 seconds, in eleven fixed sections: rules first, scene last. Every shot opens in motion and the camera follows the action, so the clip moves like a film instead of a photo brought to life. Dialogue is written in the language you chose, in timed lines; ratio, file names and headers never go inside.

<details>
<summary><b>See an excerpt</b> — the "Unit 7" example scene</summary>

```
VIDEO STYLE & FORMAT
30-second scene in the style of a modern Indonesian short drama. ONE continuous
confrontation — a single unbroken moment in one room, NOT a trailer, NOT a montage —
covered like a real film: cut between MULTIPLE camera positions, angles changing every
few seconds while the moment flows continuously. ...

LANGUAGE
All spoken dialogue in INDONESIAN (Bahasa Indonesia), Jakarta register, casual spoken
form — not formal news-reader Indonesian. Speak the lines exactly as written in the
breakdown below: do not translate them, do not paraphrase them, do not invent extra
lines. Only the words inside double quotation marks are ever spoken aloud; ...

CAMERA
Every shot opens in motion — someone already mid-turn, mid-wipe or mid-step, or the camera
already travelling; no shot starts from a posed stand. ... Never two consecutive shots
from the same position. Movement follows the action: ...

OPTICS · LIGHTING · CRITICAL · CHARACTERS · LOCATION · AUDIO

MOVEMENT NOTE
In frame only: Bu Dian, Rafa and twelve seated office staff. ...
Opening: Rafa's hand already lowering the wrench onto the ladder tray; Bu Dian already
turning from the ladder toward the room; one staffer sliding a pen into his pocket.
Bu Dian is out to put the technician in his place in front of her staff, with pride.
Rafa is out to finish the repair without giving her the fight she wants, with restraint.
...
Pace: slow and heavy, real silence between lines; every shot opens in motion, a beat only
where a line lands.

SHOT BREAKDOWN

SCENE [00:00-00:30] RUANG RAPAT — one continuous confrontation, cut between positions:

SHOT 1 (0.0-3.2s) · EXTREME CLOSE insert, low beside the step-ladder, static · Rafa's hand
already lowering the wrench onto the aluminium tray of the step-ladder; Bu Dian's voice
begins off-screen at 0.4s and ends at 3.2s.
SHOT 2 (3.2-7.0s) · WIDE, from the far end of the table, eye level, slow push-in · twelve
staff seated along the table, one sliding a pen back into his pocket, none looking up;
beyond them Bu Dian already turning from the ladder toward the room, folding her arms;
Rafa soft high on the step-ladder behind her, the open panel above his head.
...

LINES
S1 (0.4-3.2s) BU DIAN (off-screen) to RAFA, woman, 45, clear cold voice, Jakarta accent,
unhurried: "Orang kayak kamu nggak akan pernah duduk di kursi ini."
...
```

Full prompt: [`assets/contoh/prompt-video.md`](assets/contoh/prompt-video.md)

</details>

### On screen

<table>
<tr>
<td width="34%" align="center"><img src="docs/ep01-clip.gif" alt="Nine seconds of the courier scene: arriving by scooter, then pressing a dead doorbell" width="100%"></td>
<td>

**Alamat yang Sama** — a three-episode microdrama the skill planned end to end: concept, cast and set bible, shot list, asset prompts, video prompts.

The clip is nine seconds of episode 1 as one generation in Kling 4.0 — the arrival and the dead doorbell, two camera positions, one continuous moment.

Four rounds of testing on this scene shaped the rules for multi-location scenes, props that must survive a cut, and shots through gaps or glass. The full project lives in [`assets/contoh/alamat-yang-sama/`](assets/contoh/alamat-yang-sama/).

</td>
</tr>
</table>

## How it works

Seven gates. The agent stops at three of them and waits for your approval — changing a paragraph is cheaper than rewriting forty prompts.

```mermaid
flowchart LR
    A[1 · Brief] --> B[2 · Concept]
    B --> B1{{you approve}}
    B1 --> C[3 · Cast, set & props]
    C --> C1{{you approve}}
    C1 --> D[4 · Script & shot list]
    D --> D1{{you approve}}
    D1 --> E[5 · Asset prompts]
    E --> F[6 · Video prompts]
    F --> G[7 · Checker & handover]
```

| Gate | What happens | You get |
|---|---|---|
| 1 · Brief | two question cards — nothing is assumed | `brief.md` |
| 2 · Concept | logline, three-line premise, arc, three hooks on different formulas | `konsep.md` |
| 3 · Bible | locked long and short form per character, location and recurring prop | `cast.md`, `set.md` |
| 4 · Script | dialogue as a readable story, shot list, split into 4–45 s generations, risky shots flagged | `epNN/naskah.md` |
| 5 · Assets | three-panel sheets, set and prop plates | `epNN/prompt-aset.md` |
| 6 · Video | eleven-block prompts, one per generation | `epNN/prompt-video.md` |
| 7 · Verify | `check_prompts.py` must pass, then a manual checklist | handover |

## What you get

- **Three presets, one engine** — microdrama (hard hook, cliffhanger every episode), short movie (three acts, a resolution), scene or trailer (one moment).
- **Nothing assumed** — aspect ratio, duration and episode count are always asked. Shot count is never asked: the script and the video model decide.
- **A locked bible** — every character, location and recurring prop has one text block, copied identically everywhere, and an image token like `[gambar_rafa]` that matches its file name.
- **Ordinary faces** — no scars, moles or marks invented as "anchors"; models exaggerate them. Faces are locked by the sheet; characters are told apart by age, hair, build and wardrobe.
- **One prompt = one generation = 4–45 seconds** — longer episodes are split along the story (60 s → 30 + 30 or 20 + 20 + 20), never mid-line. Many video models still stop at 30 seconds, so the agent tells you when a scene needs a longer one.
- **Two looks** — live-action, or a 3D fruit cartoon when you ask for one, with its own locked design rules, templates and checks.
- **Risky shots flagged before you spend credits** — the same place from both sides of a door, shots through a gap or glass, angles the plate doesn't show, props that must survive a cut. Each comes with a safer alternative; you decide.
- **A camera that moves like a film** — every shot opens in motion, the camera follows the action (travelling for a walk, handheld for a shove, a slow push-in only where a line lands, static only for inserts), shot lengths vary, and every character gets a goal: *"Kai is out to slip away unseen, with persistence."*
- **Timed dialogue** — lines live in their own `LINES` section with a window inside their shot, and the prompt says how many times each character speaks and that only quoted words are spoken.
- **A repair loop** — when a clip comes back wrong, dissect it (cuts, contact sheet, transcript), change one or two sentences, save a new version, roll back if it got worse.
- **A checker** — `assets/tools/check_prompts.py` verifies locked blocks, block order, timecodes, dialogue windows, the opens-in-motion rules, durations, tokens against attached files, location tags and banned words.

## Quick start

> *"Bikin microdrama 3 episode tentang kurir yang tiap hari antar paket ke alamat yang sama, tapi pintunya nggak pernah dibuka."*

Answer two question cards, approve the concept, the bible and the shot list, and you end up with:

```
film/<title>/
├── brief.md
├── konsep.md
├── cast.md
├── set.md
└── ep01/
    ├── naskah.md          script, shot list, risky shots
    ├── prompt-aset.md     generate these first, save under the names given
    └── prompt-video.md    one block per generation — attach the files listed above it
```

Generate the assets in any image model, then each scene in any video model that accepts reference images — set ratio and duration in the tool, paste, generate, and join the clips in your editor.

## Language

The skill's instructions and its conversation with you are in **Indonesian**. The prompts it writes are in **English**, with dialogue in whatever language you choose — the LANGUAGE block tells the video model which language and register to use and to speak the lines exactly as written.

## Install

Bang Film follows the open **Agent Skills** layout — a folder with `SKILL.md`, `references/` and `assets/` — and also ships as a Claude Code **plugin**.

### As a plugin (Claude Code)

```
/plugin marketplace add bangtutorial/bang-film
```
```
/plugin install bang-film@bang-film
```

Update later with `/plugin marketplace update bang-film`.

### Manual (any agent)

```bash
git clone https://github.com/bangtutorial/bang-film
```

| Agent | Where it goes |
|---|---|
| Claude Code | `~/.claude/skills/bang-film` (Windows: `C:\Users\<you>\.claude\skills\bang-film`) |
| Codex CLI | your Codex skills folder, or add to `AGENTS.md`: *"For AI video concepts and prompts, read and follow `bang-film/SKILL.md`."* |
| Gemini CLI · Cursor · others | copy into the project and reference `SKILL.md` from `GEMINI.md`, `.cursor/rules`, or the system prompt |
| Plain chat (no agent) | paste `SKILL.md` + `references/prompt-video.md` as instructions |

The skill triggers on requests like "bikin microdrama…", "short movie AI…", "prompt video AI…", "sheet karakter…", "drama buah…", or continuing an existing series.

## Requirements

| To… | You need |
|---|---|
| Get concepts and prompts | nothing — it's all text |
| Generate assets and clips | any AI image model, and any AI video model that accepts reference images |
| Run the checker | Python 3, no packages |
| Dissect a generated clip | ffmpeg for cuts and contact sheets; Whisper optional, for the dialogue transcript |

## Layout

```
SKILL.md                     gates & rules (read by the agent)
.claude-plugin/              plugin + marketplace manifests
references/
  brief.md                   gate 1: two question cards, no guessing
  konsep.md                  gates 2 & 4: formats, hooks, shot list, risky shots, splitting
  copywriting.md             anti-generic writing, cliché detector, rubric
  cast.md                    gate 3: locked character, set and prop blocks
  prompt-aset.md             gate 5: three-panel sheets, set and prop plates
  prompt-video.md            gate 6: the eleven blocks, CONTINUITY, reference map, location tags
  gaya-buah.md               fruit cartoon look only: design rules, templates, story rules
  verifikasi.md              gate 7: checker, checklist, symptom → cause, repair loop
assets/
  template/                  empty skeletons copied into a new project
  contoh/                    "Unit 7" excerpts + sheet; alamat-yang-sama/ is a full project;
                             gaya-buah/ holds the fruit style anchor, sheets and prompts
  tools/check_prompts.py     gate 7 checker (Python 3, no dependencies)
docs/                        images for this README
```

## Contributing

Issues and pull requests are welcome. Most rules here came from a real generation that went wrong — if you add one, say which failure it prevents and on what kind of shot. Bump `version` in `SKILL.md` and `.claude-plugin/`, and add a line to `CHANGELOG.md`.

## License

[MIT](LICENSE) © 2026 [Bang Tutorial](https://youtube.com/bangtutorial)
