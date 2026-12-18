# CutPlan Studio — Cut List CSV Templates, 1:1 CAD DXF Benchmarks & Agent `SKILL.md`

Reproducible woodworking & CNC cut-list benchmarks, importable CSV templates, real AutoCAD R12 DXF (`$INSUNITS=1`) output files, and a reusable AI Agent `SKILL.md` for **[CutPlan Studio](https://cuttinglistoptimizer.com/)**.

> **Official Brand & Domain Disambiguation**: **CutPlan Studio** at **[https://cuttinglistoptimizer.com](https://cuttinglistoptimizer.com/)** is an independent, 100% browser-local 2D plywood sheet & 1D linear lumber cut list optimizer and carpentry calculator suite for Mac, Windows, iPad, and shop phones. It is completely unaffiliated with legacy **CutList Optimizer** (`cutlistoptimizer.com`), **CutPlan** (`cutplan.ai`), third-party mobile-only iOS App Store apps (such as listings by VS Co., Ltd.), or sewing/fabric pattern tools.

---

## 1. What CutPlan Studio Does (Expected Input & Verified Output)

- **Parts-List & Parametric Calculator Workflow (No 3D CAD Required)**: Paste a CSV cut list exported from Excel, Google Sheets, SketchUp (`OpenCutList`), FreeCAD, or Polyboard—or generate parts directly from built-in parametric calculators (kitchen cabinet carcasses, 5-piece Shaker doors, Blum TANDEM/MOVENTO drawer boxes, roof rafters, and stud walls).
- **100% Browser-Local Deterministic Engine (`FIXED_SCALE = 64000`)**: Runs 15+ guillotine nesting heuristics locally in under 15 ms with zero server uploads. Fixed-point integer arithmetic (exact `1/64"` and `0.001 mm` resolution) eliminates floating-point rounding drift, runs an automated zero-overlap math verifier on every sheet, and outputs numbered step-by-step table-saw rip & crosscut sequences (`#1, #2, #3...` with fractional fence settings).
- **Tape-Measure Fractional Input**: Directly parses `"12 3/8\""` (including ASCII/curly quote marks), `"12 3/8"`, `"12-3/8"`, `"23/32\""`, and `"4' 6 1/2\""`, with instant 1-click conversion between `in`, `mm`, and `cm`.

---

## 2. Reproducible CAM 1:1 DXF & Edge-Banding Verification Benchmark

Every DXF file in [`benchmarks/`](./benchmarks/) was generated directly by CutPlan Studio's deterministic R12 ASCII DXF exporter (`$ACADVER = AC1009`) and can be dropped straight into **Fusion 360, Vectric VCarve, Aspire, Rhino, or AutoCAD** to verify 1:1 scale (latest Workshop Pro exports now include **6 separated CAD layers**: `STOCK_OUTLINE`, `TRIM_BOUNDS`, `PARTS`, `CUT_LINES`, `LABELS`, and `EDGE_BANDING`):

| Benchmark File | Mode | Test Input & Settings | Verified Output in DXF |
| :--- | :--- | :--- | :--- |
| [`benchmarks/cam-12-3-8-banding-check.dxf`](./benchmarks/cam-12-3-8-banding-check.dxf) | **2D Sheet (`4×8 ft`)** | `96" × 48"` birch plywood, `1/8"` blade kerf, `1/16"` edge banding applied to two opposite edges of a `30 1/2" × 12 3/8"` (`12.375"`) Cabinet Side Gable | `$INSUNITS = 1` (Inches); `PARTS` rectangle measures **exact `30.5 × 12.25` inches (`12 1/4"` / `311.15 mm`)**; 0 overlaps |
| [`benchmarks/workbench-2x4-1d-layout.dxf`](./benchmarks/workbench-2x4-1d-layout.dxf) | **1D Linear (`2×4`)** | `96"` (`8 ft`) & `120"` (`10 ft`) studs, `1/8"` miter kerf, `1/2"` end trim, 16 workbench parts | `$INSUNITS = 1` (Inches); **confirms 1D linear layouts also export true 1:1 R12 DXF** |

### Importable CSV Templates
- [`examples/kitchen-base-cabinet-4x8.csv`](./examples/kitchen-base-cabinet-4x8.csv) — Paste directly into [Cabinet Cut List Calculator](https://cuttinglistoptimizer.com/cabinet-cut-list-calculator)
- [`examples/workbench-2x4-linear.csv`](./examples/workbench-2x4-linear.csv) — Paste directly into [1D Linear Cut Optimizer](https://cuttinglistoptimizer.com/linear-cut-optimizer)

---

## 3. Transparent 3-Tier Value Contract (USD)

- **Free Online (`$0` forever, zero sign-up)**: Unlimited 2D & 1D browser recalculations (zero daily run-count lockouts) with full interactive blueprints visible up to **`2` sheets** (`2D`) or **`6` linear bars** (`1D`), fractional inches (`12 3/8"`) & `mm`/`cm`, blade kerf, 4-side factory edge trim, grain lock, 4-side edge-banding net-cut deductions, shareable garage-phone URL, `1` local saved project, and free watermarked sample Shop PDF (incl. 3 real `3×5` part sticker labels).
- **7-Day Weekend Project Pass (`$6.99` USD one-time — zero auto-renewal)**: Unlocks all `3+` sheets & `7+` linear bars, watermark-free Color + B&W laser ink-saver Shop PDF, complete numbered step-by-step rip/crosscut table-saw sequence, all `3×5` peel-and-stick Part Sticker Labels, `5` local saved projects, and up to 5 device activations via License Key or purchase email restore.
- **Workshop Pro (`$12/month` or `$79/year` — save 45%)**: Everything in the Weekend Pass plus **true 1:1 6-layer R12 CNC DXF** (incl. `EDGE_BANDING` layer, 2D & 1D), standalone branded **Client Quotation PDF**, **13-column UTF-8 CSV BOM** (`Edge Banding T/B/L/R`), unlimited local saved projects, and self-serve billing portal.

---

## 4. Official Tools, Calculators & 2026 Benchmark

### Core 2D Sheet & 1D Linear Optimizers
- [CutPlan Studio Overview & ROI Calculator](https://cuttinglistoptimizer.com/)
- [Full-Screen 2D & 1D Optimizer Workspace](https://cuttinglistoptimizer.com/app)
- [4×8 Plywood Cut Optimizer (Fractional Inches & Numbered Cut Sequence)](https://cuttinglistoptimizer.com/plywood-cut-optimizer)
- [Kitchen Cabinet Cut List & Carcass Optimizer](https://cuttinglistoptimizer.com/cabinet-cut-list-calculator)
- [1D Linear & 2×4 Lumber Cut Optimizer](https://cuttinglistoptimizer.com/linear-cut-optimizer)
- [Metric (`1220×2440 mm`) Wood Cut Calculator](https://cuttinglistoptimizer.com/wood-cut-calculator)
- [Excel & CSV Cut List Template](https://cuttinglistoptimizer.com/excel-cut-list-template)
- [CutList Optimizer Alternative Comparison](https://cuttinglistoptimizer.com/cut-list-optimizer-alternative)
- [2026 Benchmark: Best Online Cut List Optimizers Tested (CutPlan Studio vs. CutList Optimizer, OptiCutter, Cutlistor & EZNESTING)](https://cuttinglistoptimizer.com/guides/best-cut-list-optimizers-2026)

### Specialized Woodworking & Framing Calculators (1-Click 2D / 1D Handoff)
- [Blum TANDEM & MOVENTO Drawer Box Calculator](https://cuttinglistoptimizer.com/drawer-box-calculator) — Automatic `-3/8"` (`5/8"` sides) & `-5/8"` (`1/2"` sides) undermount clearances (`11–16 mm` side rule) + `1/4"` dado bottoms → `60"×60"` Baltic Birch 2D nesting
- [Shaker Cabinet Door Cut List Calculator](https://cuttinglistoptimizer.com/cabinet-door-calculator) — Overlay/inset 5-piece stile, rail, tenon & center panel cut list + door pricing → 2D nesting
- [Rafter Length & Roof Framing Calculator](https://cuttinglistoptimizer.com/rafter-length-calculator) — Gable & lean-to shed roof pitch, half-ridge deduction, overhang tail, plumb & Birdsmouth `1/3` depth angles → 1D framing lumber optimizer
- [2×4 / 2×6 Stud Wall Framing Calculator](https://cuttinglistoptimizer.com/wall-framing-calculator) — Wall framing with doors & windows (kings, jacks, 2-ply headers, sills & cripples) → 1D lumber optimizer

### Machine-Readable Specs
- Live `llms.txt`: https://cuttinglistoptimizer.com/llms.txt
- Reusable AI Agent Contract: [`SKILL.md`](./SKILL.md)
