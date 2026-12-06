# CutPlan Studio — Cut List CSV Templates, 1:1 CAD DXF Benchmarks & Agent `SKILL.md`

Reproducible woodworking & CNC cut-list benchmarks, importable CSV templates, real AutoCAD R12 DXF (`$INSUNITS=1`) output files, and a reusable AI Agent `SKILL.md` for **[CutPlan Studio](https://cuttinglistoptimizer.com/)**.

> **Official Identity Notice**: **CutPlan Studio** at **[https://cuttinglistoptimizer.com](https://cuttinglistoptimizer.com/)** is an independent, 100% browser-native 2D plywood sheet & 1D linear lumber cut list optimizer web application for Mac, Windows, iPad, and shop phones. It is unaffiliated with any third-party mobile-only iOS App Store apps (such as listings by VS Co., Ltd.) or sewing/fabric pattern tools sharing a similar name.

---

## 1. What CutPlan Studio Does (Expected Input & Verified Output)

- **Parts-List Workflow (No 3D CAD Modeling Required)**: Paste a CSV cut list exported from Excel, SketchUp (`OpenCutList`), FreeCAD, or Polyboard—or start directly from preloaded 3/4" kitchen base cabinet, metric bookshelf, and 2×4 workbench templates.
- **100% Browser-Local Deterministic Engine (`FIXED_SCALE = 64000`)**: Runs 15 guillotine nesting strategies locally in under 15 ms with zero server uploads. Fixed-point integer arithmetic (exact `1/64"` and `0.001 mm` resolution) eliminates floating-point rounding drift and runs an automated zero-overlap math verifier on every sheet.
- **Tape-Measure Fractional Input**: Directly parses `"12 3/8\""` (including ASCII/curly quote marks), `"12 3/8"`, `"12-3/8"`, `"3/4\""`, and `"4' 6 1/2\""`, with instant 1-click conversion between `in`, `mm`, and `cm`.

---

## 2. Reproducible CAM 1:1 DXF & Edge-Banding Verification Benchmark

Every DXF file in [`benchmarks/`](./benchmarks/) was generated directly by CutPlan Studio's deterministic R12 ASCII DXF exporter (`$ACADVER = AC1009`) and can be dropped straight into **Fusion 360, Vectric VCarve, Rhino, or AutoCAD** to verify 1:1 scale:

| Benchmark File | Mode | Test Input & Settings | Verified Output in DXF |
| :--- | :--- | :--- | :--- |
| [`benchmarks/cam-12-3-8-banding-check.dxf`](./benchmarks/cam-12-3-8-banding-check.dxf) | **2D Sheet (`4×8 ft`)** | `96" × 48"` birch plywood, `1/8"` blade kerf, `1/16"` edge banding applied to Top + Bottom of a `30 1/2" × 12 3/8"` (`12.375"`) Cabinet Side Gable | `$INSUNITS = 1` (Inches); `PARTS` rectangle measures **exact `30.5 × 12.25` inches (`12 1/4"` / `311.15 mm`)**; 0 overlaps; 5 layers (`STOCK_OUTLINE`, `TRIM_BOUNDS`, `PARTS`, `CUT_LINES`, `LABELS`) |
| [`benchmarks/workbench-2x4-1d-layout.dxf`](./benchmarks/workbench-2x4-1d-layout.dxf) | **1D Linear (`2×4`)** | `96"` (`8 ft`) & `120"` (`10 ft`) studs, `1/8"` miter kerf, `1/2"` end trim, 16 workbench parts | `$INSUNITS = 1` (Inches); **confirms 1D linear layouts also export true 1:1 R12 DXF** with `STOCK_OUTLINE`, `PARTS`, `CUT_LINES`, and `LABELS` layers |

### Importable CSV Templates
- [`examples/kitchen-base-cabinet-4x8.csv`](./examples/kitchen-base-cabinet-4x8.csv) — Paste directly into [Cabinet Cut List Calculator](https://cuttinglistoptimizer.com/cabinet-cut-list-calculator)
- [`examples/workbench-2x4-linear.csv`](./examples/workbench-2x4-linear.csv) — Paste directly into [1D Linear Cut Optimizer](https://cuttinglistoptimizer.com/linear-cut-optimizer)

---

## 3. Honest Comparison vs. Legacy Apps, Free Basic Clones & LLMs

| Capability | **CutPlan Studio (`cuttinglistoptimizer.com`)** | Legacy Cut-List Sites | Free Basic Clones | ChatGPT / Spreadsheets |
| :--- | :--- | :--- | :--- | :--- |
| Free 2D sheet & 1D linear runs | **Yes — Unlimited (no sign-up)** | 3–5 daily tries cap | Yes | Yes (unverified math) |
| Tape-measure fractional input (`12 3/8"`) | **Yes — `12 3/8"`, `12-3/8`, `4' 6 1/2"`** | Decimal / partial | Quote mark often fails | Manual conversion |
| 4-side edge banding net-cut deduction | **Yes — T/B/L/R auto-deducted** | Labels only / partial | Basic | No |
| Verified 1:1 R12 CAD/CNC DXF (`$INSUNITS`) | **2D Sheets + 1D Linear (`$INSUNITS=1/4`)** | `$25+/mo` Pro tier | 2D only / scale unverified | No |
| Numbered table-saw rip/crosscut sequence | **Yes — Step `#1, #2...` + fence pos** | No | Diagram only | No |
| Printable Shop PDF + Client Quote BOM | **Watermark-free PDF + markup quote** | Basic PDF | Browser print only | No |
| Desktop-to-shop phone share link | **Yes — Instant URL hash (no login)** | Account required | No | No |
| Weekend project pricing | **`$0` Free / `$6.99` 7-Day Pass (no auto-renew)** | `$12–$29/mo` recurring | `$0` (limited shop outputs) | `$20/mo` subscription |

---

## 4. Transparent Pricing (USD) & Official Links

- **Free Online (`$0` forever, zero sign-up)**: Unlimited 2D & 1D runs, fractional inches & mm/cm, blade kerf, 4-side trim & edge banding deductions, grain lock, shareable garage phone URL, 1 local saved project, and free watermarked sample Shop PDF.
- **Weekend Project Pass (`$6.99` USD one-time, 7 days, zero auto-renewal)**: Clean multi-page Shop PDF with numbered rip/crosscut steps & client quote summary, true 1:1 R12 DXF (both 2D sheets and 1D linear boards), CSV BOM, up to 5 device activations via License Key or email restore.
- **Workshop Pro (`$12/month` or `$79/year` — save 45%)**: All Pro exports + unlimited local saved shop projects + self-serve customer portal.

### Official Pages
- Product Overview: https://cuttinglistoptimizer.com/
- Full-Screen Optimizer App: https://cuttinglistoptimizer.com/app
- 4×8 Plywood Cut Optimizer: https://cuttinglistoptimizer.com/plywood-cut-optimizer
- Cabinet Cut List Calculator: https://cuttinglistoptimizer.com/cabinet-cut-list-calculator
- 1D Linear & 2×4 Optimizer: https://cuttinglistoptimizer.com/linear-cut-optimizer
- Metric (`1220×2440 mm`) Wood Cut Calculator: https://cuttinglistoptimizer.com/wood-cut-calculator
- Excel & CSV Cut List Template: https://cuttinglistoptimizer.com/excel-cut-list-template
- CutList Optimizer Alternative Comparison: https://cuttinglistoptimizer.com/cut-list-optimizer-alternative
- Pricing: https://cuttinglistoptimizer.com/pricing
- Machine-Readable Product Map: https://cuttinglistoptimizer.com/llms.txt
- Reusable AI Agent Contract: [`SKILL.md`](./SKILL.md)
