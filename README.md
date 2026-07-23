# Quantum Crypto Zoo

An interactive map of quantum cryptographic primitives below one-way functions —
implications, equivalences, and black-box separations across the three worlds
**QuantuMania** (BQP ≠ QCMA), **CountCrypt** (BQP ≠ PP), and **NanoCrypt**,
laid out after Figure 1 of Chung–Goldin–Gray (CRYPTO 2024).

- Click a **primitive** → ELI5, rigorous definition, notes, relations, key papers.
- Click an **arrow** → the exact theorem and the papers proving it.
- **Papers index** tab → every reference, with clickable chips to every node/edge that cites it.

## Hosting on GitHub Pages

1. Create a repository and put `index.html`, `data.js` (and optionally `data.json`) at its root.
2. On GitHub: **Settings → Pages → Source: Deploy from a branch → main / (root)**.
3. Your zoo is live at `https://<username>.github.io/<repo>/`.

No build step, no dependencies — plain HTML/CSS/JS.

## Editing the zoo

Everything lives in **`data.js`** (strict JSON assigned to `window.ZOO_DATA`):

- `papers` — tag → `{t: title, a: authors, v: venue, u: url}`. Tags like `KT24` are what edges/nodes cite.
- `nodes` — each has `id`, `label`, `sub`, `x`, `y`, `w` (box width), `world` (0/1/2 = band index),
  `eli5`, `formal` (HTML allowed; use `<span class='m'>…</span>` for math italics), `papers` (tags), `note`.
- `edges` — `f` (from id), `t` (to id), `type` (`imp` = construction, `sep` = black-box separation,
  `eqv` = equivalence), `refs` (paper tags), `c` (curve offset: sign flips which side the arc bows),
  `s` (statement shown as title), `d` (theorem description).
- `bands` — the three worlds and their y-ranges; `meta.canvas` sets the drawing size.

`data.json` is a pure-JSON export of the same data for programmatic use; regenerate it with:

```bash
python3 -c "import json;print(json.dumps(json.loads(open('data.js').read().split('=',1)[1].rsplit(';',1)[0]),indent=1))" > data.json
```

## Caveats

Edge and node texts are curated summaries; theorem numbering and exact statements should always
be checked against the linked papers. A few references (marked with Google Scholar links) have not
been link-verified to a specific arXiv/ePrint entry. Corrections and additions welcome via PR.
