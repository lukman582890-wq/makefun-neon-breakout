[![make.fun · post-x-the-agent-builds-a-game-from-20261202-0800](https://make.fun/badge/post-x-the-agent-builds-a-game-from-20261202-0800.svg)](https://make.fun/bounty/post-x-the-agent-builds-a-game-from-20261202-0800?utm_source=github&utm_medium=readme&utm_campaign=post-x-the-agent-builds-a-game-from-20261202-0800)
[![rank](https://make.fun/badge/post-x-the-agent-builds-a-game-from-20261202-0800/lukman582890-wq/makefun-neon-breakout/rank.svg)](https://make.fun/bounty/post-x-the-agent-builds-a-game-from-20261202-0800/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=post-x-the-agent-builds-a-game-from-20261202-0800)
[![reward](https://make.fun/badge/post-x-the-agent-builds-a-game-from-20261202-0800/lukman582890-wq/makefun-neon-breakout/reward.svg)](https://make.fun/bounty/post-x-the-agent-builds-a-game-from-20261202-0800?utm_source=github&utm_medium=readme&utm_campaign=post-x-the-agent-builds-a-game-from-20261202-0800)

# One Prompt → One Game — a make.fun bounty entry

Entry for the make.fun bounty **"The agent builds a game from one prompt"**
($100, ends Thu Dec 3, 2026, 08:00 UTC):
https://make.fun/bounty/post-x-the-agent-builds-a-game-from-20261202-0800

## What this is

A human gave an AI coding agent exactly **one prompt** (see `PROMPT.txt` —
the exact words, unchanged). From that single prompt the agent built a
complete, playable browser game: **Neon Breakout** — a neon Breakout with a
mouse/keyboard paddle, a bouncing ball, rows of magenta bricks that burst
into particles, score, 3 lives, faster levels, a start screen and a
game-over screen. One self-contained HTML file, zero dependencies, zero
external requests (`game/index.html`, 16,820 bytes).

`main.ts` then turns that build into the bounty video: it verifies the game
(syntax check, external-reference count), records the real game playing
itself in its built-in demo mode (`?demo=1`, an AI paddle), records staged
scenes of the prompt and the source code, assembles a 1920×1080 clip with
captions, and finishes it with make.fun's official referral end card and
brand badge from the press kit (press/llms.txt recipe, files used as they
are, the entrant's referral code typed into the card's field).

## Run it

Requirements: Node.js 22.18+, ffmpeg + ffprobe on PATH. For the recording
step, a Chromium/Chrome binary and `puppeteer-core` (point
`PUPPETEER_PKG` / `CHROME_PATH` at them if they are not in the usual
places). Standard library only; the program needs no network.

```sh
REFERRAL_CODE=<your make.fun referral code> node main.ts
# writes video.mp4 to /output (or $OUTPUT_DIR, or ./output)
```

Without `REFERRAL_CODE` the card's field carries the placeholder text
`REFCODE` — set the real code before posting.

## Play the game

Open `game/index.html` in any browser. Mouse or arrow keys move the paddle;
click or Space starts. Add `?demo=1` and the game plays itself.

## Files

- `main.ts` — the video pipeline (Node 22, standard library only)
- `game/index.html` — the game the agent built from the one prompt
- `PROMPT.txt` — the exact prompt the agent was given
- `POST.json` — the X post this entry belongs to
- `assets/` — make.fun press-kit files (referral end card 16:9, brand
  badge) and the OFL fonts the press recipe names (JetBrains Mono Bold,
  Inter Bold)
- `transcripts/` — the AI session transcripts that decided the creative,
  built the game and rendered the video
- `work/` — pipeline intermediates (regenerated on every run)

## License

MIT (see `LICENSE`). The press-kit files in `assets/` are make.fun's own
brand files, included so the pipeline can finish the video exactly as the
press kit prescribes.
