# RK Tools

Open-source forensic instrumentation for multimedia authentication practitioners.

RK Tools is a suite of analysis tools built specifically for the detection and authentication of AI-generated and synthetic media. Each tool fills a gap in the existing open-source forensic toolkit — producing methodology-documented, court-ready output rather than black-box confidence scores.

All tools are free, open-source (MIT licence), and available on GitHub.

---

## Tools

| Tool | Status | Purpose |
|---|---|---|
| [SyntheticTrace](synthetictrace.md) | In development | Multi-signal deepfake detection — DCT, FFT, and PRNU analysis in one pipeline |
| [ForensicELA](forensicela.md) | In development | Batch Error Level Analysis with configurable methodology and court-ready output |
| [VoiceForge-Detect](voiceforge-detect.md) | In development | Audio deepfake and voice cloning detection via spectral and formant analysis |
| [ContainerForensics](containerforensics.md) | In development | Binary-level MPEG-4 container structure analysis for provenance examination |
| [DeepArtifactDB](deepartifactdb.md) | In development | Open reference database of generative model artifact signatures |
| [SynthReportGen](synthreportgen.md) | In development | SWGDE-aligned forensic report section generator |

---

## Download All RK Tools

All tools are hosted on GitHub. Each tool page includes pip installation instructions and usage examples.

[github.com/ramikhashmel](https://github.com/ramikhashmel)

---

## Design Principles

**Transparency over scores.** Every tool produces documented findings with cited methodology — not a percentage confidence score. Scores are not cross-examinable. Documented findings are.

**Court-ready output.** Every tool output includes the tool name, version, parameters used, and analysis timestamp — the minimum fields required for forensic report documentation.

**Open methodology.** All detection methods are based on published peer-reviewed research, cited in every tool's output and documentation. No proprietary algorithms.
