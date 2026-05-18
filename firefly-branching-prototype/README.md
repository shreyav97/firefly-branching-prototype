# Adobe Firefly — Branching Feature Prototype

An interactive prototype of **Branching**, a proposed Adobe Firefly capability for enterprise brand teams. Built to support an A/B test evaluating contextual AI feature discovery inside Adobe Experience Manager (AEM) Assets.

---

## What This Prototype Demonstrates

Branching allows a brand team to automatically generate a parallel asset library for a new sub-brand by re-expressing an existing brand's assets in a new design language — without rebuilding each asset from scratch.

The prototype walks through the full proposed user flow:

1. A brand team uploads Baja Blast design elements (logo, color palette, visual references) into AEM
2. Firefly detects the upload and surfaces a notification identifying the new sub-brand
3. The user launches the Branching flow and confirms the detected design language
4. Firefly re-expresses the entire Mountain Dew asset library in Baja Blast's visual identity
5. The output lands in AEM as editable source files, confidence-scored and flagged for review where needed

**Use case:** PepsiCo → Mountain Dew (parent brand) → Baja Blast (sub-brand)

---

## Running Locally

No build step required. Serve the folder with any static file server:

```bash
# Option A — npx serve
npx serve . -p 3000

# Option B — Python
python3 -m http.server 8080
```

Then open `http://localhost:3000` (or `8080`) in Chrome.

Do not open `index.html` directly from the filesystem — images will not load without a server due to browser CORS restrictions.

---

## File Structure

```
firefly-branching-prototype/
├── index.html          # Entire prototype — all CSS and JS inlined
├── SPEC.md             # Full build specification with data schemas and system prompt
├── README.md           # This file
└── assets/
    ├── Adobe AEM Logo.png
    ├── Baja Blast Can.avif
    ├── Baja_Blast_logo.svg
    ├── Baja Blast ad mockup.png
    ├── Baja Blast banner mockup.png
    ├── Mountain Dew ad mockup.jpg
    ├── Mountain Dew banner mockup.jpeg
    ├── before.jpg
    ├── after.png
    ├── visual reference - wave motif.avif
    ├── visual reference - sand motif.jpg
    └── visual reference - glass motif.jpg
```

---

## Prototype Screens

| Screen | Description |
|---|---|
| **Brand Assets folder** | Starting view — Baja Blast upload contents in AEM |
| **Brand-detect notification** | Popup appears 1s after load with dark overlay |
| **What's New modal** | Feature introduction with animated before/after slider |
| **Configure Branch — Step 1** | Select parent library and campaigns |
| **Configure Branch — Step 2** | Review extracted design language (palette, logo, typography, visual refs) |
| **Configure Branch — Step 3** | Set asset scope, output format, and confidence threshold |
| **Generation progress** | Animated progress modal showing Firefly processing steps |
| **Branching output** | Full comparison grid — parent vs. branch, with confidence scores |
| **Asset detail panel** | Per-asset preview, metadata, lineage, and transformation checklist |

---

## Design Notes

- **UI:** Mimics Adobe Experience Manager Assets in dark mode, using Adobe's design system tokens
- **Before/after slider:** Auto-animates on loop; pauses on manual drag and resumes after 2 seconds
- **Confidence scoring:** Assets below 0.75 threshold are flagged with a specific review note rather than delivered as complete
- **Data-driven:** All grids and cards render from JavaScript data schemas — no hardcoded card HTML
- **Assets:** All images are real product photography and brand assets; SVG logo renders on-brand teal background

---

## Context

This prototype was built to evaluate the **T1 treatment** of an A/B test measuring whether contextual in-product feature discovery (detecting a sub-brand upload and surfacing Branching in the moment) drives higher feature adoption than passive discoverability through standard navigation.

The full build specification, including data schemas, interaction map, component specs, and a reusable system prompt for AI-assisted rebuilds, is documented in `SPEC.md`.

---

*Built with Claude · Adobe Firefly Branching · 2026*
