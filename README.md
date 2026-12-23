# Keyao Zhang (张柯尧)

**ML Systems · LLM Infrastructure · Pure-Integer & Bit-Plane Computing**  
Zhejiang University (ZJU), Hangzhou, China · Email: `zhangkeyao@zju.edu.cn`

---

## Featured Research

### **INT4 Is All You Need: A Unified Theory of Computing**
- **Code & Benchmarks (Open Source):** https://github.com/z2512690268/allint4_kit
- **Interactive Live Demo:** https://z2512690268.github.io/allint4-live-demo/
- **Paper (arXiv):** https://arxiv.org/abs/2612.34098
- **Archival Companion Monograph (Zenodo):** https://doi.org/10.5281/zenodo.25429718

> **Latest Release (Dec 23, 2026 — Full Open-Source Approved):**  
> `allint4_kit` and the live interactive demo are **fully open-sourced**, now including our complete **6-model × 14,042-question full MMLU** intelligence-retention & continuous mixed-slice (`T1→T2`) blind test (**674,016 evaluations**, 6/6 models $R^2_{\log} = 0.9971\text{--}0.9997$) and **full 1,319-question GSM8K** paired generative benchmarks under `data/archive/14_mmlu_14042_intelligence_lossless/` and `data/archive/15_mmlu_bstar_pareto_and_gsm8k/`.

---

## Research Interests
- **Pure-Integer & Radix-16 Bit-Plane Arithmetic:** Composable low-bit representations, exact integer accumulation (`Q32 int64`), and zero-drift deterministic LLM inference across TP / batch configurations.
- **Numerical Loss vs. Intelligence Loss:** First-principles margin-density flip laws, critical precision phase boundaries $b^*(M, \epsilon)$, and strict decoupling of representation error vs. floating-point computation drift.
- **Zero-Float Training & Cross-Domain Bit-Plane Systems:** Sub-byte / `OrthFisherE8M0` optimizer compression, Verilog RTL / DMA co-design, and deterministic post-IEEE-754 scientific computing.

---

## Contact & Collaboration
- Academic / technical discussion, falsification tests, and collaboration inquiries: **`zhangkeyao@zju.edu.cn`**
