# Why golf balls have dimples: Remotion + Three.js video code

Drop these files into the existing project (same folder layout), then follow the steps below.

## Files
| Path | What it is |
|---|---|
| `script.txt` | the 10-sentence narration, exactly as given |
| `src/data/golfball.plan.json` | meta, 6 scenes, 7 overlays (title, two `2×` numbers, four pills) |
| `src/lib/motion.ts` | `overshoot`, `stagger`, `idleBob`, `pulse`, `shake`, `hash` (pure) |
| `src/lib/events.ts` | motion events -> sound cues, plus the density audit (pure) |
| `src/lib/golf.ts` | the aerodynamics model that draws the picture (pure) |
| `src/lib/golfEvents.ts` | beat times per scene and the events built from them (pure) |
| `src/lib/golfPlan.ts` | sentences, scene map, first-guess timing (pure) |
| `src/three/GolfParts.tsx`, `src/three/FlowField.tsx` | Particles, GolfBall, Arrow, WakeBubble, FlightWorld, FlowField |
| `src/components/GolfFx.tsx` | Backdrop, Vignette, Flash |
| `src/scenes/GolfScenes.tsx` | GolfHook, GolfSmooth, GolfStir, GolfWake, GolfSpin, GolfClose |
| `scripts/selftest-golf.ts` | 60+ checks incl. density audit: `npx tsx scripts/selftest-golf.ts` |
| `scripts/make_sfx_variants.py` | synthesises 10 cue types x 3 variants into `public/sfx/` |
| `scripts/make-cues-golf.ts` | writes the `sfx` list from scene events after re-timing |

## Wire-up
1. Register the scenes in `src/scenes/registry.ts`:
   ```ts
   import { GolfHook, GolfSmooth, GolfStir, GolfWake, GolfSpin, GolfClose } from "./GolfScenes";
   // add to the map: GolfHook, GolfSmooth, GolfStir, GolfWake, GolfSpin, GolfClose
   ```
2. `node scripts/build-script-json.mjs script.txt src/data/golfball.plan.json src/data/golfball.json 35`, then copy to `src/data/script.json`.
3. `python scripts/make_sfx_variants.py public/sfx` and `python scripts/make_music.py public/music/bed.mp3`.
4. After the voice exists: `node scripts/retime.mjs ...`, then `npx tsx scripts/make-cues-golf.ts src/data/golfball.json`. Any scene it flags CHECK needs its beat offsets looked at.
5. Run the GitHub workflow with `frames: 0-150`, then a middle slice (`frames: 600-750`), then the full render.

## Assumptions about the existing project (adjust the import if yours differ)
- `ThreeStage({ keys, lights, drift })` renders a **transparent** canvas, so `Backdrop` shows through.
- `CamKey3D` from `../lib/camera`, `SceneProps` from `../lib/types` (`params.marks` = scene-local start of each of the scene's sentences, in order; optional `params.len`).
- Overlay type names `number` and `pill`/`title`: rename `number` if your BigNumber overlay uses another type string.
- `sfx` cues are `{ at, file, vol, rate? }`, `at` in absolute seconds.

## What is in the picture (all from `lib/golf.ts`, all tested)
- Dimpled flight range is exactly 2x the smooth one (10 vs 20 units).
- Separation moves from 80 deg to 120 deg round the ball; wake half-width goes 1.5R -> 0.75R; drag coefficient 0.5 -> 0.25 (stylised round numbers, never shown as text).
- Flow runs down the screen (portrait framing): the ball moves up, drag points down.

## Not verified
The 3D scenes have **not been rendered**. Logic, timing, sound cues and TypeScript (against stand-in declarations) are checked; the first real look is the GitHub test render.
