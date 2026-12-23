# Editing the Applied Ethics interactive readings

Live site: http://learn.gellasch.com/ae-c5s01-int/
Repository: https://github.com/dagella/aec-interactives

## Method 1: GitHub in the browser (no installs)

Best for small text changes.

1. Open https://github.com/dagella/aec-interactives and sign in.
2. Click the folder `ae-c5s01-int`, then click `index.html`.
3. Click the pencil icon (top right of the file view).
4. Find the text you want to change (Ctrl+F works in the editor). Edit it.
5. Click "Commit changes...", leave the default message or type a short note, then click "Commit changes" (commit directly to main).
6. Wait about one minute, then reload the live site.

To add an image or video:
1. Open the folder it belongs in (for example `ae-c5s01-int/media/portraits`).
2. Click "Add file" > "Upload files", drag the file in, and commit.
3. Tell Atelier the filename, or edit the `src="..."` in `index.html` yourself.

Keep file names lowercase, with hyphens instead of spaces.

## Method 2: VS Code on your computer

Best for larger edits and for seeing the whole page at once.

One-time setup:
1. Install VS Code from https://code.visualstudio.com
2. Open VS Code, click the account icon (bottom left), and sign in to GitHub.
3. Choose File > Clone Repository, and select `dagella/aec-interactives`. Pick a folder you will remember.
4. Open the Extensions panel (the squares icon on the left), search "Live Server", and install it.

Each editing session:
1. File > Open Folder, and open the cloned `aec-interactives` folder.
2. Open `ae-c5s01-int/index.html` and edit it.
3. Right-click the file and choose "Open with Live Server" to preview it in your browser. It refreshes as you save.
4. Save with Ctrl+S.
5. Click the Source Control icon (the branch icon on the left). Type a short message in the box, click the check mark to commit, then click "Sync Changes" to publish.

Adding media in VS Code: drop the file into the right folder in the Explorer panel, then commit and sync as above.

## Rules of thumb
- Text inside `<p>` and `<li>` tags is safe to edit. Leave the surrounding `<` and `>` characters alone.
- Do not delete a `</p>`, `</button>`, or `</section>` tag. Those end blocks, and removing one breaks the page below it.
- If the page goes blank after a change, undo it. In GitHub, open the commit history and revert, or ask Atelier.
- Popover definitions live in the script near the bottom of `index.html`, inside a block that starts with `"term name": \``. Edit the text between the backticks.
