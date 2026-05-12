# ForensicELA

**Batch Error Level Analysis processor with configurable methodology and court-ready forensic output.**

[GitHub Repository](https://github.com/ramikhashmel/ForensicELA){ .md-button }

---

## The Problem

Current ELA practice requires manual browser-based uploads, one image at a time, at a single compression level. Screenshots are not forensic exhibits. ForensicELA processes batches automatically across multiple compression levels and produces numbered forensic exhibits.

## What It Produces

- Numbered forensic exhibit images with embedded methodology
- Batch summary report with anomaly rankings
- Threshold flag log with pixel coordinates
- All outputs carry tool name, version, parameters, and case reference field

## Installation

```bash
pip install git+https://github.com/ramikhashmel/ForensicELA.git
```

## Usage

```bash
# Analyse a single image
forensicela --input evidence.jpg --output report/

# Analyse a directory
forensicela --input images/ --output report/

# Configure compression levels and threshold
forensicela --input evidence.jpg --output report/ --levels 75,85,95 --threshold 0.15
```

!!! note
    ForensicELA is a screening signal. Findings should be interpreted alongside other analytical pipelines.
