# SynthReportGen

**SWGDE-aligned forensic report section generator for synthetic media authentication findings.**

[GitHub Repository](https://github.com/ramikhashmel/SynthReportGen){ .md-button }

---

## The Problem

Every examiner writes the same methodology sections, tool documentation paragraphs, and limitation statements from scratch on every case. SynthReportGen takes structured tool outputs and generates draft SWGDE-aligned report sections — eliminating the blank-page problem while keeping all professional judgment with the examiner.

## What It Produces

- Draft methodology section in SWGDE-aligned language
- Tool documentation table (auto-populated with versions and parameters)
- Findings section with per-signal summary and exhibit references
- SWGDE-compliant limitations statement
- Expert opinion paragraph template with annotation prompts
- Full DOCX output for examiner review and sign-off

## Installation

```bash
pip install git+https://github.com/ramikhashmel/SynthReportGen.git
```

## Usage

```bash
# Generate from a single tool output
synthreportgen --input findings.json --output report_draft.docx

# Generate from multiple tool outputs
synthreportgen --input synthetictrace.json forensicela.json containerforensics.json --output report_draft.docx

# Generate a specific section
synthreportgen --input findings.json --section methodology --output methodology_draft.docx
```

!!! warning
    All generated sections are marked `[DRAFT — EXAMINER REVIEW REQUIRED]`. SynthReportGen does not write the expert opinion. The examiner completes, reviews, and signs every report.
