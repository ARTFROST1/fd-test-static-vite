# static-vite

Stack: Vite (vanilla JS template, no framework), builds to `dist/`.

FrostDeploy SHOULD detect: no framework marker matches (Vite isn't in the detector's framework list), so it falls through to the `static` fallback — `buildCmd: "npm run build"`, `outputDir: "dist"`, `startCmd: null` → `kind: static`. That default happens to line up exactly with this project (`npm run build` runs `vite build`, which emits to `dist/` by default), so it deploys correctly with **no `frostdeploy.json`** — this is the intended test of the plain auto-detect "build then serve static" path.
