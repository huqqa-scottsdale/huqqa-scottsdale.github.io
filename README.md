# HUQQA Scottsdale menu

This is a static lounge menu for table QR codes. Guests can browse the 13 house mixes, open a mix for details, and open the Full Lounge Menu to search flavors by brand. On the Full Lounge Menu, tapping a flavor opens a short description, and the bowl setups show a photo of each bowl with a strength badge, ordered from strongest to mildest. There is no ordering and no server.

The live site reads **`menu.json`** for the house mixes and **`flavors.json`** for the full flavor catalog.

## Edit the house mixes

Open `menu.json` in any text editor.

- **Change a mix:** edit its `name`, `description`, `category`, `flavorTags`, or `image`.
- **Reorder mixes:** move a whole `{ ... }` block up or down in the `mixes` list.
- **Add a mix:** copy an existing mix block, paste it into `mixes`, and give it a new `id`.
- **Remove a mix:** delete that mix’s `{ ... }` block.
- **Change prices, notes, or button labels:** edit `prices`, `header`, `footerNote`, `brand`, or `nav`.

Keep the JSON punctuation intact: commas between items, quotes around text, and no trailing comma after the last item.

## Edit the full flavor catalog

Open `flavors.json`.

- **Change a flavor:** edit its `name`, optional `note`, or `description`. The `description` is the short tasting note guests see when they tap that flavor.
- **Add a flavor:** copy a flavor block into that brand’s `flavors` list, and include a `description`.
- **Remove a flavor:** delete that flavor’s `{ ... }` block.
- **Add a brand:** copy a brand block and give it a `name` plus a `flavors` list.
- **Reorder brands:** move a brand block up or down in the `brands` list.

## Bowl photos

The Bowl setups on the Full Lounge Menu are listed in `flavors.json` under `bowls`. Each bowl has a `name`, a `strength` label, a `note`, and an `image` path. The `strength` shows as a gold badge on the bowl card. Bowls are listed from strongest to mildest; reorder the blocks to change that order.

- **Cosmo + HMD** — `Highest Strength` — `./images/bowls/cosmo.jpg`
- **Russian Phunnel + HMD** — `Medium–High Strength` — `./images/bowls/russian-phunnel.jpg`
- **Quasar Raas 2** — `Mild–Medium Strength` — `./images/bowls/quasar-raas-2.jpg`
- **Provost** — `Mild Strength` — `./images/bowls/provost.jpg`
- **Traditional bowl** — `Mild Strength` — `./images/bowls/traditional-bowl.jpg`

To replace a bowl photo, put the new file in `images/bowls/` and set that bowl’s `image` to `./images/bowls/` plus the filename. Spell the phunnel bowl **Russian Phunnel**.

## Add or replace a photo

1. Put the photo in the `images/` folder. JPG is best.
2. In `menu.json`, set that mix’s `"image"` to the filename only, for example `"h13.jpg"`.
3. Save both files.

The page looks for photos at `./images/` plus the filename.

## Files to deploy

Upload these together:

- `index.html`
- `menu.json`
- `flavors.json`
- `menu-fallback.js`
- `flavors-fallback.js`
- `favicon.ico`
- `favicon.svg`
- `images/` (including `images/bowls/`)
- `fonts/`

The fallback `.js` files are copies used only when the page is opened directly as a file. After you edit `menu.json` or `flavors.json`, refresh those fallbacks if you still want double-click preview to match. A local server or a static host always reads the JSON files.

## Local preview

```bash
python3 -m http.server 8080
```

Then open `http://127.0.0.1:8080/`. The Full Lounge Menu is at `http://127.0.0.1:8080/#full-menu`.

To refresh the file-open fallbacks after editing the JSON files:

```bash
python3 -c "import json,pathlib; d=json.loads(pathlib.Path('menu.json').read_text()); pathlib.Path('menu-fallback.js').write_text('window.HUQQA_MENU = '+json.dumps(d, indent=2)+';\n'); f=json.loads(pathlib.Path('flavors.json').read_text()); pathlib.Path('flavors-fallback.js').write_text('window.HUQQA_FLAVORS = '+json.dumps(f, indent=2)+';\n')"
```

## Free static hosts

- **GitHub Pages:** serve the repo root.
- **Cloudflare Pages:** no build command; publish the repo root.
- **Netlify:** publish directory `.` and no build command.

Point each table QR code at the published site URL.
