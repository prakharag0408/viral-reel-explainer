# Style 2: Cel-Shaded 3D Mechanical Cutaway (`@learnwithdev.hq` archetype)

Reverse-engineered from `DhPiuw9h9Ro` (161.8 s, 720×1280, 30 fps, 3.04 Mbps, 4 hard cuts, `-14.1 LUFS`, `LRA 1.9 LU`).

## Core Concept
Explain how a real physical machine works (drone, engine, camera, speaker, lock, chip) by placing it in a **warm, relatable everyday setting** (wooden backyard deck, workbench, living room) and smoothly peeling it open in **continuous single-world 3D animation**.

## Visual Tokens
- **Rendering Look**: Stylized **toon / cel-shaded 3D** with hand-painted/matte albedo textures and **thin dark ink outlines** (`#1f1b18`, ~1.5–2.5 px screen-space — Blender Freestyle / Grease Pencil / inverted-hull).
- **Lighting & Palette**: Soft, warm sunlit afternoon key light, gentle cool fill, grounded contact shadows on wood/grass. Hero parts pop with warm accents (terracotta orange propellers `#ea7b3c`, brass/gold hardware `#d4a24c`, matte charcoal motors `#2c2e33`, emerald PCB `#2e6f40`).
- **Signature Explanation Overlays** (rendered *inside* the 3D scene):
  - **Airflow / Thrust**: Glowing cyan tapered streak droplets (`#38f2d8` with dark ink outline) shooting downward/upward from moving parts.
  - **Torque / Rotation**: Semi-transparent sweeping orange circular arrows (`#f97316`) showing clockwise vs counter-clockwise cancellation.
  - **Spinning Motion**: Stylized translucent disc blur replacing solid blades at high RPM.
  - **Macro Internal Dive**: Seamless zoom inside a microchip / motor housing to reveal coils, magnets, or MEMS comb-drive structures, then pull back out to the real-world test.

## Camera & Pacing
- **Single-world continuity**: Only ~4 hard cuts across ~2.7 minutes (average 30+ s between hard cuts). Move the camera smoothly between overhead, 3/4 workbench, exploded-view close-up, and backyard hover test.
- **Exploded-view reveals**: Float layers vertically apart (cap → magnet bell → copper stator coils → shaft; or frame → motors → flight controller PCB) while narration explains each piece's role.
- **Everyday analogy insert**: Briefly introduce a familiar handheld object in-frame (e.g., spinning a fidget spinner) right when explaining angular momentum, gyroscopes, or torque.
- **Kinetic Stat Counter**: When citing a striking rate/frequency, slam a big bold yellow/white outlined counter (`7,945 /s` → `8,000 /s`) onto the lower-middle frame for 1.5–2.5 s.

## Caption Packaging
- **Position**: **Upper-third center (`y ≈ 16%–24%`)** — keeps the lower 75% completely clear for the 3D machine!
- **Typography**: Clean bold rounded sans (`Poppins`/`Montserrat` Bold), crisp white `#ffffff` with subtle dark outer glow/shadow (no heavy opaque box!).
- **Highlight**: **1 active word or short phrase** in bright gold-yellow `#facc15`.
- **Watermark**: Tiny, low-opacity (`~45%`) `@handle` floating cleanly off-center.

## Script Formula
1. **Counter-intuitive "what if" hook** (first 3 s): "What if all four propellers spun the same way?"
2. **Naive build fails**: Show the simplified version spinning out of control / tipping over.
3. **Layer-by-layer engineering fix**: Add one real component at a time (counter-rotating pairs → brushless motor cutaway → flight controller PCB → MEMS gyro → optical flow camera).
4. **Satisfying stabilized payoff**: Pull back to the finished device hovering rock-steady indoors and outdoors.

## Production Route
- **Primary**: **Blender** (Cycles/EEVEE toon shader + Grease Pencil/Line Art modifier) or **Three.js / R3F** (with `MeshToonMaterial` + inverted-hull outlines + animated shader streaks).
- **Audio**: Steady, crisp educational VO normalized to `-14.1 LUFS`, `LRA ~1.9 LU`, soft mechanical whir/click/whoosh SFX synced to motor spin-up, exploded-layer snap, and hover takeoff.
