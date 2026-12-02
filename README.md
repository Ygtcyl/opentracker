# OpenTracker — Visual Grocery Item Recognition & Self-Checkout

OpenTracker is a student project for camera-based grocery recognition, including barcode-free produce, real-time item/quantity/cost output, unknown-item handling, and receipt generation through a log bridge and Jasper Studio.

## Project workspace

- **GitHub Project:** [OpenTracker Project Plan](https://github.com/users/Ygtcyl/projects/1)
- **Gantt/Roadmap preview:** [Open timeline](https://github.com/users/Ygtcyl/projects/1/views/1?layout=roadmap)
- **Plan and ownership:** [docs/project-plan.md](docs/project-plan.md)
- **Source documents:** [Project Charter](docs/source/Project_Chart.pdf) · [Project Plan](docs/source/OpenTracker_Project_Plan.pdf)

The Project tracks each WBS activity as an issue and includes sprint, planned owner, predecessor, start date, target date, and status fields. The Start date and Target date fields support the Project's Roadmap/timeline layout.

## Schedule and status

The plan runs from 16 October to 25 December 2026 across an initiation phase and four Scrum sprints. Activities whose planned end date had passed by 2 December 2026 are marked Done at the user's request; this date-based status does **not** independently verify that the work was completed. Sprint 3 is in progress; Sprint 4 is upcoming.

## Success criteria

- At least 85% correct classification on the validation set.
- Console output within 3 seconds of an item appearing on camera.
- 100% of scanned items represented accurately on the receipt.
- Out-of-catalog items flagged as unknown.
- Most public-test participants complete a scan-and-receipt session.
- No excessive CPU/GPU/memory use after optimization.

## Scope

Camera-based grocery recognition, item catalog and pricing, console output, unknown-object fallback, receipt generation, internal/public testing, and resource optimization. Payment processing, live-store deployment, non-grocery recognition, and multilingual receipts are out of scope.