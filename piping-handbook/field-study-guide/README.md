# Piping Engineering Field Study Guide

The whole piping design chain in one page — size the line, specify the material and
components, prove the routing survives, satisfy the code, and build it.

Thirty-three modules in five parts, twenty original figures, forty recall questions, a
quick-reference data sheet and a glossary. Opens in any browser with no installation and
no network.

**Live:** <https://allanronalddones-beep.github.io/ZACHRY-ENGINEERING-REFERENCES/piping-handbook/field-study-guide/>

> ⚠ **Read [NOTICE.md](NOTICE.md) before sharing that link.** Unlike the rotating equipment
> references, this guide's scope, module sequence and teaching points came from a
> third-party training course. **The eighteen worked examples that carried that course's
> problem setups have been rewritten**, so all twenty-three in the guide are now
> constructed and solved here — and the guide is cleared for the public site. The notice sets out what came from where, which values are
> indicative, and the nine items still flagged as unverified.

---

## Where this sits

The rotary equipment handbook covers the machines that move the fluid. This covers the
lines between them — and it is organised as the sequence of questions a line actually
passes through, not as a list of topics.

| Part | Question | Modules | Covers |
|---|---|---:|---|
| **A** | How big? | 01–06 | Reynolds number and regime, boundary layer and entry loss, Bernoulli and Darcy–Weisbach, the Moody diagram, minor losses, orifice/nozzle/venturi, series and parallel networks, Hardy Cross, water and steam hammer, gravity flow |
| **B** | Made of what? | 07–17 | Code vs standard vs specification, ASME B36.10M/B36.19M and schedules, manufacturing routes and the quality factor E, ASTM/API material selection, pipe ends and joints, fittings and olets, flanges and facings, gaskets and bolting, welding qualification to BPVC Section IX, valves, PFD/P&ID/isometrics |
| **C** | Will it survive? | 18–24 | Load classification and the five failure theories, fatigue, flexibility analysis and the §319.4.1 exemption, supports and hangers, expansion joints, jacketed piping, vibration, insulation, buried pipe and cathodic protection |
| **D** | Who says so? | 25–30 | The B31 family and jurisdiction, B31.1 chapter by chapter, B31.3 chapter by chapter with the six fluid service categories, wall thickness per §304.1.2, bends per §304.2, B31.4 and the three codes side by side |
| **E** | How is it built? | 31–33 | The 23-activity construction sequence, ROW and trenching, field welding and coating, lowering-in and tie-in, markers and restoration, HDD / thrust boring / micro tunnelling, hot tapping |

Each part ends where the next one starts. Fail a later question and you return to an
earlier one — the two feedback arrows in Fig. 0 are the expensive part of the chain.

---

## Using it

Open `index.html`. Everything is relative, so it works from the live site, from a copied
folder, or from a USB stick with no network.

- **Navigate** — the chip row under the design chain jumps to any module, part, the data
  sheet, the glossary or the recall check.
- **Search** — `Ctrl+F`. The guide is a single document, so the browser's own find covers
  all 33 modules at once.
- **Theme** — follows the system setting; the toggle in the header overrides it and the
  choice is shared with the rest of the tools database.
- **Print** — `Ctrl+P`. The header bar and site footer are suppressed; wide figures scroll
  on screen and scale on paper.
- **Recall check** — forty questions at the end, each one a judgement call rather than a
  definition. Answer before opening.

### What to reach for

| You need | Go to |
|---|---|
| A friction factor | Module 02 — the Moody diagram, computed from Colebrook |
| A wall thickness | Module 28 — §304.1.2 with the full calculation chain in Fig. 16 |
| A schedule, OD or STD/XS equivalence | Module 08 — dimension extract and the NPS 14 break |
| Which code governs | Module 25 — the jurisdiction map |
| Whether a routing needs formal analysis | Module 19 — the §319.4.1 exemption criterion |
| A support type | Module 20 — Fig. 14, selection by movement |
| Any constant or threshold | The **data sheet** — everything numeric in the guide, on one screen |
| A term you half-know | The **glossary** |

---

## How it is built

A **single hand-written HTML file**. There is no generator, no build step and no
dependency — not even a stylesheet, which is inlined so the page survives being copied
anywhere.

```
field-study-guide/
├── index.html      the whole guide — content, CSS, figures and the theme toggle
├── README.md       this file
└── NOTICE.md       copyright, provenance and verification status
```

That is deliberate. The other tools in this database generate their pages from source;
this one is a single document because it is read front to back as a study text as often as
it is searched, and because a one-file reference is the easiest thing to hand to someone.

### Editing it

Edit `index.html` directly. Three conventions hold it together:

1. **Module sections** are `<section class="module" id="mN">` with
   `<div class="module-head"><span class="modnum">NN</span><h2>Title</h2></div>`. The chip
   navigation links to those ids — if you add a module, add its chip.
2. **Figures are numbered in document order** as `Fig. N` in the `<figcaption>`, and
   several are cross-referenced from body text. Renumber both together or the references
   break.
3. **Component classes carry meaning** — `.worked` for a worked example, `.field` for a
   field application, `.flag` for something unverified or a trap, `.formula-row` for
   equations, `table.matrix` for a selection grid. Use the existing one rather than new
   markup.

Every figure is inline SVG using the page's own CSS custom properties
(`var(--steel)`, `var(--amber)`, `var(--flag)`, `var(--good)`) so it tracks the theme.
**Do not use HTML `<b>` inside an SVG `<text>` element** — SVG does not support it and the
element silently breaks. Use `<tspan font-weight="700">`.

After any edit, confirm the page still balances and nothing escaped:

```bash
python3 - <<'PY'
import re
h = open('index.html').read()
for t in ['section','div','details','figure','svg','table']:
    o = len(re.findall(r'<'+t+r'[ >]', h)); c = h.count('</'+t+'>')
    print(f'{t}: {o}/{c}', 'OK' if o == c else '** MISMATCH **')
ids = set(re.findall(r'id="([^"]+)"', h))
bad = set(re.findall(r'href="#([^"]+)"', h)) - ids
print('broken in-page links:', bad or 'none')
PY
```

### House rules this follows

Relative links only · no CDN dependencies · no `fetch()` · light and dark themes in three
states (system, explicit light, explicit dark) · works at phone width · wide figures
scroll in their own container so the page body never scrolls sideways · indicative values
flagged as indicative, with the standard named.

---

## Status and disclaimer

An engineering reference and study aid. **Not** a design code, standard or project
specification, and not a substitute for any of them. For any design, procurement,
acceptance, repair or operating decision, work from the current edition of the governing
standard, the project specification, and the manufacturer's data. Where this conflicts
with those documents, **those documents govern.**

**Nine items in the guide are flagged as unverified** and must be checked against the
primary standard before use. They are marked where they appear and listed in the guide's
own source register. Copyright, provenance and the full verification position:
[NOTICE.md](NOTICE.md).
