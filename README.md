# Disease Diaries — 3D Medical Studio (Stage 1)

Mobile-first Three.js anatomy viewer. Heart and blood vessels are coloured red.

## Stage 1 features (tested)
- Full-body male model (female loads on demand from the ♂/♀ button)
- One-finger rotate, two-finger pinch zoom / pan
- System layers: skin, skeleton, muscles, organs, vessels, nerves + skin opacity
- Tap to select a structure, or search it by name
- Focus (camera fits the structure's real bounding box), Isolate, Reset camera

## Run locally
    npm install
    npm run dev          # http://localhost:5173
    npm run build && npm run preview
    npm test             # headless Android-size smoke test (needs Chrome + preview running)

## Deploy to GitHub Pages (from a phone browser)
1. Create a new GitHub repo, e.g. `disease-diaries-studio`.
2. Upload every file from this folder (keep the folders, including `.github/workflows/deploy.yml`
   and `public/models/*.glb`). Do NOT upload `node_modules` or `dist`.
3. Repo → Settings → Pages → Source: **GitHub Actions**.
4. Push / upload to `main`. Actions tab → wait for the green tick.
5. Open `https://<your-username>.github.io/disease-diaries-studio/`.

## Credits (required)
Anatomy: BodyParts3D © The Database Center for Life Science (CC BY 4.0); female organs: Human
Reference Atlas 3D Reference Organs, HuBMAP (CC BY 4.0); female body: MakeHuman (CC0). Modified by
open-anatomy-3d (https://github.com/MervinR07/open-anatomy-3d), CC BY 4.0. Colours modified by
Disease Diaries. Models are for education only, not for diagnosis. See `public/models/`.
