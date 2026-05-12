# VoiceForge-Detect

**Audio deepfake and voice cloning detection toolkit for forensic audio analysis.**

[GitHub Repository](https://github.com/ramikhashmel/VoiceForge-Detect){ .md-button }

---

## The Problem

No open-source tool analyses audio evidence for multiple deepfake indicators in a single pipeline and produces annotated forensic exhibits. Academic prototypes require complex ML setup. Commercial tools produce one score with no methodology.

## What It Produces

- Annotated waveform exhibits per analysis pipeline
- Splice-point flag log with millisecond-precision timestamps
- Codec metadata inconsistency report
- HTML summary formatted for court use

## Installation

```bash
pip install git+https://github.com/ramikhashmel/VoiceForge-Detect.git
```

## Usage

```bash
# Analyse an audio file
voiceforge --input evidence.wav --output report/

# Extract and analyse audio from video
voiceforge --input evidence.mp4 --output report/ --mode video
```

## Pipelines

| Pipeline | Detects |
|---|---|
| Spectral Flux Analysis | Discontinuities at splice points |
| Formant Trajectory Analysis | Unnatural vocal tract transitions indicating voice cloning |
| Codec Fingerprinting | Re-encoding signatures inconsistent with stated provenance |
| Noise Consistency Analysis | Background noise anomalies indicating manipulation |

!!! note
    VoiceForge-Detect produces documented findings for examiner interpretation. It does not produce a verdict.
