# S M Abdulla Al Mamun

Commonwealth Scholar. MSc Artificial Intelligence with Distinction, University of Manchester.

I study the reliability of computational results. I build research software that traces each reported number to its source, and I design experiments to find the point at which a result stops holding. My work covers machine learning, distributed and edge systems, and software engineering.

**Research interests:** reliable and uncertainty-aware machine learning · resource management in distributed and edge systems · reproducible research software · software testing and verification · medical imaging

## Selected work

**[TrafficTwin Studio](https://github.com/Abdulla4akash/traffictwin-studio)** · research software · [live demo](https://abdulla4akash.github.io/traffictwin-studio/)<br>
A local workbench for traffic and vehicular edge computing. It replays simulation recordings, traces a latency or queue peak to individual tasks, and compares scheduling policies on matched workloads with paired intervals. Python, Apache 2.0, about 600 test modules.

**[Queue capacity, admission and placement in vehicular edge computing](https://github.com/Abdulla4akash/traffictwin-vec-research)** · experimental systems study<br>
A staged study that separates the waiting room, the admission rule and the execution site at roadside units. A source audit of the scheduler led to a construct-validity experiment that reversed the direction of the placement result.

**[Calibration reuse in temperature-scaled conformal prediction](https://github.com/Abdulla4akash/temperature-lac-calibration-reuse)** · machine learning theory · [preprint](https://doi.org/10.5281/zenodo.24374515)<br>
Class-count bounds on the coverage lost when one calibration sample both tunes the softmax temperature and calibrates the prediction set, with a worst-selector rate of min(1, √(log K / n)) in the stated regime. Proofs, exact certificates and a CPU reproduction.

**[builtnet](https://github.com/Abdulla4akash/builtnet)** · computational social science · [preprint](https://doi.org/10.5281/zenodo.24374075)<br>
The construction rules of register-based population networks as code. Machine-readable rule cards for the Dutch, Danish and Swedish networks, synthetic populations with known truth, and closed-form predictions of degree and clustering under each rule.

**[CompatReplay](https://github.com/Abdulla4akash/CompatReplay)** · dataset and benchmark · [viewer](https://abdulla4akash.github.io/CompatReplay/)<br>
Six years of browser compatibility records replayed at fixed browser versions, to separate new browser support from revised records. 123,875 comparisons, a reference scorer and a byte-identical rebuild from the pinned upstream packages.

**[TrafficTwin](https://github.com/Abdulla4akash/traffictwin)** · MSc dissertation software<br>
The original research platform behind Studio: import, validation, deterministic metrics and provenance for traffic and edge-computing experiments. About 1,000 commits, with tagged versions from `v0.7.0` to `v0.85`.

## A finding: the same placement rule, two implementations, opposite results

<img src="https://raw.githubusercontent.com/Abdulla4akash/traffictwin-vec-research/main/figures/e2d_direction_reversal.png" alt="Bar chart of paired differences in deadline attainment for four matched fleet draws. The common-target implementation of least-busy placement is about 2.1 percentage points below the baseline in every draw. The per-task implementation is about 0.5 percentage points above it." width="640">

Against one baseline and one admission rule, least-busy placement with a common target per substep lowered offered-task deadline attainment by 2.12 percentage points (95% CI −2.23 to −2.01). The same rule recomputed for each task raised it by 0.53 points (95% CI 0.44 to 0.61). Each estimate comes from four matched fleet draws of one simulated Manchester incident hour, so the claim is bounded to that setting. The [repository](https://github.com/Abdulla4akash/traffictwin-vec-research) holds the result tables, the limitations and a verifier that recomputes each statistic.

## Research outputs

**Peer reviewed**

- S. M. Dipto, M. Islam, S. M. A. Al Mamun, M. K. Hossain, A. M. Esfar-E-Alam and M. A. Alam. *An Interpretable Transformer-Based Approach to Classify Malaria from Blood Cell Images.* IEEE conference proceedings, 2024.

**Dissertation**

- *Dynamic Resource Management for Intelligent Transportation System Applications.* MSc dissertation, University of Manchester, 2026.

**Preprints, not peer reviewed**

- *Sharp Class-Count Bounds for Calibration Reuse in Temperature-Scaled Conformal Prediction.* Zenodo, 2026. [doi:10.5281/zenodo.24374515](https://doi.org/10.5281/zenodo.24374515)
- *Built, not observed: construction rules and the comparability of register-based population networks.* Zenodo, 2026. [doi:10.5281/zenodo.24374075](https://doi.org/10.5281/zenodo.24374075)
- *builtnet: Executable construction rules for register-based population networks.* Zenodo, 2026. [doi:10.5281/zenodo.24629855](https://doi.org/10.5281/zenodo.24629855)

## Reproducibility

Each research repository ships a command that recomputes its reported numbers from committed data.

| Repository | Check | Result |
| --- | --- | --- |
| traffictwin-vec-research | `python analysis/verify_statistics.py` | 5 statistical checks pass |
| temperature-lac-calibration-reuse | `python reproduce.py` in the supplement | numerical agreement, 43 test methods pass |
| builtnet | `python -m pytest tests` | 78 pass, 1 skipped |
| CompatReplay | `python evaluate.py check` | replay, scores and patches pass |

The repositories state their limits. Inconclusive and negative results stay in the record, and work that is not peer reviewed is labelled as such.

## Background

- **MSc Artificial Intelligence**, University of Manchester, 2026. Distinction. Commonwealth Scholarship.
- **MSc Computer Science and Engineering**, BRAC University, 2025. CGPA 4.00/4.00.
- **BSc Computer Science and Engineering**, BRAC University, 2021. CGPA 3.70/4.00.
- **Principal Investigator**, Intelligent Systems for Health, a nonprofit group for implementation-science and health-systems research in Bangladesh.
- **Research Assistant**, Computer Vision and Intelligent Systems Lab, BRAC University, 2021 to 2023.

## Contact

[LinkedIn](https://www.linkedin.com/in/abdulla-al-mamun-3a28a2392/) · [abdulla5akash@gmail.com](mailto:abdulla5akash@gmail.com)
