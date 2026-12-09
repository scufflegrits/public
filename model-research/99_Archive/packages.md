# Packages for this research run

Nothing was installed by this run. The tools below were found already
installed on 2026-10-30 (after the first pass), checked as described, and
used in the follow-up pass. Capability guide:
`~/projects/guides/research/research-tools-r1.0.2.md` (r1.0.2 re-read during
this review; includes agent browser/search/webpage access guidance).

## Inventory and checks (2026-10-30)

| Tool | Path / environment | Version | Check | Status | Used for |
| --- | --- | --- | --- | --- | --- |
| Playwright (Python) | `~/.venv` | 1.64.0 | Launched bundled Chromium (`~/.cache/ms-playwright/chromium-1248`) headless against cisco.com and tmgmatrix.cisco.com | Usable | Reading the DNA routing matrix tick images from page code; retrieving PDFs that `curl` got 403 for, at the user's direction; driving the TMG app to find the ISR4431 device id |
| Poppler (`pdfinfo`, `pdftotext`, `pdftoppm`) | `/usr/bin` | 25.03.0 | Text extraction and page rendering of saved PDFs | Usable | Checking every saved PDF; rendering ISR 4000 data sheet Table 5 pages as images |
| `curl`, `jq` | `/usr/bin` | system | TMG public API calls | Usable | ISR4431 optics search and PDF export |
| Tesseract | `/usr/bin/tesseract` | 5.5.0 (eng, osd) | `--list-langs` | Present, unverified | Not needed: every saved PDF has a text layer |
| OCRmyPDF | `/usr/bin/ocrmypdf` | 16.7.0 | none | Present, unverified | Not needed |
| MarkItDown | `~/.local/bin/markitdown` (pipx) | 0.1.9 | CLI help and local EOL15950 conversion | Usable, table-layout limitation | Sample lifecycle table fragmented; not selected for companions |
| Docling | `~/.local/bin/docling` (pipx) | 2.145.0 | CLI help and local EOL15950 conversion with `convert --pipeline native --to md --image-export-mode placeholder --parser-threads 2` | Usable, native pipeline | Model-free extraction works; parser order has no semantic table or heading reconstruction. Model-based pipelines not verified; no model assets downloaded |
| Trafilatura | `~/.local/bin` (pipx) | 2.3.1 (previous inventory) | none | Present, unverified | Not needed for local PDFs |
| `mdformat` + `mdformat-gfm` | `~/.venv/bin/mdformat` | 1.0.0 / 1.0.0 | Formatted PDF companions and changed records; checked existing research files | Usable | Formatting |
| `mdformat-frontmatter` | `~/.venv` | 2.2.0 | Reported by mdformat; scratch YAML frontmatter preserved through formatting | Usable | Newly available since the original inventory; no project file uses YAML frontmatter |

## Limits that remain

- Cisco login-gated tools (Software Checker, Software Download, Commerce
  pricing) can't be reached by any of these tools without the user's Cisco
  account.
- Cisco has removed the legacy GE SFP compatibility page (HTTP 404 in both
  `curl` and the headless browser).

## PDF companion conversion follow-up

The initial companion conversion checked 26 existing PDFs. The completed
project now has **27 PDFs** and **27** companions named `<original>.pdf.md`,
covering **1,375 PDF pages**. The added Common Policy Integration Guide was
saved with the management-platform research and also converted. Existing PDF
originals were reused; no packages or model assets were installed.

Selected workflow: `/usr/bin/pdfinfo` checks readability and page count, then
`/usr/bin/pdftotext -layout -enc UTF-8 <pdf> -` extracts the text. Each PDF
page is saved under a numbered Markdown heading in a `text` fence that keeps
column spacing. These are explicitly labeled plain-text extractions wrapped
in Markdown, not semantic table conversions. Companions retain PDF links,
source-register links (with official URLs, source access dates and document
revision records), SHA-256, conversion date, tool version, command, language,
and limitations. All pages were counted; blank extracted pages are listed.

MarkItDown was tested first on EOL15950 and fragmented the lifecycle and PID
tables into misleading partial Markdown tables. Docling's native pipeline
converted the same PDF successfully without model downloads, but its parser
order does not reconstruct tables. Its local implementation explicitly
performs no layout, OCR or table model inference. Default Docling/Hugging Face
model caches were absent in the checked scope; model-based pipelines were not
initialized. Poppler's aligned text was therefore used for all companions.

Poppler emitted only `Invalid Font Weight` diagnostics for the Catalyst 8300
data sheet, secure-router license feature matrix, and DNA routing matrix;
these diagnostics are recorded in their companion headers. No extraction
failed. Eight pages had no text (six in the secure-router hardware guide and
two in the SLP guide); rendered samples were blank. Image-only content is not
OCR-transcribed. In particular, the DNA matrix companion links the existing
separate browser-derived tier transcription rather than inventing tick values.

Validation: all 27 companion names and source-register links were checked;
all 26 pre-existing PDF hashes match the conversion manifest, and the added
common-policy guide SHA-256 is recorded in its source entry and companion.
All 1,375 page headings and fenced page texts were compared with fresh
`pdftotext` output after formatting. mdformat and internal/cross-file link
checks cover changed records and all companions. The continuation also used
the approved public Playwright browser for controller compatibility searches;
filtered text/JSON captures are retained under `reference/`.
