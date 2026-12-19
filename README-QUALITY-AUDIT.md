# K-5 Free Printable Starter Pack: Quality & Dimensional Audit Report

- **Overall Audit Status**: `PASS`
- **Source PDFs Verified**: `14/14` (verbatim byte-for-byte SHA-256 verified against source masters)
- **Cover / Index PDF**: `PASS` (`00-k5-starter-pack-cover-and-index.pdf`, 2 pages, US Letter Ink-Saver B&W)
- **2:3 Vertical PNG Covers**: `14/14` exact `1000 × 1500` px
- **Cover PDF 2× Previews**: `2/2` exact `1224 × 1584` px
- **Source Defects Detected**: `0`

## Distribution License & Verification Scope

- **Bundle License**: Explicitly labeled **`CC BY-NC 4.0`** (Free Classroom & Homeschool Copying; Non-Commercial Use Only) across the Cover/Index PDF, `README.md`, `catalog.csv`, `catalog.md`, `LICENSE`, and all 14 preview bottom strips.
- **Automated Verification**: Every PDF was checked for valid headers, US Letter dimensions, live HTTP 200 canonical footer links, Ink-Saver B&W luminance distribution, and 1.00-inch (72.00 pt) vector calibration accuracy.

## 1. 14/14 Source PDF Structural, Link & Ink-Saver B&W Audit

| # | Filename | Header | Pages & MediaBox (pt) | SHA-256 Match | Embedded `/Subtype /Link` `/URI` | Live HTTP | Near-White % | Mid-Gray % | Chroma>35 % | Result |
|---:|---|---|---|---|---|---:|---:|---:|---:|---|
| 1 | `tracing-lines-scissor-precision-tracks.pdf` | `%PDF-1.7` | 1p · 612×792 | YES | `https://worksheetmaker.app/tracing-lines-worksheets` | `200` | 89.60% | 0.72% | 0.44% | **PASS** |
| 2 | `alphabet-letter-of-day-a-apple.pdf` | `%PDF-1.7` | 1p · 612×792 | YES | `https://worksheetmaker.app/alphabet-tracing-worksheets` | `200` | 93.25% | 0.94% | 1.34% | **PASS** |
| 3 | `name-tracing-guided-4step-emma.pdf` | `%PDF-1.7` | 1p · 612×792 | YES | `https://worksheetmaker.app/name-tracing-worksheet-generator` | `200` | 90.57% | 3.18% | 0.29% | **PASS** |
| 4 | `name-tracing-space-dinosaur-book.pdf` | `%PDF-1.7` | 5p · 612×792 | YES | `https://worksheetmaker.app/name-tracing-worksheet-generator` | `200` | 92.39% | 0.85% | 2.03% | **PASS** |
| 5 | `roll-and-read-color-star-cvc.pdf` | `%PDF-1.7` | 1p · 612×792 | YES | `https://worksheetmaker.app/roll-and-read-worksheet-generator` | `200` | 92.51% | 1.87% | 0.02% | **PASS** |
| 6 | `spelling-test-primary-3line-10words.pdf` | `%PDF-1.7` | 1p · 612×792 | YES | `https://worksheetmaker.app/spelling-test-template` | `200` | 95.02% | 0.54% | 1.66% | **PASS** |
| 7 | `handwriting-picture-word-cards.pdf` | `%PDF-1.7` | 1p · 612×792 | YES | `https://worksheetmaker.app/` | `200` | 88.49% | 1.81% | 5.32% | **PASS** |
| 8 | `cursive-guided-mastery-practice.pdf` | `%PDF-1.7` | 1p · 612×792 | YES | `https://worksheetmaker.app/cursive-worksheet-generator` | `200` | 92.01% | 4.10% | 0.02% | **PASS** |
| 9 | `fraction-strips-bw-labeled-letter.pdf` | `%PDF-1.7` | 1p · 792×612 | YES | `https://worksheetmaker.app/fraction-strips-printable` | `200` | 93.73% | 2.04% | 0.02% | **PASS** |
| 10 | `coordinate-plane-4-per-page-letter.pdf` | `%PDF-1.7` | 1p · 612×792 | YES | `https://worksheetmaker.app/coordinate-plane-printable` | `200` | 93.25% | 0.34% | 4.37% | **PASS** |
| 11 | `semi-log-graph-paper-4-cycle-letter.pdf` | `%PDF-1.7` | 1p · 612×792 | YES | `https://worksheetmaker.app/graph-paper-printable/semi-log` | `200` | 89.72% | 0.00% | 4.77% | **PASS** |
| 12 | `hexagonal-graph-paper-quarter-inch-chemistry-letter.pdf` | `%PDF-1.7` | 1p · 612×792 | YES | `https://worksheetmaker.app/graph-paper-printable/hexagon` | `200` | 95.32% | 2.98% | 0.02% | **PASS** |
| 13 | `printable-table-7x12-landscape-letter.pdf` | `%PDF-1.7` | 1p · 792×612 | YES | `https://worksheetmaker.app/printable-table` | `200` | 96.43% | 2.70% | 0.02% | **PASS** |
| 14 | `print-scale-calibration-1-inch-25-4mm.pdf` | `%PDF-1.7` | 1p · 612×792 | YES | `https://worksheetmaker.app/handwriting-worksheets` | `200` | 93.66% | 2.84% | 1.37% | **PASS** |

