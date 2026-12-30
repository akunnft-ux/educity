# EduCity — Elementary School TKA Practice Game (Math)

An HTML5-based 2D city-building game for students in grades 5–6 of elementary school (SD/MI). Students build a city by **mastering the material**: each mastered math sub-topic unlocks or renovates one building. The implementation follows `prd.md` in this folder.

No backend, no ads, no third-party trackers. All progress is stored in the device's `localStorage`.

## Running

The game uses ES modules, so it must be served over HTTP (not `file://`):

```bash
cd Games
python3 -m http.server 8080
# open http://localhost:8080
```

Or run `npm start` (the same script).

## Structure

```
index.html                  app shell (loading, login, HUD, nav)
manifest.json, sw.js        PWA: installable + offline cache
styles/main.css             design system + all UI components
data/
  curriculum.js             21 sub-topics, 3 domains, prerequisites, domain weights
  lessons.js                short lesson per sub-topic (concept + worked example)
js/
  main.js                   app shell: boot, login, screen router, map, HUD
  core/
    Storage.js              localStorage persistence + migration + export/import
    GameState.js            reactive state (subscribe/notify) + streak
    MasteryService.js       theta (Elo/1PL), mastery criteria, retention, score estimation
    QuestionEngine.js       parametric question generator for 21 sub-topics × L1/L2/L3 + validator
    AssetLoader.js          spritesheet/audio loader with failure handling
  scenes/
    CityMapScene.js         city map renderer (canvas, NPCs, camera, animation)
    QuestionScene.js        question component: timer, hints, misconception feedback
  screens/                  Library, Arena, practice sessions, CBT mock exam, dashboard,
                            mistake book, shop, daily missions, settings
  ui/dom.js                 DOM helpers + modal + toast (accessible)
assets/                     spritesheets, audio, icons (EduCity_Full_Assets package)
tests/                      unit tests for question engine & state, plus Playwright E2E
```

## Learning Mechanics

| Concept | Implementation |
| --- | --- |
| Mastery gate | 8-question boss (≥2 L3), accuracy ≥85% + ≥1 L3 correct, **on two different days** |
| Building status | `locked` → `building` → `mastered` → `strong` (passes D+7 retention) |
| Ability (θ) | `P = 1/(1+e^-(θ-b))`, `θ += K(result-P)`, K 0.4 → 0.15 |
| Adaptive practice | Questions selected closest to a 0.7 probability of being correct |
| Spaced repetition | D+1, D+3, D+7, D+21 queues scheduled once status is Mastered |
| Mistake book | Item leaves after being answered correctly on **2 different days** |
| Anti-gaming | Answers under 2 seconds do not count toward mastery; options and numbers shuffled per attempt |
| Help Mode | 3 wrong answers in a row → automatic hint; student is never kicked out |
| CBT mock exam | 30 questions/75 min (full), 10/25 (mini), question-number navigation, flag for review, no feedback |
| Privacy | Minimal data, parental consent at login, export & delete data from Settings |

Estimated TKA scores are always shown as a **range** and only appear after at least one mock exam — in line with PRD Chapter 9 (no guaranteed-score claims).

## Question Content

The parametric generator produces fresh questions on every attempt (numbers and option order shuffled), covering 21 sub-topics × 3 cognitive levels:

- **Numbers** B1–B9 (place value, mixed operations, GCD/LCM, fractions, decimals/percentages, ratios/speed, integers, powers/roots, patterns)
- **Geometry & Measurement** G1–G8 (2D shapes, angles, 3D solids, volume, units, symmetry/transformations, coordinates, circles)
- **Data** D1–D4 (tables/diagrams, mean/median/mode, data representation, probability)

Every item has 1 correct key, 3 distractors tagged with misconceptions, 2–3 tiered hints, an explanation, estimated time, and `difficulty_b`. Each wrong option maps to a misconception explanation in the UI.

## Testing

```bash
npm test              # unit tests for question engine + state (60 tests)
npm run test:e2e      # Playwright E2E, requires playwright-core + Chromium
```

`npm test` verifies, among other things: all 21×3 sub-topic/level combinations produce valid items (25,200 samples), answer keys match the solver, no duplicate/placeholder options, evenly distributed answer positions, correct answer math (fractions, area, volume, circle circumference, speed), boss criteria (including 100% without L3 and two distinct days), retention scheduling, and storage migration.

E2E runs real flows in Chromium (mobile 390×844 and desktop 1440×900): login + validation, pre-check, map, lessons, boss, CBT mock exam (flag/answered/report), 3-tab dashboard, missions, mistake book, shop, settings, persistence after reload, and logout.

## Deployment

Static site. Upload the contents of `Games/` to any static host (GitHub Pages, Netlify, Vercel, Nginx). No environment variables or secrets. For PWA support, serve over HTTPS so the service worker activates.

### GitHub Pages (recommended)

1. Create a new repo (e.g. `educity`).
2. Copy the **contents of the `Games/` folder** to the **repo root** (not the `Games/` folder itself). Alternatively, copy to `docs/` and select `docs/` as the source in Settings → Pages.
3. Make sure `.nojekyll` exists at the root (included) so Jekyll does not process files starting with `_`.
4. Push to the `main` branch.
5. Settings → Pages → **Deploy from a branch** → `main` / `(root)` (or `/docs` if using the `docs` folder).
6. Wait 1–2 minutes. Open `https://<user>.github.io/<repo>/`.
7. HTTPS is automatic → the service worker activates; the first load caches assets for offline use.

All paths are relative (`./js/...`, `assets/...`) and already compatible with subpaths.

### Quick local check

```bash
cd Games
python3 -m http.server 8080
# open http://localhost:8080
```

### Notes

- Google Fonts requires internet on first load; the offline PWA falls back to system fonts.
- Double-clicking `index.html` (`file://`) **will not work** — ES modules + `fetch` are blocked by the browser. See the message on the loading screen for local server instructions.

## Intentional Limitations

- No backend/Supabase, teacher accounts, or cross-device sync yet — PRD Chapter 14 proposes Supabase; this version is a fully functional offline-first client on its own.
- Question content consists of parametric templates and has not been reviewed by teachers (PRD Chapter 8 quality gate). Do not use it as a replacement for the official exam outline before pilot validation.
- Effectiveness claims have not been tested; PRD Chapter 16 requires a pilot before any public claims.
