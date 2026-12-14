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

## What people can do
- Chat with the bot. It reads your face while you type, not only your words
  (it notices a straight-faced "haha", or a "good" typed with a frown).
- Smile challenge: try not to smile for 10 seconds while the bot tries to make you.
- Smile selfie: the bot asks for your biggest smile, holds for 2 seconds, and snaps a photo with the rainbow.
- The bot learns what makes you smile most and sends more of it.
- Tap **smile receipt** (top right of the chat) for a receipt of the visit: smiles, time smiling,
  biggest smile, a smile graph, your smiliest message, your selfie. Download it as a PNG.
- Tap any of your blue messages to save it as an image, set in the font at the smile you sent it with.

Everything stays in the browser and is gone on refresh. Nothing is uploaded.

Testing tip (browser console): `TWS.next='challenge'` or `TWS.next='selfie'` makes that activity come next.

Smile sensitivity: in index.html search for `SMILE_START` (how big a smile must be before it counts, default 0.28) and `SMILE_FULL` (what counts as 100, default 0.85). Raise them to make it less sensitive, lower them for more.

## Publish on GitHub Pages
Upload only `index.html` to the root of a public repository, then
Settings → Pages → Deploy from a branch → `main` / `(root)` → Save.

## font-source/
- `TextWithSmile-MOUT.ttf` — the compiled variable font (one axis: MOUT, -100 frown … +100 smile)
- `t_c_emotion_lowercase-smile.glyphs` — your Glyphs source with the lowercase smile/frown and the new `j`

These are for reference and editing; the page doesn't load them.
