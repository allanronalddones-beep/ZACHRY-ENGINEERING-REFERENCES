# ZACHRY ENGINEERING REFERENCES

**Central database of engineering tools created for Zachry Philippines.**

Engineering references, handbooks and calculators — each one a self-contained static
site that runs in any browser with no installation, no licence and no network once the
page is open.

🔗 **Live site:** https://allanronalddones-beep.github.io/ZACHRY-ENGINEERING-REFERENCES/

---

## What's in here

| Tool | Status | Path |
|---|---|---|
| [Rotating Equipment General Reference](rotary-equipment-handbook/general-reference/) | ✅ Live | `rotary-equipment-handbook/general-reference/` |
| [Centrifugal Pump Knowledge Base](rotary-equipment-handbook/centrifugal-pumps/) | ✅ Live | `rotary-equipment-handbook/centrifugal-pumps/` |
| [Piping Engineering Field Study Guide](piping-handbook/field-study-guide/) | ✅ Live | `piping-handbook/field-study-guide/` |
| Material Selection per API 610 | 🔸 Planned | — |
| Performance Evaluation | 🔸 Planned | — |
| Centrifugal Compressors | 🔸 Planned | — |
| Steam & Gas Turbines | 🔸 Planned | — |
| Fans & Blowers | 🔸 Planned | — |
| Two-Phase Pipe Hydraulics | 🔸 Planned | — |
| Line Sizing Calculator | 🔸 Planned | — |

---

## Structure

Tools are grouped by discipline, one folder per discipline handbook, one folder per tool
inside it.

```
/
├── index.html                          Engineering Tools Database — the hub
├── .nojekyll                           stops GitHub running Jekyll over the site
├── README.md                           this file
│
├── piping-handbook/
│   ├── index.html                      handbook hub — lists its tools
│   └── field-study-guide/              a tool — one self-contained HTML file
│       ├── index.html                  the whole guide: content, CSS and figures
│       ├── README.md                   how that tool is built
│       └── NOTICE.md                   copyright, provenance and verification status
│
└── rotary-equipment-handbook/
    ├── index.html                      handbook hub — lists its tools
    ├── general-reference/              a tool — breadth across every machine family
    └── centrifugal-pumps/              a tool, entirely self-contained
        ├── index.html                  the tool's own landing page
        ├── pages/                      generated content pages
        ├── assets/                     its CSS, JS and search index
        ├── src/                        its source files — edit these
        ├── tools/check_links.py        its link checker
        ├── build.py                    its build script
        ├── README.md                   how that tool is built
        └── NOTICE.md                   its copyright and attribution
```

**Every tool is self-contained.** It can be opened from the live site, copied to a laptop,
or carried on a USB stick, and it will still work. Nothing is shared between tools, so one
tool can never break another — and a tool can be handed to someone as a folder.

---

## Adding a new tool

1. Create the folder — `<discipline>-handbook/<tool-name>/`. Use
   **lowercase-with-hyphens** for folder names; spaces become `%20` in URLs and are
   awkward to type and link.
2. Build the tool so that `index.html` sits at the root of its own folder and every
   internal link is **relative**. That is what lets it work from any location.
3. Add a card for it on the discipline handbook's `index.html`, and on the root
   `index.html` if it should appear on the main hub.
4. If the discipline is new, copy `rotary-equipment-handbook/index.html` as the starting
   point for the new handbook hub.
5. Commit and push. GitHub Pages republishes automatically — usually within a minute.

### Conventions

- **Relative links only.** No absolute paths and no leading `/`, or the tool breaks when
  opened from the file system.
- **No CDN dependencies.** Everything needed must be in the folder, so the tool works
  offline.
- **Light and dark themes**, and a layout that works on a phone — these get used on site,
  on whatever device is to hand.
- **Flag indicative values.** Where a number comes from a standard, name the standard and
  the edition, and say that it is indicative.

---

## Working on the general reference

Hand-written HTML — there is no page generator. Edit the chapter file directly, then
rebuild the one generated artefact:

```bash
cd rotary-equipment-handbook/general-reference
python tools/build_search_index.py   # regenerate assets/search-index.js
```

Its search index is a `.js` file rather than `.json` because `fetch()` is blocked under
`file://` and the tool has to work from a copied folder. Full detail in that tool's own
[README](rotary-equipment-handbook/general-reference/README.md).

---

## Working on the pump knowledge base

It is generated from source files — **do not edit the HTML in `pages/` directly**, it is
overwritten on every build.

```bash
cd rotary-equipment-handbook/centrifugal-pumps
python build.py              # regenerate pages/ index.html and the search index
python tools/check_links.py  # verify every internal link and anchor
python build.py --serve      # build, then serve at http://localhost:8975
```

Requires Python 3 only — standard library, nothing to install. Full detail in that tool's
own [README](rotary-equipment-handbook/centrifugal-pumps/README.md).

---

## Working on the piping field study guide

A **single hand-written HTML file** — no generator, no build step and no dependency, not
even a stylesheet. Edit `index.html` directly, then check the page still balances:

```bash
cd piping-handbook/field-study-guide
python3 -c "
import re; h=open('index.html').read()
[print(t, len(re.findall('<'+t+'[ >]',h)), h.count('</'+t+'>')) for t in ['section','div','svg','table']]"
```

Two traps worth knowing: **figures are numbered in document order** and cross-referenced
from body text, so renumber both together; and **HTML `<b>` does not work inside an SVG
`<text>` element** — it silently breaks the element, so use `<tspan font-weight="700">`.

⚠ Unlike the rotating equipment references, this guide's scope and module sequence came
from a third-party training course. **The eighteen worked examples that carried that
course's problem setups were rewritten**, so all twenty-three in the guide are now
constructed and solved here — and the guide is cleared for the public site. Keep it that way: a new worked example goes in only
if you computed it. The full position, including the nine items still flagged as
unverified, is in that tool's
[NOTICE](piping-handbook/field-study-guide/NOTICE.md).

---

## GitHub Pages

Served by **branch deployment**: Settings → Pages → Source: **Deploy from a branch**,
branch `main`, folder `/ (root)`. The site is plain static files at the repository root,
so there is no workflow and no build step — every push to `main` republishes within a
minute or two. Progress is on the **Actions** tab (`pages build and deployment`).

`.nojekyll` at the root is what stops GitHub trying to process the files with Jekyll —
**keep it there**, or folders and files beginning with an underscore will stop being
served.

**The Pages URL follows the repository name.** GitHub redirects the repository URL after
a rename, but it does **not** redirect the old `github.io` address — the old Pages URL
simply returns 404. If the repository is ever renamed again, update the live-site links
in this README and in each tool's README in the same commit.

If the site goes down, check Settings → Pages first (source still `main` / root), then
re-run the latest `pages build and deployment` run from the Actions tab.

---

## Status and disclaimer

These tools are **engineering references and aids**. They are not design codes, standards
or project specifications, and they do not replace any of them.

> For any design, procurement, acceptance, repair or operating decision, work from the
> current edition of the governing standard, the project specification, and the equipment
> manufacturer's data for the actual machine. Where a tool here conflicts with those
> documents, **those documents govern.**

Each tool carries its own `NOTICE.md` with copyright, attribution and sources.

Copyright © 2026 Zachry Philippines. All rights reserved.

---

## Contributing

Corrections and additions from project experience are what keep these useful. Edit the
tool's source files, rebuild, run its link check, and commit both the source and the
regenerated output.
