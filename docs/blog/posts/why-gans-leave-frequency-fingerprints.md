# Why Generative Adversarial Networks Leave Fingerprints in the Frequency Domain — And How to Find Them

*May 2026 · Rami Khashmel*

---

!!! info "Coming soon"
    Full post in progress. Subscribe or check back shortly.

---

**Topics covered in this post:**

- GAN upsampling and why transposed convolution produces characteristic spectral peaks at regular spatial frequencies
- How FFT analysis surfaces these artifacts on real evidence samples
- Python implementation using NumPy and OpenCV with annotated output
- Which GAN architectures produce which spectral signatures
- How this signal is used in SyntheticTrace's frequency domain pipeline

**Key references:** Frank et al. (2020) — Leveraging Frequency Analysis for Deep Fake Image Recognition (ICML); Dzanic et al. (2020) — Fourier Spectrum Discrepancies in Deep Fake Video Forensics (NeurIPS)
