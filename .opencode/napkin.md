# Napkin Runbook

## Curation Rules
- Re-prioritize by importance (highest first).
- Keep only recurring, high-value notes.
- Max 10 items per category.
- Each item includes date + `Do instead`.

## Execution & Validation
1. **[2026-12-26] Gift site ships as static source to GitHub Pages under a repo subpath**
   Do instead: keep Vite `base: './'` and relative asset paths; deploy via `.github/workflows/deploy.yml` (pnpm 10 install, build, Pages artifact).
2. **[2026-12-26] Editor writes can truncate on large payloads**
   Do instead: edit `src/music.js` and other big files in pieces (write the top, append sections with targeted edits) and re-run `node --check` after each.
3. **[2026-12-26] User handles pushing and does not want browser automation**
   Do instead: verify with `node --check src/*.js`, `pnpm build`, and source greps; skip headless browsers and hand over push/Pages commands in the reply.
4. **[2026-12-26] No working browser on this device**
   Do instead: verify statically and note visual/audio unverified items in the reply.
5. **[2026-12-26] 3D rendering uses an EffectComposer with UnrealBloomPass and OutputPass**
   Do instead: replace direct `renderer.render(scene, camera)` calls with `composer.render()` and size the composer in `onResize`.
6. **[2026-12-26] Adaptive pixel ratio follows measured frame time**
   Do instead: update `renderer.setPixelRatio` from a rolling frame-time average and scale the directional shadow map from the same quality factor.
7. **[2026-12-26] Crank speed is quantized**
   Do instead: use raw crank speed bands of 0.55 and 1.7 rev/s to choose 1x, 1.25x, and 1.5x; below 0.55 rev/s keep the slow continuous rate.

## Shell & Command Reliability
1. **[2026-12-26] Android AntiGem environment uses pnpm and a non-system temp dir**
   Do instead: use pnpm for this project and put scratch files under `/data/user/0/ai.antigem/files/usr/tmp/opencode`, not `/tmp`.

## Domain Behavior Guardrails
1. **[2026-12-26] Copy and content rules**
   Do instead: keep the seven wishes verbatim and exactly mirrored in UI and `<noscript>`; avoid banned punctuation in shown text; keep the letter signoff exact.
2. **[2026-12-26] Music box is a direct 3D drag instrument**
   Do instead: keep the canvas drag interaction, the 12-swipe toggles, and the golden box model; do not reintroduce an HTML crank or drum card.
3. **[2026-12-26] Show the 3D shelf**
   Do instead: keep the wooden shelf with hotbar placement, notes, save PNG, and hide-again behavior; verify it is wired after the music box and secret postcard.
4. **[2026-12-26] Pink cinematic backdrop and fog**
   Do instead: keep the pink CSS backdrop and `scene.fog` pink haze; do not remove them unless the user asks.
