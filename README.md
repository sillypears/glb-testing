# Rivals 2 move assets

Static, CORS-enabled asset host for the Rivals 2 wiki `MoveViewer`.

Each character has **one shared model** and a **moves-lite** folder of tiny
animation + hitbox GLBs:

```
<Char>/<Skin>/SK_*.glb                 shared skinned model (textures included)
<Char>/<Skin>/moves-lite/<Move>.glb    animation + embedded hitbox metadata
<Char>/<Skin>/moves-lite/<Move>.json   standalone copy of the same metadata
index.html                             human-readable index
manifest.json                          machine-readable paths
checksums.sha256                       SHA-256 of every published file
```

The large full-model bakes from `<Char>/<Skin>/moves/` are intentionally **not**
included; every move reuses the shared model.

The viewer reads the metadata embedded in the GLB. The per-move `.json`
files are included for older viewers, inspection, and external tools.


Current contents: **17 characters, 552 moves, 1121 asset
files** (~289.7 MB). Largest file: Olympia/Default/SK_Oly_Default.glb (9.9 MB).

## Publish with GitHub Pages

1. Create an empty **public** repo on GitHub, e.g. `rivals2-move-assets`.
2. From this folder:

   ```bash
   git init -b main
   git add -A
   git commit -m "Rivals 2 move assets"
   git remote add origin https://github.com/USER/REPO.git
   git push -u origin main
   ```

   If this folder already has a `.git` (because you generated it with
   `--git-init`), skip the `git init`/`commit` lines and just add the remote
   and push.

3. Repo **Settings -> Pages -> Build and deployment**:
   - Source: **Deploy from a branch**
   - Branch: **main**, Folder: **/ (root)**
   - Save.
4. Wait for the deployment, then check CORS:

   ```bash
   curl -sI https://USER.github.io/REPO/Absa/Default/moves-lite/Abs_Jab.glb \
     | grep -i access-control
   ```

   GitHub Pages should answer `access-control-allow-origin: *`.
5. Open `https://USER.github.io/REPO/` to see the index.

## Use in the wiki

The viewer derives the shared model from the `moves-lite/` URL and the
`baseModel` name embedded in the move GLB, so only `src` is required:

```wikitext
{{MoveViewer
| src    = https://sillypears.github.io/glb-testing/Absa/Default/moves-lite/Abs_Bair.glb
| height = 600
}}
```

If your template has a `model` parameter, it can override the derived model:

```wikitext
{{MoveViewer
| model  = https://sillypears.github.io/glb-testing/Absa/Default/SK_Abs_Default.glb
| src    = https://sillypears.github.io/glb-testing/Absa/Default/moves-lite/Abs_Bair.glb
| height = 600
}}
```

## Regenerate

From the project root (not from this folder):

```bash
python3 tools/bake_move.py --all --split
python3 tools/publish_pages.py --out Rivals2/_pages \
    --base-url https://USER.github.io/REPO --clean --git-init
```

`--clean` preserves this folder's `.git`, so reruns update the working tree and
`--git-init` creates a follow-up commit. Nothing is pushed automatically.

## Notes

- GitHub Pages serves `Access-Control-Allow-Origin: *`, so the wiki can load
  these files cross-origin.
- Pages caches files for about 10 minutes. If a re-upload seems stale, add a
  query string to the wiki `src`, e.g. `.../Abs_Jab.glb?v=2`.
- GitHub Pages limits a published site to about 1 GB. This site is well under
  that; the largest single file is under GitHub's 100 MB hard limit.
- Verify a clone/upload with `sha256sum -c checksums.sha256`.
- `.nojekyll` is included, so GitHub Pages serves the files verbatim.
- These assets are Rivals 2 game data and belong to their respective owners;
  this repo only hosts them for the wiki's move viewer.
- Binary assets make history large. Prefer one commit per asset update, and
  squash/amend while iterating instead of keeping every re-bake.

## Characters

| Character | Moves |
| --- | --- |
| Absa | 32 |
| Clairen | 31 |
| Etalus | 32 |
| Fleet | 32 |
| Forsburn | 33 |
| Galvan | 32 |
| Gouie | 31 |
| Kragg | 36 |
| LaReina | 35 |
| Loxodont | 31 |
| Maypul | 32 |
| Olympia | 31 |
| Orcane | 34 |
| Ranno | 32 |
| Slade | 34 |
| Wrastor | 32 |
| Zetterburn | 32 |
