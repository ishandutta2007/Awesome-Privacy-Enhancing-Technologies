# Awesome-Privacy-Enhancing-Technologies

# Top Privacy-Enhancing Technologies (PETs) Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Homomorphic Encryption, Differential Privacy, Secure Multi-Party Computation & Synthetic Data*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Privacy-Enhancing Technologies (PETs)**. These tools let organizations compute on sensitive data without exposing it—encrypting data during processing, adding calibrated noise to query results, splitting computation across parties, or generating statistically faithful synthetic records—so collaboration and analytics don't require handing over raw records.

**Examples** include Palantir PETs, Skyflow, Privacera, Immuta, Duality Technologies, Enveil, Roseman Labs, Decentriq, Mostly AI, Gretel.ai, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuinely strong open-source foundation across four distinct PET families**. **Homomorphic encryption** has Microsoft SEAL, OpenFHE, TFHE, and Lattigo as mature libraries . **Differential privacy** has Google's DP libraries (3,385 stars) and OpenDP (450 stars) as production-tested building blocks . **Secure multi-party computation** has PriX as a high-performance JAX/XLA alternative to CrypTen, claiming 1.5x–6.3x CPU and 2.0x–10.3x GPU speedups . **Synthetic data** has SmartNoise Synth and synthschema as schema-aware generators with privacy certificates . The gap versus SaaS is orchestration and managed operations—commercial PET platforms bundle these primitives into governed workflows, while open-source gives you the cryptographic and statistical engines.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Palantir Privacy-Enhancing Technologies](https://www.palantir.com/)**  
  PETs integrated into Palantir Foundry for secure multi-party computation and privacy-preserving analytics. Enables collaboration across datasets without exposing raw records, tied to Palantir's ontology and governance layer.

