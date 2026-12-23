---
name: viral-reel-explainer
description: Create high-retention vertical (9:16, 1080x1920 or 720x1280) explainer reels modeled on three reverse-engineered Instagram formats — (1) Analogy-to-Architecture 2D vector explainer with a diegetic blueprint tablet, live cost/scale ledger, and receipt-style captions; (2) Cel-shaded 3D mechanical cutaway explainer with continuous single-world camera, exploded assemblies, and airflow/torque overlays; and (3) 15s Absurd 3D Bait-and-Switch fact reel. Use when the user asks to script, storyboard, design, or build a viral Instagram Reel, YouTube Short, or Hinglish/English tech, science, or curiosity explainer video in these styles.
---

# Viral Reel Explainer

Production blueprint synthesized from reverse-engineering three high-craft vertical Instagram reels using `rea-video` methodology (frame-by-frame storyboards, cut cadence, loudness/LRA profiling, typography/packaging audit, and production-route mapping).

## Pick the Right Archetype

| Archetype | Reference Style | Runtime | FPS | Avg Shot | LRA Target | Best Tooling |
|---|---|---|---|---|---|---|
| **1. Analogy Board** ([style-analogy-board.md](references/style-analogy-board.md)) | `@bytesize_gyaan` (System Design via Maggi stall) | 60–90 s | 30 | Continuous pan (25–30 s/act) | ~2.0 LU (tight VO) | **HyperFrames / HTML+SVG / Remotion** (100% code-renderable) |
| **2. Cel Cutaway 3D** ([style-cel-cutaway-3d.md](references/style-cel-cutaway-3d.md)) | `@learnwithdev.hq` (Quadcopter physics) | 120–180 s | 30 | Continuous world (30+ s/act) | ~1.9 LU (tight VO) | **Blender (Toon/Grease Pencil)** or **Three.js + Toon outline** |
| **3. Absurd Hook 3D** ([style-absurd-hook-3d.md](references/style-absurd-hook-3d.md)) | `@peakdfilms` (Cow butter -> Cowasaki) | 12–20 s | 24 | Fast cuts (2.0–2.5 s) | ~8–10 LU (SFX swell) | **Blender 3D** or **AI video (Seedance/Veo/Kling)** + cutaways |

If the user does not specify an archetype, recommend **Archetype 1 (Analogy Board)** for software, finance, business, or abstract systems (fastest to build cleanly in code with HyperFrames), **Archetype 2 (Cel Cutaway 3D)** for hardware, physics, or "how X works" deep dives, and **Archetype 3 (Absurd Hook 3D)** for punchy 15-second comedic/viral hooks.

## Shared Technical & Audio Standards

Measured across all three references:
- **Canvas**: 9:16 vertical (`1080×1920` master, `720×1280` social preview), H.264 + AAC 44.1 kHz stereo.
- **Loudness**: Master every export to **-14.1 LUFS integrated** (`ffmpeg -af loudnorm=I=-14.1:TP=-1.0:LRA=...`).
  - Continuous narration explainers (Archetypes 1 & 2): compress VO steadily so **LRA ≈ 1.8–2.5 LU** with rhythmic sentence-sized breathing gaps (see audio waveform cadence).
  - Comedic/escalation shorts (Archetype 3): preserve dynamic payoff headroom (**LRA ≈ 8–10 LU**) so the final gag/SFX hits noticeably louder than the setup.
- **Voiceover**: If the user asks for voiceover narration, apply their default voiceover skill (`fenrir-yt-v2`) unless they specify another voice or language (e.g., Hinglish/Hindi).
- **Safe Zones**: Keep primary diagrams, counters, and captions clear of Instagram UI chrome (top ~12%, bottom ~18%, right icon rail ~12%).

## End-to-End Production Workflow

1. **Lock the Concept & Analogy**
   - Write the **one-sentence curiosity hook** (a concrete "what if" or relatable everyday scene, never a textbook definition).
   - Map every technical step 1-to-1 to a **physical, visual metaphor** (Analogy Board) or **visible mechanical force** (Cel Cutaway 3D), or plan the **realistic-setup → absurd-payoff pivot** (Absurd Hook 3D).
2. **Write the Beat Sheet (Script + On-Screen Layers)**
   - Break the script into 2–4 second spoken beats.
   - For each beat specify: `VO line`, `visual action`, `highlight word` (1 key word/phrase per caption chunk), `on-screen HUD update` (counter, diagram node, or arrow), and `SFX cue`.
3. **Read the Chosen Style Reference**
   - Load only the reference file for the chosen archetype (`references/style-*.md`) to get exact palette tokens, layout coordinates, caption styling, motion rules, and build pipeline.
4. **Build the Visuals & Captions**
   - Keep **continuity over hard cuts** for explainers (camera pans, exploded assemblies, sky shifts, live diagram upgrades).
   - Use **one active highlight color** per caption style (crimson red on paper receipt, gold yellow on cel-shaded 3D, pink/yellow on thick-outlined 3D).
5. **Mix, Normalize, & QA**
   - Mux audio with `-14.1 LUFS` loudness normalization.
   - Inspect a contact sheet (1 frame every 2–4 s) and key full-res frames for clipping, text overlap, safe-zone collisions, and visual legibility on a phone screen.

## References

- [references/style-analogy-board.md](references/style-analogy-board.md) — 2D flat vector analogy + diegetic blueprint tablet + receipt captions
- [references/style-cel-cutaway-3d.md](references/style-cel-cutaway-3d.md) — 3D cel-shaded mechanical cutaway + exploded views + airflow/torque overlays
- [references/style-absurd-hook-3d.md](references/style-absurd-hook-3d.md) — 15s 3D bait-and-switch science-to-absurdity hook reel
