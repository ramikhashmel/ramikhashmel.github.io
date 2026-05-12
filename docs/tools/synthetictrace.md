# SyntheticTrace

**Multi-signal deepfake detection toolkit for forensic examiners.**

[GitHub Repository](https://github.com/ramikhashmel/SyntheticTrace){ .md-button }
[Companion Post](../blog/posts/why-gans-leave-frequency-fingerprints.md){ .md-button .md-button--secondary }

---

## The Problem

Forensic examiners authenticating suspected AI-generated media have no open-source tool that runs multiple independent detection signals in a single pipeline and produces annotated, court-ready output with cited methodology. SyntheticTrace fills that gap.

## What It Produces

- Annotated per-frame analysis report (HTML)
- DCT coefficient visualisations
- Frequency domain FFT spectrum plots
- PRNU noise residual heatmaps
- Methodology appendix with embedded research citations
- JSON output for downstream processing

## Installation

```bash
pip install git+https://github.com/ramikhashmel/SyntheticTrace.git
```

## Usage

```bash
# Analyse a video file
synthetictrace --input evidence.mp4 --output report/

# Analyse a directory of images
synthetictrace --input images/ --output report/ --mode images

# Run a specific pipeline
synthetictrace --input evidence.mp4 --output report/ --pipeline dct
```

## Pipelines

| Pipeline | Detects |
|---|---|
| DCT Coefficient Analysis | Quantisation artifacts inconsistent with authentic single-generation capture |
| Frequency Domain (FFT) | Spectral peaks characteristic of GAN upsampling architectures |
| PRNU Noise Residual | Disruption of camera sensor noise fingerprint at manipulation boundaries |

!!! note
    SyntheticTrace produces documented findings for examiner interpretation. It does not produce a verdict.
