# ramikhashmel.github.io

Personal site for **Rami Khashmel** — Forensic Video Examiner specialising in AI-generated and synthetic media authentication.

Built with [Zensical](https://github.com/cssnr/zensical) (Material theme), deployed via GitHub Actions to GitHub Pages.

## Contents

- **RK Tools** — Six open-source forensic CLIs for synthetic media detection  
  (SyntheticTrace, ForensicELA, VoiceForge-Detect, ContainerForensics, DeepArtifactDB, SynthReportGen)
- **Blog** — Technical posts on deepfake detection methodology

## Local development

```bash
# Activate venv and serve with live-reload
source .venv/bin/activate   # Windows: .venv\Scripts\activate
zensical serve -a localhost:8001
```

## Deploy

Push to `main` — GitHub Actions builds and publishes via `cssnr/zensical-action@v1`.