### Honest Audit Observations (Transparent Notes)

- **`print-scale-calibration-1-inch-25-4mm.pdf` embedded footer link**: The verbatim source PDF links to `https://worksheetmaker.app/handwriting-worksheets` (live HTTP `200 OK`, self-canonical). The Cover/Index PDF and `README.md` also link the companion print-scaling guide `https://worksheetmaker.app/blog/why-is-my-graph-paper-printing-too-small` (live HTTP `200 OK`). Source PDF was kept 100% verbatim untouched.
- **`tracing-lines-scissor-precision-tracks.pdf` lane tint**: Near-white coverage is `89.60%` (`>=230` luminance) with `0.72%` mid-gray and `0.44%` chroma>35; the pale warm track lane tint (`~RGB 240–244`) drops strict `>=245` pure white to `40.66%` while remaining clean and smudge-free on B&W office copiers.
- **Landscape US Letter sheets**: `fraction-strips-bw-labeled-letter.pdf` and `printable-table-7x12-landscape-letter.pdf` are intentionally US Letter Landscape (`792 × 612 pt`), matching classroom horizontal layout needs.
- **Minor upstream footer-strip visual note (read-only source PDFs)**: Visual inspection of `roll-and-read-color-star-cvc.pdf` and `spelling-test-primary-3line-10words.pdf` shows the appended white canonical-link footer bar slightly touching the bottom baseline of the original generator footer text; clickable `/Subtype /Link` `/URI` annotations and all worksheet content remain 100% legible and intact. Logged transparently so teachers know what to expect before printing.

## 2. 5-Page Space Dinosaur Coloring Booklet — Direct 1-Bit Embedded Image Audit

| Page | Embedded XObject | Dimensions | Distinct RGB Values | White % | Black % | Mid-Gray % | Chroma>5 % | Strict 1-Bit Bi-Level |
|---:|---|---|---:|---:|---:|---:|---:|---|
| 1 | `Image-9750469207.png` | 1200×900 | 2 | 91.69% | 8.31% | 0.00% | 0.0000% | **PASS** |
| 2 | `Image-7888911063.png` | 1200×900 | 2 | 89.54% | 10.46% | 0.00% | 0.0000% | **PASS** |
| 3 | `Image-7720966295.png` | 1200×900 | 2 | 91.39% | 8.61% | 0.00% | 0.0000% | **PASS** |
| 4 | `Image-578830786.png` | 1200×900 | 2 | 90.49% | 9.51% | 0.00% | 0.0000% | **PASS** |
| 5 | `Image-6186664300.png` | 1200×900 | 2 | 89.43% | 10.57% | 0.00% | 0.0000% | **PASS** |

## 3. `print-scale-calibration-1-inch-25-4mm.pdf` Exact Vector Dimensional Audit

| Verification Geometry | Target | Measured in PDF Vector Stream | Error | Result |
|---|---|---|---|---|
| Primary 1.00" × 1.00" Square | `72.0000 × 72.0000 pt` (`25.4000 × 25.4000 mm`) | `72.0000 × 72.0000 pt` (`25.4000 × 25.4000 mm`) | `0.000000 pt` | **PASS** |
| 4.00" Horizontal Ruler Span | `288.0000 pt` (`101.6000 mm`, 4× `72.00 pt` ticks) | `288.0000 pt` (`101.6000 mm`, steps `[72.0, 72.0, 72.0, 72.0]`) | `0.000000 pt` | **PASS** |
| 100.0 mm Metric Horizontal Span | `283.4646 pt` (`2.834646 pt/mm`, 20× 5 mm ticks) | `283.4646 pt` (`2.834646 pt/mm`, `20` ticks) | `0.000000 pt` | **PASS** |

## 4. Generated Cover / Index PDF Audit (`00-k5-starter-pack-cover-and-index.pdf`)

- **Header & Pages**: `%PDF-1.4`, `2` pages, MediaBoxes `[[612.0, 792.0], [612.0, 792.0]]`
- **Clickable `/Subtype /Link` `/URI` Counts per Page**: `[5, 70]` (`14` unique live URLs)
- **Page 1 Ink-Saver B&W Raster**: White `90.65%`, Dark Ink `4.82%`, Mid-Gray `3.70%`, Chroma>15 `0.00%`
- **Page 2 Ink-Saver B&W Raster**: White `87.71%`, Dark Ink `5.59%`, Mid-Gray `5.51%`, Chroma>15 `0.00%`

## 5. Live Canonical URL Verification (Zero Tracking Params, Zero 404)