- **[Skyflow](https://www.skyflow.com/)**  
  Data privacy vault for PII and sensitive data; tokenizes and encrypts records so applications can operate on protected data without seeing plaintext.

- **[Privacera](https://privacera.com/)**  
  Data access governance platform with fine-grained access control, sensitive data discovery, and dynamic masking; supports PET-adjacent workflows like differential privacy and tokenization.

- **[Immuta](https://www.immuta.com/)**  
  Data governance platform with policy enforcement, sensitive data detection, and privacy-preserving query controls; positioned for analytics on regulated data.

- **[Duality Technologies](https://dualitytech.com/)**  
  Homomorphic encryption-based secure computation platform for collaborative analytics and machine learning on encrypted data; used in finance, healthcare, and government.

- **[Enveil](https://www.enveil.com/)**  
  Encrypted search and analytics platform using homomorphic encryption for private data retrieval and computation without decryption.

- **[Roseman Labs](https://rosemanlabs.com/)**  
  Secure multi-party computation platform for privacy-preserving data collaboration across organizations.

- **[Decentriq](https://www.decentriq.com/)**  
  Confidential computing-based clean rooms with hardware TEEs; data encrypted during processing, operator cannot access raw inputs.

- **[Mostly AI](https://mostly.ai/)**  
  Synthetic data platform generating statistically faithful records for privacy-safe data sharing and ML training.

- **[Gretel.ai](https://gretel.ai/)**  
  Synthetic data and privacy engineering platform with generation, transformation, and evaluation tools for sensitive datasets.

## Open-Source GitHub Projects

### Homomorphic Encryption (FHE)

- **[Microsoft SEAL](https://github.com/microsoft/SEAL)**  
  Reference open-source FHE library (MIT) implementing leveled BFV and CKKS with memory safety guarantees and Intel HEXL acceleration . The most widely deployed FHE library for production-adjacent workloads.

- **[OpenFHE](https://github.com/openfheorg/openfhe-development)**  
  Modular C++ FHE library supporting BGV, BFV, CKKS, and TFHE with hardware abstraction layers for coprocessors . The broadest scheme coverage among open-source FHE libraries.

- **[TFHE](https://github.com/tfhe/tfhe)**  
  Fast Fully Homomorphic Encryption over the Torus with bootstrapping and leveled HE functionality . Optimized for non-linear LUT lookups and boolean circuits.

- **[Lattigo](https://github.com/tuneinsight/lattigo)**  
  Go-based FHE library with efficient threshold decryption and CKKS bootstrapping . Enforces deterministic post-decryption rounding (DecodeAndRound) to discard key-dependent noise.

- **[kctsb](https://pypi.org/project/kctsb/)**  
  High-performance cryptographic library with Python bindings covering CKKS, BFV, BGV, private information retrieval, differential privacy, private set intersection, and secure MPC primitives . Single package spanning multiple PET families; Apache-2.0.

### Differential Privacy (DP)

- **[Google's Differential Privacy Libraries](https://github.com/google/differential-privacy)**  
  Open-source collection (Apache 2.0, **3,385 stars**) for producing statistics from sensitive datasets with calibrated noise . Includes building blocks in C++, Go, and Java (Laplace/Gaussian mechanisms, private count/sum/mean/variance/quantiles), end-to-end frameworks (**Privacy on Beam** for Go, **PipelineDP4j** for Java/Kotlin/Scala), privacy accounting, stochastic tester, and DP Auditorium. Automatically limits each person's contribution to results.

- **[OpenDP Library](https://github.com/opendp/opendp)**  
  Open-source modular collection of statistical algorithms for differential privacy (**MIT**, 450 stars) . Implemented in Rust with Python and R bindings; tracks how each step affects the privacy guarantee so overall cost can be calculated and controlled. Part of the OpenDP Commons with governance commitments (≥2 active maintainers, annual independent health checks).

- **[SmartNoise SDK](https://github.com/opendp/smartnoise-sdk)**  
  Open-source toolkit (MIT, **307 stars**) for applying differential privacy to tabular and relational data . Two packages: **SmartNoise SQL** (differentially private SQL queries with privacy budget) and **SmartNoise Synth** (differentially private synthetic data via MWEM and PATE-CTGAN). Maintained as part of the OpenDP project.

- **[Noisegate](https://github.com/)**  
  Open-source demonstration (Apache 2.0, 31 stars) of a differential privacy gateway for AI agents querying sensitive data . LLM translates questions into constrained queries; validation layer enforces permitted columns and aggregate statistics; privacy engine adds calibrated noise with confidence intervals. Includes working versions of three classic privacy attacks to demonstrate guarantees. **Explicitly a demonstration, not a production product**.

### Secure Multi-Party Computation (MPC)

- **[PriX](https://pypi.org/project/prix-jax/)**  
  High-performance JAX/XLA drop-in alternative to CrypTen (NeurIPS 2021) for private machine learning and LLM research via MPC . Unifies four MPC approximation paradigms (**CuRL** CAMLIS 2024, **SHAFT** NDSS 2025, **CrypTen** NeurIPS 2021, **Fission** IEEE CNS 2025) with a single `mode=` argument. Claims **1.5x–6.3x faster on CPU, 2.0x–10.3x faster on GPU** across 60 benchmarks. Python 3.10–3.13, CPU/CUDA/TPU via `pip install prix-jax`.

### Synthetic Data

- **[synthschema](https://pypi.org/project/synthschema/)**  
  Open-source, schema-driven synthetic data generator for tabular and relational datasets . Learns statistical shape (marginals + Gaussian copula) and generates rows without copying real records. **Multi-table with key integrity** (parents first, child counts conditioned on parent). **Schema-only mode** generates from SQL DDL with no seed data. Rules enforced on 100% of rows. Privacy by construction: IDs, names, emails generated, never learned. Quality, structure, rules, and privacy roll up into a single pass/fail certificate.

- **[gigi-dream](https://pypi.org/project/gigi-dream/)**  
  Synthetic data generation for test fixtures, dev environments, and privacy-aware demos (**MIT**) . Statistically faithful records that aren't real records. Per-column distribution sampling with temperature control. **Explicitly not for ε-differential privacy**—use a DP-specific library for formal guarantees. Single tables only; correlations between columns not preserved in v0.

### Federated Learning

- **[NVIDIA FLARE](https://pypi.org/project/nvflare/)**  
  Domain-agnostic, open-source (**Apache 2.0**) federated learning SDK for multi-party collaboration . Supports horizontal and vertical FL, built-in algorithms (FedAvg, FedProx, FedOpt, Scaffold, Ditto), differential privacy, homomorphic encryption, and private set intersection. From simulation to production deployment on cloud and on-premise.

- **[Substra](https://github.com/Substra/substra)**  
  Open-source FL software specifically designed for **healthcare research**, developed by Owkin and hosted by the Linux Foundation . Secure aggregation and differential privacy options; PyTorch native, JAX support.

- **[Fed-BioMed](https://github.com/fedbiomed/fedbiomed)**  
  Open-source FL framework aimed at translating FL into real-world medical applications . Python and PyTorch based; uses MP-SPDZ for secure aggregation; supports differential privacy and domain-specific personalization layers.

### Additional Strong Open-Source Options

- **Palisade (now OpenFHE)** — Lattice-based cryptography library supporting Toros FHE and multi-party HE . Predecessor to OpenFHE.
- **Pyfhel** — Optimized Python API for C++ libraries implementing BFV, BGV, and CKKS schemes . Python-friendly FHE wrapper.
- **blyss** — FHE library specialized for private information retrieval (Rust) . PIR-focused FHE.
- **cuHE** — GPU-accelerated HE library for polynomial rings with single and multi-GPU support . CUDA-based FHE acceleration.
- **HEaaN** — High-throughput CKKS bootstrapping on CUDA platforms . GPU-optimized FHE bootstrapping.

**Frameworks for building custom systems**: For **FHE-based private computation**, **Microsoft SEAL** (leveled BFV/CKKS) or **OpenFHE** (BGV/BFV/CKKS/TFHE) provide the mature engines; **Lattigo** adds threshold decryption . For **differential privacy**, **Google's DP libraries** offer production-tested building blocks with privacy accounting ; **OpenDP** provides a modular Rust-based alternative with formal privacy tracking . For **private ML via MPC**, **PriX** delivers JAX/XLA performance with four approximation paradigms . For **differentially private synthetic data**, **SmartNoise Synth** (MWEM, PATE-CTGAN)  or **synthschema** (schema-driven, multi-table, privacy certificate) . For **federated learning with PET integration**, **NVIDIA FLARE** combines FL with DP, HE, and PSI . None of these match Palantir's integrated PET governance or Duality's managed HE collaboration workflows out of the box.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **PETs are four distinct families, not one product**: Homomorphic encryption (SEAL, OpenFHE) enables computation on encrypted data . Differential privacy (Google DP, OpenDP) adds calibrated noise to query results . Secure multi-party computation (PriX) splits computation across parties . Synthetic data (SmartNoise Synth, synthschema) generates artificial records . These solve different problems and are often combined—a clean room may use MPC for joins, DP for outputs, and synthetic data for testing.
- **Noisegate is explicitly a demonstration, not a production product**: It includes working versions of classic privacy attacks to demonstrate its guarantees, but should not be deployed as-is for production privacy enforcement .
- **gigi-dream is not differential privacy**: It generates statistically faithful synthetic records but provides **no formal ε-differential privacy guarantee**; use a DP-specific library for formal privacy .
- **FHE performance is scheme-dependent**: Message expansion size drastically increases computation and communication costs; bootstrapping is needed when workloads exceed leveled multiplicative limits . Evaluate scheme fit against your workload's depth and latency requirements.
- **Licensing varies**: Microsoft SEAL, OpenFHE, and TFHE are open source; Google DP and Noisegate are Apache 2.0; OpenDP and SmartNoise are MIT; PriX, synthschema, and gigi-dream are MIT; NVIDIA FLARE is Apache 2.0. Verify compatibility with your distribution model.

---

**Made for privacy engineers, data collaboration architects, and researchers evaluating PET infrastructure.**  
Let's make privacy-enhancing technologies more open, family-aware, and honestly scoped.
