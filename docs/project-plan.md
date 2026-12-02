# OpenTracker project plan

**Project period:** 16 October–25 December 2026  
**Methodology:** Scrum, four sprints  
**Project board:** [OpenTracker Project Plan](https://github.com/users/Ygtcyl/projects/1)

## Sprint schedule

| Phase | Dates | Goal |
|---|---|---|
| Initiation | 16–20 Oct 2026 | Project charter and team setup |
| Sprint 1 | 21 Oct–3 Nov 2026 | Environment setup, ML fundamentals, practice prototype |
| Sprint 2 | 4–20 Nov 2026 | Item catalog, dataset collection, annotation and data split |
| Sprint 3 | 23 Nov–8 Dec 2026 | YOLO training, back-end/receipt, integration and testing |
| Sprint 4 | 9–24 Dec 2026 | Conflict handling, unknown-item option, optimization and public test |

## Work breakdown and ownership

The Project issue cards are the source of truth for status and include planned start/target dates, sprint and predecessor fields. Their date ranges follow the sprint windows in the source plan because the activity-level Gantt bars are graphical and are not represented as machine-readable dates in the PDF text.

| WBS | Activity | Planned owner(s) | Sprint | Predecessor(s) |
|---|---|---|---|---|
| A | Project charter | Yiğit Çaylı | Initiation | — |
| D | Project plan | Yiğit Çaylı | Initiation | A |
| B | Environment setup & ML study | Civancan Akta | Sprint 1 | A |
| C | Practice prototype & Sprint 1 review | Harun İlker Kaya | Sprint 1 | B |
| E | Item catalog & dataset collection | Civancan Akta | Sprint 2 | C |
| F | Annotation & train/validation split | Mert Ali Maden | Sprint 3 | E |
| G | MySQL DB, back-end & receipt bridge | Mert Önder | Sprint 3 | E |
| H | YOLO training & ML classifier | Civancan Akta; Harun İlker Kaya | Sprint 3 | F |
| I | Integration & testing | Mert Ali Maden | Sprint 3 | G, H |
| J | Conflict resolution & unknown-object option | Harun İlker Kaya | Sprint 4 | I |
| K | Resource-usage optimization | Mert Ali Maden | Sprint 4 | J |
| L | Public test preparation | Yiğit Çaylı; Mert Ali Maden | Sprint 4 | I |
| M | Public test | Mert Ali Maden | Sprint 4 | K, L |
| N | Final report & presentation | Yiğit Çaylı | Sprint 4 | M |
| — | Scrum meetings (all sprints) | All five team members | All sprints | — |

## Status interpretation

As requested, activities with planned target dates before 2 December 2026 are marked Done. This is a date-based administrative status, not independent evidence that the work was completed. Sprint 3 items remain in progress and Sprint 4 items remain Todo until their planned work is reached.

## Project targets

- Detection accuracy ≥85%; console response within 3 seconds.
- Receipt contains 100% of scanned items with correct name, quantity and cost.
- Unknown items are flagged rather than misclassified.
- Most public-test participants complete a scan-and-receipt session.
- Target hardware runs without excessive CPU/GPU/memory use.

See the source charter and schedule PDFs in `docs/source/` for full scope, estimates, risks, and methodology.
## Gantt chart

```mermaid
gantt
title OpenTracker schedule (2026)
dateFormat YYYY-MM-DD
axisFormat %d %b

section Initiation
A Project charter — Yiğit Çaylı :done, a, 2026-10-16, 5d
D Project plan — Yiğit Çaylı :done, d, 2026-10-16, 19d

section Sprint 1 — 21 Oct to 3 Nov
B Environment setup & ML study — Civancan Akta :done, b, 2026-10-21, 14d
C Practice prototype & review — Harun İlker Kaya :done, c, 2026-10-21, 14d

section Sprint 2 — 4 to 20 Nov
E Item catalog & dataset — Civancan Akta :done, e, 2026-11-04, 17d

section Sprint 3 — 23 Nov to 8 Dec
F Annotation & split — Mert Ali Maden :active, f, 2026-11-23, 16d
G Database, back-end & receipt bridge — Mert Önder :active, g, 2026-11-23, 16d
H YOLO training & classifier — Civancan Akta, Harun İlker Kaya :active, h, 2026-11-23, 16d
I Integration & testing — Mert Ali Maden :active, i, 2026-11-23, 16d

section Sprint 4 — 9 to 24 Dec
J Conflict resolution & unknown items — Harun İlker Kaya :j, 2026-12-09, 16d
K Resource optimization — Mert Ali Maden :k, 2026-12-09, 16d
L Public test preparation — Yiğit Çaylı, Mert Ali Maden :l, 2026-12-09, 16d
M Public test — Mert Ali Maden :m, 2026-12-09, 16d
N Final report & presentation — Yiğit Çaylı :n, 2026-12-09, 17d

section All sprints
Scrum meetings — all five team members :active, scrum, 2026-10-16, 70d
```

This calendar view uses the sprint date ranges in the source plan. The issue cards and Project date fields retain each activity's planned start and target dates.