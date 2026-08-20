# Mastra Design Tools

Small browser-based tools for the design and marketing team.

Everything here is plain static HTML — no build step, no framework, no server. Each tool is a
self-contained folder with an `index.html`. Open any file directly in a browser and it works,
including offline.

## Tools

| Tool | Status | What it does |
|---|---|---|
| [`thumbnail-generator/`](thumbnail-generator/) | Stable | Bulk-adds the dark overlay and YouTube play button to video thumbnails, renames them with a newsletter prefix, exports as a zip. |

## Structure

```
.
├── index.html               landing page listing the tools
├── thumbnail-generator/
│   └── index.html           the tool
├── vendor/
│   ├── jszip.min.js         vendored dependency (v3.10.1)
│   └── jszip-LICENSE.md
└── README.md
```

## Adding a tool

1. Create a folder, e.g. `my-tool/`, with an `index.html` inside.
2. Add a link to it in the root `index.html`, under **Stable** or **Experimental**.
3. Add a row to the table above.
4. Commit. Vercel deploys automatically.

Keep the "Experimental" split honest. Marketing relies on the stable tools for work going out
the same day — if something is half-finished, it belongs under Experimental so nobody assumes
otherwise.

## Why no build step

Deliberate. These tools are used by people who don't run `npm install`, and maintained
occasionally rather than continuously. A static file that still works untouched in two years
is worth more here than a nicer developer experience. Dependencies are vendored into
`vendor/` for the same reason — no CDN to go down, no version drift.

---

# Deploying

## Vercel

The repo is static, so no framework preset or build command is needed.

1. Vercel dashboard → **Add New… → Project**
2. Import this repo
3. Framework Preset: **Other**
4. Build Command: *leave empty*
5. Output Directory: *leave empty* (serves the repo root)
6. **Deploy**

Every push to `main` redeploys. Pull requests get their own preview URL, which is useful for
"is this ready to show anyone" without touching the live tool.

### Access control

Worth deciding early. Vercel project → Settings → **Deployment Protection**:

- **Vercel Authentication** — only logged-in Mastra team members can open it
- **Password Protection** — one shared password
- **Off** — public to anyone with the URL

Nothing currently in the repo is sensitive (images never leave the browser), so public is
defensible today. But a shared tools zone tends to accumulate things you'd rather not have
indexed by Google, so it's easier to turn protection on now than to notice later.

---

# Notes on the thumbnail generator

## Output

Always `1280 × 720`. Non-16:9 uploads are centre-cropped to fill, with a warning shown on the
preview card.

| Setting | Default |
|---|---|
| Overlay | On, 35% black (slider, 0–100%) |
| YouTube button | On |
| Separator | Hyphen — `63-name.png` |
| Format | PNG (JPG available, quality 0.92) |

Filenames are editable per image. The name is pre-filled from the uploaded file, so anyone
whose source files are already well named can ignore the field entirely. The prefix and
extension are added automatically — you only type the middle part.

Characters illegal in filenames on Windows and macOS (`\ / : * ? " < > |`) are stripped
automatically. Duplicate names within a zip get `-2`, `-3` appended rather than overwriting.

## The YouTube button

Exported from the Figma component (Brand - GROWTH, node `5550:938`) and embedded as an SVG
string near the top of the script.

It uses **`#FF0033`** — the Mastra brand red, *not* standard YouTube red (`#FF0000`). Don't
substitute a generic YouTube logo.

At 1280 × 720, the 212 × 148 button sits at x=534, y=286 — pixel-identical to the Figma frame.

If you re-export it:

- Keep the `xmlns` attribute. The SVG is loaded as a Blob; without it the button silently
  fails to appear.
- Keep `viewBox="0 0 212 148"`, or update `BTN_W` / `BTN_H` and it re-centres itself.
- Avoid backticks and dollar-brace sequences — the SVG lives inside a JS template literal.

## Two sources of truth

The overlay opacity and button artwork exist both in the Figma component and hardcoded in this
tool. If the treatment ever changes, **both** need updating. The tool is the one likely to
drift, since Figma is where the change will get made first.

## Known limits

Processing is synchronous and every image is held in memory as a full 1280 × 720 canvas.
Batches of ~50 are comfortable; several hundred at once will get sluggish on a modest laptop.
If batch sizes grow well beyond that, the fix is to render and zip in chunks rather than
holding every canvas at once.

Needs a current Chrome, Edge, Firefox or Safari (`canvas.toBlob`, `URL.createObjectURL`).
