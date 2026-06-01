# Estimation Methodology & Limitations

**Companion document to the system design and Facade Studio prototype.**
This explains how a single exterior photo is turned into a quantity-and-cost estimate, the formulas used, the accuracy you can expect, and what the system deliberately does not attempt.

---

## 1. How the estimate is produced

The estimate is built in six steps. Each step's output feeds the next, and every number traces back to a measured area or length — there are no opaque guesses.

**Step 1 — Quality gate.** The uploaded image is checked for usable resolution. Below a minimum width the user is warned that measurements will be rougher and a wider, straight-on shot is preferred. This protects the rest of the pipeline from inputs that can't be measured reliably.

**Step 2 — Structure mapping.** The user traces each surface as a region — walls, balcony, pillars, parapet, gate, roof edge — and railings as lines. Windows and doors are traced as *openings*. Each region is labelled and categorised, and can be edited or deleted. This is the human-in-the-loop equivalent of the segmentation stage in the full system; in production a segmentation model proposes these regions and the user only corrects them.

**Step 3 — Scale calibration.** A single photo has no inherent scale, so the user draws one line over a dimension they know — typically a door (~2.1 m) — and enters its real length. This is the keystone of the whole estimate. From it the system derives a single conversion factor:

```
metres_per_pixel = known_length_in_metres / pixel_length_of_reference_line
```

Every subsequent measurement uses this one factor, so calibrating one dimension calibrates the entire facade.

**Step 4 — Area & length measurement.** With the scale known, each region is measured directly in image coordinates and converted to real units:

```
area  (px²)  → shoelace formula over the polygon vertices
length(px)   → sum of segment lengths along the polyline

area_sqft   = area_px  × metres_per_pixel²  × 10.7639      (m² → ft²)
length_ft   = length_px × metres_per_pixel  × 3.28084      (m  → ft)
```

Openings are then subtracted from the surface they sit on:

```
net_area(material) = Σ surface_regions(material) − Σ openings_assigned(material)
```

**Step 5 — Quantity calculation.** Net measurements become buildable quantities using per-material coverage, packaging, and wastage factors. The formula depends on how the material is sold:

```
Paint (sold by litre):
    litres = net_area × coats ÷ coverage_per_litre × (1 + wastage)

Area-rate materials (texture, stone cladding, ACP panel — sold by sq ft):
    quantity_sqft = net_area × (1 + wastage)

Tile (sold by box):
    tiles = ceil( net_area × (1 + wastage) ÷ tile_area )
    boxes = ceil( tiles ÷ tiles_per_box )

Railing (sold by running foot):
    running_ft = length × (1 + wastage)
```

Wastage is material-specific (e.g. paint 5%, cladding 8%, tile 10%) because cutting and breakage differ by material.

**Step 6 — Cost calculation.** Each line is split into material and labour, with all rates editable:

```
material_cost = quantity × material_rate
labour_cost   = net_measure × labour_rate        (labour costed on net area/length, no wastage)
line_total    = material_cost + labour_cost

subtotal      = Σ line_total
grand_total   = subtotal × (1 + contingency%)
```

Because cost is the last step and depends only on rates, editing any rate recomputes instantly without re-measuring anything.

---

## 2. Worked example

Reference: a door drawn as a 150-pixel line, entered as 2.1 m.

```
metres_per_pixel = 2.1 / 150 = 0.0140 m/px
```

| Item | Measured | Formula | Quantity | Cost |
|---|---|---|---|---|
| Wall — emulsion paint | 90,000 px² → 189.9 sqft, less 40 sqft window = **150 sqft net** | 150 × 2 ÷ 130 × 1.05 | 2.42 L | material ₹448 + labour ₹2,700 = **₹3,148** |
| Plinth band — stone cladding | **60 sqft net** | 60 × 1.08 | 64.8 sqft | material ₹8,100 + labour ₹4,320 = **₹12,420** |
| Balcony — glass railing | **18 ft** | 18 × 1.05 | 18.9 rft | material ₹16,254 + labour ₹2,700 = **₹18,954** |

Subtotal ₹34,522, plus 5% contingency → **grand total ≈ ₹36,248.** Every figure is recomputed the moment a measurement, material, or rate changes.

---

## 3. Accuracy and confidence

The estimate is an advisory planning figure, not a survey. Its accuracy is governed mainly by the scale reference and the camera angle:

- **Scale reference quality.** The whole estimate is anchored to one measured dimension. Because areas scale with the *square* of the conversion factor, a 5% error in the reference length becomes roughly a 10% error in area. A user-entered measurement (high confidence) is far better than a guessed standard size.
- **Camera angle.** Measurement assumes each surface is roughly parallel to the image plane. A straight-on photo measures well; a steeply angled shot foreshortens surfaces and biases areas. The tool guides the user toward a frontal shot for this reason.
- **Tracing precision.** Areas are only as good as the traced outlines; rough tracing produces rough areas.

In practice, with a frontal photo and a genuinely known reference dimension, areas land within roughly ±10–15%, which is adequate for budgeting and contractor discussion. The output is intended to *narrow* uncertainty before construction, not to replace a site measurement.

---

## 4. Limitations

- **Single image, single plane.** The system measures surfaces facing the camera. Recessed, oblique, or wrapped surfaces (the returns of a deep balcony, the sides of a projecting bay) are approximated or missed. Multi-view capture would address this and is noted as a future enhancement.
- **Scale is user-dependent.** With no reference object detected automatically in the prototype, calibration relies on the user supplying one accurate dimension. An incorrect reference silently scales the whole estimate.
- **Occlusions can't be measured.** Surfaces hidden behind trees, vehicles, or compound walls aren't visible and so aren't costed; they must be added manually.
- **Visualisation is indicative, not photorealistic.** The redesign uses material compositing to convey look and intent. It is a decision aid, not a rendering or a construction drawing; real appearance varies with material batch and lighting. The full system substitutes structure-preserving generative rendering here.
- **Rates are illustrative.** Default rates are placeholders in INR and must be set to current local market figures before the total is treated as a budget.
- **Scope.** Exterior finishes only. No structural, load-bearing, waterproofing, or interior work is estimated, and the figures are advisory, not a binding quotation.
- **Prototype input.** The prototype is built for desktop (mouse-based tracing); touch input and automatic segmentation are part of the production system, not this build.

---

## Appendix — Two-minute demo

1. Open `facade-studio.html` in a desktop browser. Click **Load sample facade**.
2. **Surface region** → trace the large front wall, then **Finish**. Trace one window the same way and set its category to *Window (opening)*.
3. **Set scale** → draw a line down the door, enter `2.1`, unit `m`. The scale flag turns green and areas appear.
4. Select the wall region → assign **Exterior emulsion**; select the window → leave as opening. Toggle **Showing: Redesign / Original** to compare.
5. Open the **Estimate** tab — quantities and cost are populated. Edit a rate to watch the total recompute.
6. **Generate Report** — produces the before/after view with the bill of quantities and opens the print dialog (save as PDF).
