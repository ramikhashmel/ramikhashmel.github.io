# DeepArtifactDB

**Open reference database of generative model artifact signatures with forensic annotation.**

[GitHub Repository](https://github.com/ramikhashmel/DeepArtifactDB){ .md-button }

---

## The Problem

No publicly maintained, forensically annotated reference database of AI-generated media artifact signatures exists. Academic papers describe artifacts in isolation. DeepArtifactDB consolidates them in a structured, version-controlled, citable format — designed to be cited in court reports as a reference standard.

## What It Contains

Each entry documents one artifact signature from one generation method:

| Field | Content |
|---|---|
| Generation Method | Model architecture and version |
| Artifact Description | Precise technical description |
| Tool Output Examples | Annotated RK Tools outputs demonstrating the artifact |
| Academic Basis | Peer-reviewed citations |
| Forensic Interpretation | Evidentiary context |
| Limitations | Known false positives and adversarial countermeasures |

## Installation

```bash
pip install git+https://github.com/ramikhashmel/DeepArtifactDB.git
```

Or clone for offline use:

```bash
git clone https://github.com/ramikhashmel/DeepArtifactDB.git
```

## Usage

```bash
# Search by generation method
deepartifactdb --search "StableDiffusion"

# Export an entry for report citation
deepartifactdb --export "facswap-boundary-warp" --format markdown
```

## Citing in Forensic Reports

```
Khashmel, R. (2026). DeepArtifactDB: Generative Model Artifact Reference Database.
Entry: [entry-id], Version [version]. Retrieved [date].
https://github.com/ramikhashmel/DeepArtifactDB
```
