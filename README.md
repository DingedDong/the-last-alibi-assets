# The Last Alibi — GitHub Asset Upload Package (`v3b latest`)

This folder contains **only** the 34 runtime media assets needed by **The Last Alibi** (`32 PNGs + 2 MP3s`), plus `_headers` and `PLAYGROUND_URLS_TEMPLATE.txt` for CORS-enabled CDN delivery via GitHub + jsDelivr (or GitHub Pages / Netlify Drop).

> Unused candidate art (`3604982784126825515/`) and `.ts`/`.tsx` source files are intentionally excluded from this upload folder.

---

## Step 1: Upload Assets to GitHub

1. Create a **public** GitHub repository (e.g. `DingedDong/the-last-alibi-assets`, default branch `main`).
2. Upload the contents of this `GitHub_Upload/` folder directly to the repository root so the structure in GitHub is:
   - `assets/images/*.png` (`32` files)
   - `assets/audio/*.mp3` (`2` files)
   - `_headers`
3. Wait ~1–2 minutes after pushing so jsDelivr indexes the `main` branch.

---

## Step 2: Share the jsDelivr URLs in Google Playground

Open `PLAYGROUND_URLS_TEMPLATE.txt` in this folder and copy the **READY-TO-PASTE PROMPT FOR GOOGLE PLAYGROUND** (updating `the-last-alibi-assets` if you chose a different repo name).  
Every asset resolves via:
- `https://cdn.jsdelivr.net/gh/DingedDong/the-last-alibi-assets@main/assets/images/<FILENAME>.png`
- `https://cdn.jsdelivr.net/gh/DingedDong/the-last-alibi-assets@main/assets/audio/<FILENAME>.mp3`

---

## Step 3: Paste the Code Files into Your New Single-Player Project

Because Playground's AI cannot pull TypeScript files from GitHub links, copy these **10 code files + config updates** from `v3b latest\extracted\` into your new **The Last Alibi Single Player** project:

### Keep from the NEW Single-Player Shell (DO NOT overwrite)
- `utils/usePlayground.ts`
- `utils/playground-fake.ts`
- `utils/index.ts`, `utils.ts`, `tv.tsx`
- `utils/BackgroundMusic.tsx`, `index.tsx`, `tsconfig.json`, `agent_injected.d.ts`, `THIRD_PARTY_NOTICES.md`

### Import from `v3b latest\extracted\`
1. `App.tsx` *(also ask Playground afterward to remove the legacy solo lobby handshake: `getLobby`/`createLobby`/`updatePlayerPresence`/`startGame`/`gameOver`)*
2. `MysteryModals.tsx`
3. `caseData.ts`
4. `constants.ts` *(with `ASSET_BASE_URL` pointing to your jsDelivr base URL from `PLAYGROUND_URLS_TEMPLATE.txt`)*
5. `gameConfig.ts`
6. `animation.ts`
7. `types.ts`
8. `App.test.tsx`
9. `utils/persistence.ts`
10. `utils/helper.tsx` *(replaces the shell's minimal `helper.tsx` so TTS/voice and audio helpers work)*
11. `playground_config.json` *(keep the pure single-player structure without `minPlayers`/`maxPlayers`, replacing `schema` and `values` with `v3b latest`'s 8 game knobs)*
