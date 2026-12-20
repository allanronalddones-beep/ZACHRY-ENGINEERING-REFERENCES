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
| L&T EduTech / Coursera specialization *Design of Industrial Piping Systems* — courses I, III and IV | The scope, the module sequence, the teaching points, and most of the worked examples |
| Personal lecture recordings and study notes made while enrolled on that specialization | The captured content, as transcripts and structured summaries |
| ASME B31.1, B31.3, B31.4, B36.10M, B36.19M, B16.5, B16.9, B16.11, B16.20, B16.21, BPVC Section IX, and the ASTM and API specifications named in the text | Code paragraph numbers, equations, coefficients and dimensional data — verified independently against published references |

Course II of that specialization, *Two-Phase Pipe Hydraulics*, is **not** covered.

### What this reference does not contain

- **No slides, images or figures** from the source course.
- **No verbatim transcript** of any lecture.
- **No course handouts, assessments or assignment material.**
- **No client or project documents** of any kind.

Every page was rewritten as original prose. The twenty figures are original SVG drawn for
this reference from described geometry — including the Moody diagram, which is computed by
solving the Colebrook equation rather than traced from any published chart. Code paragraph
numbers, equations, physical constants and dimensional values are facts and methods, not
expression, and are not subject to copyright.

### The open question

**Several worked examples retain the source course's problem setups and numerical
answers.** Among them: the DN 400 insulated span carrying a 1,765 kg valve at mid-span, the
seven-leg and five-leg flexibility exemption checks, the jacketed DN 100 / DN 150 design,
and several of the transient and network problems in Part A.

A problem setup sits closer to an instructor's expression than a clause citation does. **On
a public repository that is a decision for the document owner, not a technical detail.**
Three positions are available:

1. **Publish as it stands**, accepting that those worked examples are course-derived.
2. **Replace the worked examples** with independently constructed problems using the same
   methods. Methods, equations, code citations and figures are unaffected — only the
   setups and numbers change.
3. **Keep the guide internal**, served from a private location rather than the public site.

Until that is settled, treat this guide as **internal reference material**.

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
register. They include a uniform-withdrawal header loss formula, three transient equations,
two ASTM designations that match no current pipe specification, a stud bolt length
grouping that double-counts the gasket, gate valve service limits that are implausibly
restrictive for the class, and a jacketed-pipe allowable stress taken at the wrong
temperature.

The figures, tables and on-screen data shown in the source lectures were **not** available
in reproducible form. Where the guide needs tabulated data it did not have — Crane f<sub>T</sub>
and equivalent-length tables, the full B36.10M and B36.19M dimension tables, B16.5
pressure–temperature rating tables, support spacing, partial-fill nomographs — it says so
and points to the standard rather than inventing values.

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
