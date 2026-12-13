# Text With Smile

Everything runs from `index.html`. The font is already built into it.

## Open in VS Code
1. Unzip `text-with-smile.zip`.
2. VS Code → File → Open Folder… → choose the `text-with-smile` folder
   (the one that has `index.html` directly inside it).
3. Install **Live Server** when VS Code suggests it (or search "Live Server" in Extensions).
4. Right-click `index.html` → **Open with Live Server** → it opens at http://localhost:5500
5. Allow the camera.

Use `localhost`, not a `192.168…` address — browsers only allow the camera on localhost or https.
If something breaks, a red box at the top of the page shows the error.

## Publish on GitHub Pages
Upload only `index.html` to the root of a public repository, then
Settings → Pages → Deploy from a branch → `main` / `(root)` → Save.

## font-source/
- `TextWithSmile-MOUT.ttf` — the compiled variable font (one axis: MOUT, -100 frown … +100 smile)
- `t_c_emotion_lowercase-smile.glyphs` — your Glyphs source with the lowercase smile/frown and the new `j`

These are for reference and editing; the page doesn't load them.