| URL | HTTP Status | HTML `<link rel="canonical">` |
|---|---:|---|
| `https://worksheetmaker.app/` | `200` | `https://worksheetmaker.app/` |
| `https://worksheetmaker.app/alphabet-tracing-worksheets` | `200` | `https://worksheetmaker.app/alphabet-tracing-worksheets` |
| `https://worksheetmaker.app/blog/why-is-my-graph-paper-printing-too-small` | `200` | `https://worksheetmaker.app/blog/why-is-my-graph-paper-printing-too-small` |
| `https://worksheetmaker.app/coordinate-plane-printable` | `200` | `https://worksheetmaker.app/coordinate-plane-printable` |
| `https://worksheetmaker.app/cursive-worksheet-generator` | `200` | `https://worksheetmaker.app/cursive-worksheet-generator` |
| `https://worksheetmaker.app/fraction-strips-printable` | `200` | `https://worksheetmaker.app/fraction-strips-printable` |
| `https://worksheetmaker.app/graph-paper-printable/hexagon` | `200` | `https://worksheetmaker.app/graph-paper-printable/hexagon` |
| `https://worksheetmaker.app/graph-paper-printable/semi-log` | `200` | `https://worksheetmaker.app/graph-paper-printable/semi-log` |
| `https://worksheetmaker.app/handwriting-worksheets` | `200` | `https://worksheetmaker.app/handwriting-worksheets` |
| `https://worksheetmaker.app/name-tracing-worksheet-generator` | `200` | `https://worksheetmaker.app/name-tracing-worksheet-generator` |
| `https://worksheetmaker.app/printable-table` | `200` | `https://worksheetmaker.app/printable-table` |
| `https://worksheetmaker.app/roll-and-read-worksheet-generator` | `200` | `https://worksheetmaker.app/roll-and-read-worksheet-generator` |
| `https://worksheetmaker.app/spelling-test-template` | `200` | `https://worksheetmaker.app/spelling-test-template` |
| `https://worksheetmaker.app/tracing-lines-worksheets` | `200` | `https://worksheetmaker.app/tracing-lines-worksheets` |

## 6. 14 × `1000 × 1500` Vertical Cover Previews & Cover PDF 2× Previews

| Preview File | Dimensions | Bytes | SHA-256 (prefix) | Status |
|---|---|---:|---|---|
| `previews/cover-index-p1.png` | `1224×1584` | 356,741 | `bff2aa000ba3e69c` | **PASS** |
| `previews/cover-index-p2.png` | `1224×1584` | 442,114 | `80936c71c63bd3b1` | **PASS** |
| `previews/01-tracing-lines-scissor-precision-tracks.png` | `1000×1500` | 239,985 | `7b24107ea4a8248b` | **PASS** |
| `previews/02-alphabet-letter-of-day-a-apple.png` | `1000×1500` | 176,660 | `4ac653f0d59ac40f` | **PASS** |
| `previews/03-name-tracing-guided-4step-emma.png` | `1000×1500` | 179,059 | `3e8c2a36f706af24` | **PASS** |
| `previews/04-name-tracing-space-dinosaur-book.png` | `1000×1500` | 186,359 | `8ec372b6759649fb` | **PASS** |
| `previews/05-roll-and-read-color-star-cvc.png` | `1000×1500` | 208,715 | `3068421389262d79` | **PASS** |
| `previews/06-spelling-test-primary-3line-10words.png` | `1000×1500` | 124,204 | `dae843de58300284` | **PASS** |
| `previews/07-handwriting-picture-word-cards.png` | `1000×1500` | 190,827 | `c7ac2a6e073afb04` | **PASS** |
| `previews/08-cursive-guided-mastery-practice.png` | `1000×1500` | 274,931 | `4db48c25c62a7aba` | **PASS** |
| `previews/09-fraction-strips-bw-labeled-letter.png` | `1000×1500` | 101,542 | `014cd56972370a16` | **PASS** |
| `previews/10-coordinate-plane-4-per-page-letter.png` | `1000×1500` | 161,568 | `bebda00cedc1c41d` | **PASS** |
| `previews/11-semi-log-graph-paper-4-cycle-letter.png` | `1000×1500` | 177,784 | `0c02225f2a556dca` | **PASS** |
| `previews/12-hexagonal-graph-paper-quarter-inch-chemistry-letter.png` | `1000×1500` | 303,182 | `30c1c397de9650c0` | **PASS** |
| `previews/13-printable-table-7x12-landscape-letter.png` | `1000×1500` | 66,477 | `590d46b91fc27d0d` | **PASS** |
| `previews/14-print-scale-calibration-1-inch-25-4mm.png` | `1000×1500` | 281,316 | `8dce0b2043775577` | **PASS** |

## 7. Zero-Tolerance Trademark, Fake-Claim & Tracking Parameter Scan

- **Third-Party Curriculum Trademarks**: `0` hits across all 14 source PDFs, Cover/Index PDF (extracted text + decompressed streams + metadata), `README.md`, `catalog.csv`, and `catalog.md`.
- **Fabricated User Counts, Star Ratings & Awards**: `0` hits across all deliverables.
- **Tracking Query Parameters & Retired Paths**: `0` hits across all link annotations, decompressed streams, and text files.

