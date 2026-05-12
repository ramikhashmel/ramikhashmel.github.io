# ContainerForensics

**MPEG-4 and video container structure analyser for forensic provenance examination.**

[GitHub Repository](https://github.com/ramikhashmel/ContainerForensics){ .md-button }

---

## The Problem

FFmpeg surfaces container metadata as raw terminal output that cannot go into a court report. No tool renders the MPEG-4 atom hierarchy as a forensically interpretable structure map and flags anomalies with documented evidentiary significance.

## What It Produces

- Visual container structure map (SVG/PNG)
- Anomaly flag report with forensic interpretation per finding
- Metadata cross-validation table
- Device-class signature comparison output

## Installation

```bash
pip install git+https://github.com/ramikhashmel/ContainerForensics.git
```

## Usage

```bash
# Analyse a video file
containerforensics --input evidence.mp4 --output report/

# Run specific analysis
containerforensics --input evidence.mp4 --output report/ --analysis atoms
containerforensics --input evidence.mp4 --output report/ --analysis editlist
```

!!! note
    Container structure analysis is typically the first analytical step on any video evidence file. It establishes provenance before content-level analysis begins.
