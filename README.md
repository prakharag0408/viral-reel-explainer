# viral-reel-explainer

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Format: Agent Skill](https://img.shields.io/badge/Format-Agent%20Skill-blue.svg)](SKILL.md)
[![Aspect: 9:16 Vertical](https://img.shields.io/badge/Aspect-9%3A16%20Vertical-ff69b4.svg)](#the-3-archetypes)

An AI agent skill for scripting, storyboarding, designing, and building **high-retention 9:16 vertical explainer reels** modeled on three reverse-engineered Instagram formats — complete with exact color tokens, caption packaging, pacing formulas, safe zones, and `-14.1 LUFS` loudness targets.

---

## The 3 Archetypes

| Archetype | Reference Style | Runtime | FPS | Cut Cadence | LRA Target | Best Tooling |
|---|---|---|---|---|---|---|
| **1. Analogy Board** | `@bytesize_gyaan` | 60–90 s | 30 | Continuous pan (25–30 s/act) | ~2.0 LU | HyperFrames / HTML+SVG / Remotion |
| **2. Cel Cutaway 3D** | `@learnwithdev.hq` | 120–180 s | 30 | Continuous single world (30+ s/act) | ~1.9 LU | Blender (Toon/Grease Pencil) or Three.js |
| **3. Absurd Hook 3D** | `@peakdfilms` | 12–20 s | 24 | Fast cuts (2.0–2.5 s) | ~8–10 LU | Blender 3D or AI Video + Cutaways |

1. **Analogy Board** (`references/style-analogy-board.md`) — Runs two synchronized layers in one frame: a diegetic dark-navy grid blueprint tablet on top, paired with a playful pastel street-level analogy below, live green cost/scale pills, day-to-night sky progression, and serrated receipt-paper captions.
2. **Cel Cutaway 3D** (`references/style-cel-cutaway-3d.md`) — Warm sunlit wooden workbench/patio in cel-shaded 3D with crisp dark ink outlines, exploded-view assemblies, glowing cyan airflow streaks, orange torque arrows, and upper-third white+yellow captions.
3. **Absurd Hook 3D** (`references/style-absurd-hook-3d.md`) — Deadpan 3D science setup that hard-cuts onto a pink-to-cyan grid turntable pedestal with a black wireframe X-ray cutaway, then violently escalates into a visual pun punchline.

---

## Shared Technical & Audio Standards

- **Canvas:** 9:16 vertical (`1080×1920` master, `720×1280` social preview), H.264 + AAC 44.1 kHz stereo.
- **Loudness:** `-14.1 LUFS` integrated (`ffmpeg -af loudnorm=I=-14.1:TP=-1.0:LRA=...`).
- **Safe Zones:** Clear of Instagram Reels / YouTube Shorts UI chrome (top ~12%, bottom ~18%, right rail ~12%).

---

## Installation

Copy this repository into your agent's skills directory:

```bash
# Generic / Antigravity / Claude Code (~/.agents/skills)
git clone https://github.com/prakharag0408/viral-reel-explainer.git ~/.agents/skills/viral-reel-explainer
```

Or copy the folder into your project's `.agents/skills/viral-reel-explainer/` directory.

---

## Usage Examples

Ask your AI coding agent:

- *"Script and storyboard a 60s Analogy Board reel explaining how Redis caching works."*
- *"Design a Cel Cutaway 3D explainer for how a mechanical watch escapement keeps time."*
- *"Write a 15s Absurd Hook 3D reel about why flamingos stand on one leg."*

---

## Repository Structure

```text
viral-reel-explainer/
├── SKILL.md                           # Main skill definition & workflow
├── README.md                          # Documentation
├── LICENSE                            # MIT License
├── .gitignore
└── references/
    ├── style-analogy-board.md         # 2D vector analogy + blueprint tablet + receipt captions
    ├── style-cel-cutaway-3d.md        # 3D cel-shaded mechanical cutaway + exploded views
    └── style-absurd-hook-3d.md        # 15s 3D bait-and-switch fact reel
```

---

## Credits

Format specifications synthesized using the `rea-video` reverse-engineering methodology from public short-form video structure, pacing, typography, and loudness measurements.

## License

MIT — see [LICENSE](LICENSE).
