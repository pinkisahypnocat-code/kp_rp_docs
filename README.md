# Case Archive

A self-updating lore wiki for a Kaiju Paradise roleplay universe, hosted free on GitHub
Pages. Drop a folder with a `content.txt` file anywhere under `content/`, push, and it
shows up on the site automatically — no rebuilding by hand, no other website to touch.

## How it works

- Every folder under `content/` that contains a `content.txt` becomes a document.
- Folders that contain other folders become categories in the sidebar. Nesting can go
  as deep as you like.
- A GitHub Action (`.github/workflows/build-index.yml`) rebuilds `data/index.json`
  automatically every time you push a change under `content/`, then commits the result.
- The site itself (`index.html` / `assets/`) is plain HTML/CSS/JS — it just reads
  `data/index.json` and renders it. No build step, no npm install, nothing to install
  on your computer.

## One-time setup

1. Create a new GitHub repository and push everything in this folder to it.
2. In the repo, go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, pick the `main`
   branch and `/ (root)` folder, then save.
4. Wait a minute or two — GitHub will give you a URL like
   `https://your-username.github.io/your-repo-name/`. That's your site.

The included `content/` folder has example files (Factions, Characters, Locations, plus
two sample faction pages) so you can see the format working immediately. Replace or
delete them with your own lore.

## Adding a new document

1. Make a new folder anywhere under `content/`, named after the topic, e.g.
   `content/factions/coast-guard`.
2. Put a `content.txt` file inside it.
3. Start the file with a heading, and optionally a `>` line under it for a short
   one-line description — this becomes the bold name + short description at the top
   of the page:

   ```
   # Coast Guard
   > Patrols the harbor after dark, first to respond to any breach

   Body text goes here. Blank lines start a new paragraph.

   **Status:** Active
   - bullet point
   - another bullet point
   ```

4. Commit and push. Within about a minute the GitHub Action rebuilds the index and the
   new page appears in the sidebar — nobody needs to touch any code.

### Formatting supported in content.txt

- `# Heading`, `## Heading`, `### Heading`
- `> short description` — only works directly under the `#` title; becomes the small
  tagline next to the photo
- Blank line = new paragraph
- `- item` = bullet list
- `**bold**` and `*italic*`
- `![caption](image.jpg)` on its own line = an inline picture with a caption
  (see **Adding images** below)

Anything else is shown as plain text, so you can't easily break it.

### Adding images

Two ways to use pictures, and you can use both in the same document:

**A profile photo at the top of the page** (like the sketch: photo + bold name + short
line) — just add an image file named exactly `cover` next to `content.txt`:

```
content/characters/rex/
  content.txt
  cover.jpg
```

No markup needed — if a `cover.png`/`cover.jpg`/`cover.jpeg`/`cover.webp`/`cover.gif`
file exists in the same folder as a `content.txt`, it's picked up automatically.

**Pictures inside the body of the text** (screenshots, transformation stages, maps,
reference sheets, etc.) — put any other image file in the same folder, then reference
it from `content.txt` on its own line:

```
![Stage two, three days after exposure](stage-two.jpg)
```

The text in the brackets becomes a small caption under the image.

### Browsing — swipe, buttons, or arrow keys

Documents that sit in the same category can be flipped through without going back to
the sidebar:
- **Touch:** swipe left/right on the document
- **Keyboard:** ← / → arrow keys
- **Mouse:** Previous / Next buttons at the bottom of the page

Opening a document from the sidebar tree, jumping into a sub-folder, or going back up
each animate in a different direction, so it reads like flipping through a case file
rather than a page just appearing.

### Sub-categories

Nesting folders nests categories. For example:

```
content/
  factions/
    content.txt          <- "Factions" category page
    hunters/
      content.txt         <- a document under Factions
    kaiju/
      content.txt          <- a document under Factions
      subject-07/
        content.txt          <- nested under Kaiju
```

A folder doesn't need its own `content.txt` to act as a category — if it only holds
sub-folders, it just becomes a plain listing page in the sidebar.

## Running the index build locally (optional)

If you want to preview `data/index.json` after editing files, without waiting for
GitHub Actions:

```bash
python3 scripts/build_index.py
```

Then open `index.html` in a browser (or run any local static server, e.g.
`python3 -m http.server`) to preview.

## Project structure

```
content/                  your lore lives here
  content.txt               root/home page
  factions/
  characters/
  locations/
data/index.json           auto-generated — do not edit by hand
scripts/build_index.py    the script that generates data/index.json
.github/workflows/        the GitHub Action that runs the script automatically
index.html, assets/       the site itself
```
