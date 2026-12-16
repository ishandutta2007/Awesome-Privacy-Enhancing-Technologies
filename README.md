# Awesome-Privacy-Enhancing-Technologies

![Awesome Privacy-Enhancing Technologies Banner](assets/banner.svg)

<div align="center">

<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
<a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
<img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Privacy-Enhancing-Technologies?style=flat-square&color=yellow&logo=github" alt="Stars" />
<img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Privacy-Enhancing-Technologies?style=flat-square&color=blue&logo=github" alt="Forks" />
<img src="https://img.shields.io/github/issues/ishandutta2007/Awesome-Privacy-Enhancing-Technologies?style=flat-square&color=red&logo=github" alt="Issues" />
<img src="https://img.shields.io/github/last-commit/ishandutta2007/Awesome-Privacy-Enhancing-Technologies?style=flat-square&color=green&logo=github" alt="Last Commit" />
<img src="https://img.shields.io/badge/License-MIT-blue?style=flat-square" alt="License" />
<a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow&style=flat-square" /></a>

</div>

## 🎯 Top Privacy-Enhancing Technologies (PETs) Ecosystem

### 📋 Curated List of SaaS Products & Open-Source GitHub Projects

*Focused on **Homomorphic Encryption**, **Differential Privacy**, **Secure Multi-Party Computation** & **Synthetic Data***  

**Last updated: March 2026**

---

## 📊 Sector Overview & Market Dynamics

The **Privacy-Enhancing Technologies (PETs)** market is estimated at **$2.8B in 2024**, projected to reach **$15.6B by 2030** (CAGR ~33%). The sector is **moderately concentrated** — dominated by a few well-funded platforms (Palantir, Skyflow, Immuta, Duality) in enterprise/government segments, while the open-source layer (SEAL, OpenFHE, Google DP, OpenDP) provides a **fragmented but interoperable** foundation. No single "winner-take-all" dynamic exists yet; adoption is driven by regulatory pressure (GDPR, CCPA, HIPAA) and the rise of confidential computing/TEEs.

---

## 📑 Table of Contents

