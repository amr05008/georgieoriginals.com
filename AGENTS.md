# AGENTS.md

Static HTML/CSS/JS site for an artist's paintings. No framework, no build step, no tests.
The README covers structure and setup; this file covers only what it leaves out.

## Deploys

- Production deploys from `main` through Vercel's GitHub integration. There is no CI and no
  staging branch, so a push to `main` is a live change. Use a branch and a pull request, and
  ask the owner before anything reaches `main`.
- Keep `buildCommand: null` and `outputDirectory: "."` in `vercel.json`. Without them the site
  deployed but returned 404 on every page, because `index.html` sits in the repo root.
- Never add `routes`, `builds` or `version` to `vercel.json`. Vercel rejects `routes` alongside
  `headers`, and that failed a deploy.
- `/css`, `/js` and `/public/images` are served with a one-year `immutable` cache and the
  filenames are not versioned. Returning visitors keep the old file after an edit. If a change to
  an existing file must show up, rename the file or add a `?v=` query to its reference in the
  same commit.
- `/_vercel/insights/script.js` in `index.html` is Vercel Analytics. It 404s locally. Leave it.

## Images and gallery data

- `npm run optimize` does not update `paintings.json`. Add the entry by hand, with `thumbnail`
  under `thumbs/` and `image` under `optimized/`.
- The optimize script copies originals and does not move them, so every painting is committed
  four times: `paintings/`, `originals/`, `thumbs/`, `optimized/`. It reprocesses every file in
  `paintings/` on each run. Don't delete `originals/`: the favicon and OG scripts read from it.
- The script always writes JPEG data under the input filename. Feed it JPEGs only; a `.png`
  input comes out as a JPEG with a `.png` name.
- `favicon` and `og-image` have their source painting hardcoded (`12_Sunflower.jpeg`,
  `11_fiesta.jpeg`). Renaming or removing those files breaks the scripts.
- `favicon.ico` is a 32px PNG with an `.ico` name, because sharp can't write ICO. Browsers
  accept it.
- `paintings.json` is hand-edited, and one missing comma blanks the whole gallery. Validate it
  after every edit: `node -e "require('./public/data/paintings.json')"`.
- Only `available: false` shows a "Sold" badge. Gallery order is the array order in the JSON.

## Conventions

- All asset paths are root-absolute (`/css/...`, `/public/...`), so opening `index.html` from
  disk shows a broken page. Serve the repo root instead: `python3 -m http.server 3000`.
- Black, white and gray only, with no shadows or gradients, to match the artist's existing
  look. Ask before adding color or decorative effects.

## Ask the owner first

- Anything in the Vercel project or DNS.
- Changes to the About text, painting titles and descriptions (the artist's own words), the
  contact address, or a painting's sold status.
