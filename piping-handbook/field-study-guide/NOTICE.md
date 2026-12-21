# Copyright and Attribution

## This work

Copyright © 2026 Zachry Philippines. All rights reserved.

The prose, tables, figures and stylesheet in this folder were written and drawn for this
reference. No licence is granted by publication. If you want to reuse any part of it,
ask first.

---

## ⚠ Provenance — read this before sharing the link

**This guide differs from the other tools in this database.** The rotating equipment
references were written independently from published standards and established practice.
**This one was compiled from a specific third-party training course**, and that difference
matters for how it may be shared.

### What it was compiled from

| Source | What it supplied |
|---|---|
| L&T EduTech / Coursera specialization *Design of Industrial Piping Systems* — courses I, III and IV | The scope, the module sequence and the teaching points |
| Personal lecture recordings and study notes made while enrolled on that specialization | The captured content, as transcripts and structured summaries |
| ASME B31.1, B31.3, B31.4, B36.10M, B36.19M, B16.5, B16.9, B16.11, B16.20, B16.21, BPVC Section IX, and the ASTM and API specifications named in the text | Code paragraph numbers, equations, coefficients and dimensional data — verified independently against published references |

Course II of that specialization, *Two-Phase Pipe Hydraulics*, is **not** covered.

### What this reference does not contain

- **No slides, images or figures** from the source course.
- **No verbatim transcript** of any lecture.
- **No course handouts, assessments or assignment material.**
- **No client or project documents** of any kind.

- **No worked examples** from the source course. See below.

Every page was rewritten as original prose. The twenty figures are original SVG drawn for
this reference from described geometry — including the Moody diagram, which is computed by
solving the Colebrook equation rather than traced from any published chart. Code paragraph
numbers, equations, physical constants and dimensional values are facts and methods, not
expression, and are not subject to copyright.

### Worked examples — resolved

An earlier revision of this guide retained several of the source course's problem setups
and numerical answers. A problem setup sits closer to an instructor's expression than a
clause citation does, and on a public repository that is a decision for the document owner
rather than a technical detail. **It was taken, and all eighteen of them were rewritten.**

The guide holds **twenty-three worked examples**. Eighteen carried course setups and were
rewritten; the other five — the pressure-design and bend-thickness problems in Modules 28
and 29, the MTO tonnage calculation, and the BPVC Table QW-253 reading — were already
computed here and were left alone. **All twenty-three are now constructed and solved
here.** The setups were
chosen to carry a specific teaching point and the arithmetic was computed to convergence,
not quoted. Among the replacements:

| Was | Is now |
|---|---|
| DN 400 insulated span, 1,765 kg valve, 2 m | NPS 8 Sch 40, 3 m anchored span, 180 kg valve — and it now carries the pressure term, which dominates |
| Seven-leg and five-leg exemption checks | Two routings between the same two anchors, differing only in developed length |
| Jacketed DN 100 in DN 150 | DN 80 core in DN 150 jacket, taken through to the external-pressure case that actually governs |
| Class 300 derating, Group 3.14 | Class selection for 18 bar g at 250 °C, Group 1.1, cross-checked against the customary column |
| CAEPIPE stress-ratio ladder (Fig. 13) | The §319.4.1(c) criterion evaluated at five developed lengths — arithmetic the reader can reproduce |
| Transient and network problems in Part A | Colebrook solved to convergence; Hardy Cross iterated to a closed loop sum |

Methods, equations, code citations and the other nineteen figures were unaffected by the
rewrite — only the setups and numbers changed. Where a replacement example needs an
allowable stress, modulus or expansion coefficient, the value is an **explicit, flagged
input** taken from the named code table, and the jacketed-pipe example demonstrates that
its answer is insensitive to the exact figure.

This guide is cleared for the public site.

---

## Standards

References to ASME, ASTM, API, ANSI, AWS, MSS, NACE and ISO documents throughout are
**citations for orientation only**. Those standards are the copyright of their respective
bodies and are **not reproduced here**. Clause numbers are named so you know where to look.
Values attributed to a standard are indicative, reflect the edition current at the time of
writing, and **editions are superseded.**

Obtain the current edition of any standard you intend to work to from the issuing body.
Where this reference conflicts with the standard, the project specification, or the
equipment manufacturer's manual, **those documents govern.**

---

## Verification status

The guide's own **Source register** section carries the full position. In summary:

**Independently verified** against published references, not taken from the lectures alone:
the ASME B31.3 §304.1.2 pressure design thickness equation and its `t < D/6` and
`P/(SE) ≤ 0.385` validity limits; the Table 304.1.1 Y coefficients; the Table A-1B
longitudinal weld joint quality factors; the B31 series scope boundaries; and the
ASME B36.10M dimensional data.

**Corrected in place**, with the correction flagged at the point it appears: five errors
carried from the source lecture transcripts — among them a dimensionally impossible
thick-wall trigger (`P ≥ D₀/6`, which compares a pressure to a length; the code condition
is `t ≥ D/6`), a misattributed weld-imperfection clause, and an inverted statement about
flange pressure–temperature derating.

**Flagged and unresolved — do not cite any of these without checking the primary
standard:** nine items, each marked in the text where it appears and listed in the source
register. They are a uniform-withdrawal header loss formula; three transient equations
(slow-closure pressure rise, the Moody valve-force equation, the Becker two-phase sonic
velocity equation); two ASTM designations that match no current pipe specification; a
spiral-serrated roughness given in millimetres where micrometres are meant; a stud bolt
length grouping that double-counts the gasket; gate valve service limits that are
implausibly restrictive for the class; and a rigid-frame gap and deflection limit with no
stated basis.

No figure, table or on-screen datum from the source lectures is reproduced here. Where the
guide needs tabulated data it does not hold — Crane f<sub>T</sub> and equivalent-length tables,
the full B36.10M and B36.19M dimension tables, support spacing, partial-fill nomographs —
it says so and points to the standard rather than inventing values. The one deliberate
exception is a **six-column Group 1.1 extract from B16.5 Table 2-1.1** in Module 13,
without which the derating point cannot be made at all; it is taken from the published
standard, and the worked example shows it cross-checked against the customary (psig)
column by unit conversion.

---

## Trademarks

Product and company names appearing in the text are the trademarks of their respective
owners, used here for identification only.

---

## Disclaimer

This material is provided for reference and training. It is not a design code, a standard,
or a project specification, and it is not a substitute for any of them. No warranty is
given as to the accuracy or completeness of any value in it, and no liability is accepted
for any use made of it.

Engineering decisions remain the responsibility of the competent engineer making them,
working from current standards and verified equipment data.