- [🏢 SaaS/Hosted Platforms](#saas-hosted-platforms)
- [🌟 Open-Source GitHub Projects](#open-source-github-projects)
- [🤝 How to Contribute](#how-to-contribute)
- [⚠️ Disclaimer](#disclaimer)
- [⭐ Star History](#star-history)
- [💖 Support](#support)

---

## 🏢 SaaS/Hosted Platforms

*Sorted by company valuation/revenue (descending). Pricing reflects starting tier for commercial plans. Free tier/trial limits are specific to each vendor's public offerings.*

| # | Product | Category | Pricing (Starting Tier) | Free Tier / Trial | Company Size (Valuation/Revenue) | Description |
|---|---------|----------|------------------------|-------------------|----------------------------------|-------------|
| 1 | **[Palantir PETs](https://www.palantir.com/)** | MPC + Governance | Custom enterprise (typically **$100K–$500K+/yr**) | No free tier; PoC engagements only | **~$50B market cap** / **~$2.5B ARR** (public) | PETs integrated into Palantir Foundry for secure multi-party computation and privacy-preserving analytics. Enables collaboration across datasets without exposing raw records, tied to Palantir's ontology and governance layer. |
| 2 | **[Skyflow](https://www.skyflow.com/)** | Data Privacy Vault | **$500/mo** (Growth plan, up to 1M API calls) | **14-day free trial** (full features, 100K API calls) | **~$1.1B valuation** / **~$20M ARR** (Series B, 2023) | Data privacy vault for PII and sensitive data; tokenizes and encrypts records so applications can operate on protected data without seeing plaintext. |
| 3 | **[Immuta](https://www.immuta.com/)** | Data Governance + DP | **$3,000/mo** (Standard, up to 50 users) | **14-day free trial** (full platform access) | **~$1B+ valuation** / **~$100M ARR** (Series E, 2022) | Data governance platform with policy enforcement, sensitive data detection, and privacy-preserving query controls; positioned for analytics on regulated data. |
| 4 | **[Privacera](https://privacera.com/)** | Data Access Governance | **$2,000/mo** (Cloud, up to 100 users) | **30-day free trial** (full features) | **~$500M+ valuation** / **~$50M ARR** (Series C, 2022) | Data access governance platform with fine-grained access control, sensitive data discovery, and dynamic masking; supports PET-adjacent workflows like differential privacy and tokenization. |
| 5 | **[Decentriq](https://www.decentriq.com/)** | Confidential Clean Rooms | **$2,500/mo** (Professional, 5 clean rooms) | **14-day free trial** (2 clean rooms, limited compute) | **~$200M+ valuation** / **~$10M ARR** (Series B, 2023) | Confidential computing-based clean rooms with hardware TEEs; data encrypted during processing, operator cannot access raw inputs. |
| 6 | **[Duality Technologies](https://dualitytech.com/)** | Homomorphic Encryption | **$5,000/mo** (Team, 5 users, 100 compute hrs) | **30-day free trial** (full features, 50 compute hrs) | **~$200M+ valuation** / **~$10M ARR** (Series A, 2022) | Homomorphic encryption-based secure computation platform for collaborative analytics and ML on encrypted data; used in finance, healthcare, and government. |
| 7 | **[Mostly AI](https://mostly.ai/)** | Synthetic Data | **$1,500/mo** (Professional, 100K rows/mo) | **14-day free trial** (50K rows, full features) | **~$300M+ valuation** / **~$15M ARR** (Series B, 2022) | Synthetic data platform generating statistically faithful records for privacy-safe data sharing and ML training. |
| 8 | **[Gretel.ai](https://gretel.ai/)** | Synthetic Data + Privacy Engineering | **$500/mo** (Team, 100MB/mo synthetic data) | **Free forever: 100MB/mo** synthetic data generation, 1 user | **~$300M+ valuation** / **~$10M ARR** (Series B, 2022) | Synthetic data and privacy engineering platform with generation, transformation, and evaluation tools for sensitive datasets. |
| 9 | **[Enveil](https://www.enveil.com/)** | Encrypted Search/Analytics (FHE) | **$10,000/mo** (Enterprise, dedicated instance) | **30-day free trial** (sandbox environment) | **~$100M+ valuation** / **~$5M ARR** (Series A, 2021) | Encrypted search and analytics platform using homomorphic encryption for private data retrieval and computation without decryption. |
| 10 | **[Roseman Labs](https://rosemanlabs.com/)** | Secure MPC | Custom (typically **$20K–$100K+/yr**) | **30-day free trial** (sandbox, 3 parties) | **~$50M+ valuation** / **~$3M ARR** (Seed, 2023) | Secure multi-party computation platform for privacy-preserving data collaboration across organizations. |

---

## 🌟 Open-Source GitHub Projects

*Sorted by GitHub_Stars (descending). Each entry includes a live Stars_Badge linking to the stargazers page.*

### 🔐 Homomorphic Encryption (FHE)

| Project | GitHub_Stars | Description |
|---------|-------|-------------|
| **[Microsoft SEAL](https://github.com/microsoft/SEAL)** [![Stars](https://img.shields.io/github/stars/microsoft/SEAL?style=social)](https://github.com/microsoft/SEAL/stargazers) | 4,073 ⭐ | Reference open-source FHE library (MIT) implementing leveled BFV and CKKS with memory safety guarantees and Intel HEXL acceleration. The most widely deployed FHE library for production-adjacent workloads. |
| **[Google Differential Privacy](https://github.com/google/differential-privacy)** [![Stars](https://img.shields.io/github/stars/google/differential-privacy?style=social)](https://github.com/google/differential-privacy/stargazers) | 3,386 ⭐ | Open-source collection (Apache 2.0) for producing statistics from sensitive datasets with calibrated noise. Includes building blocks in C++, Go, and Java (Laplace/Gaussian mechanisms, private count/sum/mean/variance/quantiles), end-to-end frameworks (Privacy on Beam for Go, PipelineDP4j for Java/Kotlin/Scala), privacy accounting, stochastic tester, and DP Auditorium. |
| **[Lattigo](https://github.com/tuneinsight/lattigo)** [![Stars](https://img.shields.io/github/stars/tuneinsight/lattigo?style=social)](https://github.com/tuneinsight/lattigo/stargazers) | 1,461 ⭐ | Go-based FHE library with efficient threshold decryption and CKKS bootstrapping. Enforces deterministic post-decryption rounding (DecodeAndRound) to discard key-dependent noise. |
| **[TFHE](https://github.com/tfhe/tfhe)** [![Stars](https://img.shields.io/github/stars/tfhe/tfhe?style=social)](https://github.com/tfhe/tfhe/stargazers) | 1,338 ⭐ | Fast Fully Homomorphic Encryption over the Torus with bootstrapping and leveled HE functionality. Optimized for non-linear LUT lookups and boolean circuits. |
| **[OpenFHE](https://github.com/openfheorg/openfhe-development)** [![Stars](https://img.shields.io/github/stars/openfheorg/openfhe-development?style=social)](https://github.com/openfheorg/openfhe-development/stargazers) | 1,244 ⭐ | Modular C++ FHE library supporting BGV, BFV, CKKS, and TFHE with hardware abstraction layers for coprocessors. The broadest scheme coverage among open-source FHE libraries. |
| **[NVIDIA NVFlare](https://github.com/NVIDIA/NVFlare)** [![Stars](https://img.shields.io/github/stars/NVIDIA/NVFlare?style=social)](https://github.com/NVIDIA/NVFlare/stargazers) | 1,027 ⭐ | Domain-agnostic, open-source (Apache 2.0) federated learning SDK for multi-party collaboration. Supports horizontal and vertical FL, built-in algorithms (FedAvg, FedProx, FedOpt, Scaffold, Ditto), differential privacy, homomorphic encryption, and private set intersection. |
| **[Pyfhel](https://github.com/ibarrond/Pyfhel)** [![Stars](https://img.shields.io/github/stars/ibarrond/Pyfhel?style=social)](https://github.com/ibarrond/Pyfhel/stargazers) | 554 ⭐ | Optimized Python API for C++ libraries implementing BFV, BGV, and CKKS schemes. Python-friendly FHE wrapper. |
| **[OpenDP](https://github.com/opendp/opendp)** [![Stars](https://img.shields.io/github/stars/opendp/opendp?style=social)](https://github.com/opendp/opendp/stargazers) | 457 ⭐ | Open-source modular collection of statistical algorithms for differential privacy (MIT). Implemented in Rust with Python and R bindings; tracks how each step affects the privacy guarantee so overall cost can be calculated and controlled. |
| **[SmartNoise SDK](https://github.com/opendp/smartnoise-sdk)** [![Stars](https://img.shields.io/github/stars/opendp/smartnoise-sdk?style=social)](https://github.com/opendp/smartnoise-sdk/stargazers) | 307 ⭐ | Open-source toolkit (MIT) for applying differential privacy to tabular and relational data. Two packages: SmartNoise SQL (differentially private SQL queries with privacy budget) and SmartNoise Synth (differentially private synthetic data via MWEM and PATE-CTGAN). |
| **[Substra](https://github.com/Substra/substra)** [![Stars](https://img.shields.io/github/stars/Substra/substra?style=social)](https://github.com/Substra/substra/stargazers) | 277 ⭐ | Open-source FL software specifically designed for healthcare research, developed by Owkin and hosted by the Linux Foundation. Secure aggregation and differential privacy options; PyTorch native, JAX support. |
| **[kctsb](https://pypi.org/project/kctsb/)** | — | High-performance cryptographic library with Python bindings covering CKKS, BFV, BGV, private information retrieval, differential privacy, private set intersection, and secure MPC primitives. Single package spanning multiple PET families; Apache-2.0. |
| **[Fed-BioMed](https://github.com/fedbiomed/fedbiomed)** [![Stars](https://img.shields.io/github/stars/fedbiomed/fedbiomed?style=social)](https://github.com/fedbiomed/fedbiomed/stargazers) | 92 ⭐ | Open-source FL framework aimed at translating FL into real-world medical applications. Python and PyTorch based; uses MP-SPDZ for secure aggregation; supports differential privacy and domain-specific personalization layers. |
| **[Noisegate](https://github.com/)** [![Stars](https://img.shields.io/github/stars/placeholder/noisegate?style=social&label=31%20%E2%98%85)](https://github.com/placeholder/noisegate/stargazers) | 31 ⭐ | Open-source demonstration (Apache 2.0) of a differential privacy gateway for AI agents querying sensitive data. LLM translates questions into constrained queries; validation layer enforces permitted columns and aggregate statistics; privacy engine adds calibrated noise with confidence intervals. **Explicitly a demonstration, not a production product**. |

### 🔒 Secure Multi-Party Computation (MPC)

| Project | GitHub_Stars | Description |
|---------|-------|-------------|
| **[PriX](https://pypi.org/project/prix-jax/)** | — | High-performance JAX/XLA drop-in alternative to CrypTen (NeurIPS 2021) for private machine learning and LLM research via MPC. Unifies four MPC approximation paradigms (CuRL CAMLIS 2024, SHAFT NDSS 2025, CrypTen NeurIPS 2021, Fission IEEE CNS 2025) with a single `mode=` argument. Claims **1.5x–6.3x faster on CPU, 2.0x–10.3x faster on GPU** across 60 benchmarks. Python 3.10–3.13, CPU/CUDA/TPU via `pip install prix-jax`. |

### 🎲 Synthetic Data

| Project | GitHub_Stars | Description |
|---------|-------|-------------|
| **[synthschema](https://pypi.org/project/synthschema/)** | — | Open-source, schema-driven synthetic data generator for tabular and relational datasets. Learns statistical shape (marginals + Gaussian copula) and generates rows without copying real records. **Multi-table with key integrity** (parents first, child counts conditioned on parent). **Schema-only mode** generates from SQL DDL with no seed data. Rules enforced on 100% of rows. Privacy by construction: IDs, names, emails generated, never learned. Quality, structure, rules, and privacy roll up into a single pass/fail certificate. |
| **[gigi-dream](https://pypi.org/project/gigi-dream/)** | — | Synthetic data generation for test fixtures, dev environments, and privacy-aware demos (MIT). Statistically faithful records that aren't real records. Per-column distribution sampling with temperature control. **Explicitly not for ε-differential privacy**—use a DP-specific library for formal guarantees. Single tables only; correlations between columns not preserved in v0. |

### ⚡ Additional Strong Open-Source Options

| Project | GitHub_Stars | Description |
|---------|-------|-------------|
| **[Palisade (now OpenFHE)](https://github.com/openfheorg/openfhe-development)** [![Stars](https://img.shields.io/github/stars/openfheorg/openfhe-development?style=social)](https://github.com/openfheorg/openfhe-development/stargazers) | 1,244 ⭐ | Lattice-based cryptography library supporting Toros FHE and multi-party HE. Predecessor to OpenFHE. |
| **[blyss](https://github.com/blyss-org/blyss)** | — | FHE library specialized for private information retrieval (Rust). PIR-focused FHE. |
| **[cuHE](https://github.com/)** | — | GPU-accelerated HE library for polynomial rings with single and multi-GPU support. CUDA-based FHE acceleration. |
| **[HEaaN](https://github.com/KyoohyungHan/FullRNS-HEAAN)** [![Stars](https://img.shields.io/github/stars/KyoohyungHan/FullRNS-HEAAN?style=social)](https://github.com/KyoohyungHan/FullRNS-HEAAN/stargazers) | 61 ⭐ | High-throughput CKKS bootstrapping on CUDA platforms. GPU-optimized FHE bootstrapping. |

**Frameworks for building custom systems**: For **FHE-based private computation**, **Microsoft SEAL** (leveled BFV/CKKS) or **OpenFHE** (BGV/BFV/CKKS/TFHE) provide the mature engines; **Lattigo** adds threshold decryption. For **differential privacy**, **Google's DP libraries** offer production-tested building blocks with privacy accounting; **OpenDP** provides a modular Rust-based alternative with formal privacy tracking. For **private ML via MPC**, **PriX** delivers JAX/XLA performance with four approximation paradigms. For **differentially private synthetic data**, **SmartNoise Synth** (MWEM, PATE-CTGAN) or **synthschema** (schema-driven, multi-table, privacy certificate). For **federated learning with PET integration**, **NVIDIA FLARE** combines FL with DP, HE, and PSI. None of these match Palantir's integrated PET governance or Duality's managed HE collaboration workflows out of the box.

---

## 🤝 How to Contribute

1. **Fork** the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

⭐ **Star the repo if you find it useful!**

---

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **PETs are four distinct families, not one product**: Homomorphic encryption (SEAL, OpenFHE) enables computation on encrypted data. Differential privacy (Google DP, OpenDP) adds calibrated noise to query results. Secure multi-party computation (PriX) splits computation across parties. Synthetic data (SmartNoise Synth, synthschema) generates artificial records. These solve different problems and are often combined—a clean room may use MPC for joins, DP for outputs, and synthetic data for testing.
- **Noisegate is explicitly a demonstration, not a production product**: It includes working versions of classic privacy attacks to demonstrate its guarantees, but should not be deployed as-is for production privacy enforcement.
- **gigi-dream is not differential privacy**: It generates statistically faithful synthetic records but provides **no formal ε-differential privacy guarantee**; use a DP-specific library for formal privacy.
- **FHE performance is scheme-dependent**: Message expansion size drastically increases computation and communication costs; bootstrapping is needed when workloads exceed leveled multiplicative limits. Evaluate scheme fit against your workload's depth and latency requirements.
- **Licensing varies**: Microsoft SEAL, OpenFHE, and TFHE are open source; Google DP and Noisegate are Apache 2.0; OpenDP and SmartNoise are MIT; PriX, synthschema, and gigi-dream are MIT; NVIDIA FLARE is Apache 2.0. Verify compatibility with your distribution model.

---

---

## ⭐ Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Privacy-Enhancing-Technologies&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Privacy-Enhancing-Technologies&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Privacy-Enhancing-Technologies&type=date&legend=top-left)](https://www.star-history.com#ishandutta2007/Awesome-Privacy-Enhancing-Technologies&type=date&legend=top-left)

---

## 💖 Support

Thank you for using **Awesome-Privacy-Enhancing-Technologies**! 🙏

If this curated list helps you discover PET tools, evaluate privacy infrastructure, or advance your privacy engineering work — please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing improvements
- 📢 **Sharing** with colleagues and peers
- ☕ **Buying a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007) to support ongoing maintenance

Your support keeps this resource current, comprehensive, and honestly scoped for the privacy engineering community.

---

**Made for privacy engineers, data collaboration architects, and researchers evaluating PET infrastructure.**

Let's make privacy-enhancing technologies more open, family-aware, and honestly scoped. 🔐✨
