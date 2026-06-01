# Facade Studio

Browser-based tool for redesigning a house exterior and estimating renovation cost from a single photo. Trace the surfaces, calibrate scale from one known dimension, apply materials, and export a costed report.

## Run

No build step or server. Open `facade-studio.html` in a desktop browser (Chrome, Firefox, or Safari).

> Open it as a downloaded file in a normal browser tab — the scale entry and report export use native dialogs that some embedded/preview frames block.

## Workflow

1. **Capture** — *Upload photo* or *Load sample facade* (a generated facade for demoing without an image). A straight-on shot works best.
2. **Map** — use *Surface region* to trace walls, balcony, pillars, etc.; use *Railing line* for railings. Click to drop corners, then *Finish* (or Enter / double-click). Click a region any time to rename, recategorize, or delete it.
3. **Scale** — *Set scale*, draw a line over one known dimension (e.g. a door height ≈ 2.1 m), and enter its real length. This calibrates every measurement.
4. **Materials** — assign a catalog material to each region; the canvas re-renders the redesign. Toggle *Showing: Redesign / Original* to compare. Mark windows/doors as openings so they deduct from net area.
5. **Estimate** — the *Estimate* tab lists quantities and cost. All rates are editable and totals recompute live; adjust the contingency % as needed.
6. **Report** — *Generate Report* builds a before/after view with the bill of quantities and cost, and opens the print dialog (save as PDF).

## Scope

This is a Phase-1 prototype demonstrating the full pipeline: capture → structure → redesign → calibrated measurement → quantities → cost → report.

Structure mapping is done by manual tracing (human-in-the-loop) and the redesign by canvas material compositing. In the full system these stages are served by ML — segmentation (SegFormer / SAM) and structure-preserving generation (diffusion + ControlNet) — behind the same workflow. See the system design document for the complete architecture.

## Notes

- Built for desktop (drawing uses mouse input).
- Areas are derived from one calibrated photo and are advisory; confirm on-site measurements before committing a budget.
- Rates are illustrative (INR) and should be set to current local market figures.
