<div align="center">

# Explore-and-Complete Active Few-Shot Learning<br>for Open-World Defect Detection

<img src="https://img.shields.io/badge/paper-in%20preparation-orange" alt="Paper: in preparation">
<img src="https://img.shields.io/badge/code-after%20acceptance-blue" alt="Code: after acceptance">
<img src="https://img.shields.io/badge/benchmarks-VisA%20%7C%20MVTec%20AD%20%7C%20Real--IAD-2ea44f" alt="Benchmarks: VisA, MVTec AD, Real-IAD">

</div>

> 📢 **Preview.** The paper is in preparation. This page previews the problem and the main results, and the code will be released here after the paper is accepted.

<p align="center">
  <img src="assets/teaser.png" width="100%" alt="Random queries on unknown regions complete no new class, whereas OWDR completes both new classes and recognizes them in later images">
</p>

One run of the VisA product cashew. Both rows use the same detected regions and 20 queries. **(a)** Random queries on regions labeled unknown mostly return false alarms, and no new class is completed. **(b)** OWDR completes both new classes within ten queries and adds them in seconds.

## 📰 News

- **2026-12-24** The page now follows the current version of the paper, with a new title.
- **2026-12-13** 🎉 Preview of the problem and the main results.

## 💡 Overview

After deployment, an industrial detector encounters defects of classes that it has not learned. Examples of these classes are collected during inspection, where an inspector can confirm only a few of the many detected regions. We formulate this problem as **active few-shot learning under a limited query budget**.

- 🔍 **Limited queries.** The system may query an inspector on at most 20 detected regions per product.
- 🧩 **Completed classes.** A new class is completed once it has been confirmed in three different images, and only completed classes are learned.
- 🎯 **Goal.** As many new classes as possible are completed within the budget and then learned quickly.

The **Open-World Defect Recognizer (OWDR)** addresses this problem with three modules.

| Module | Role |
|---|---|
| **FFOR** <br> False-Alarm Filtering for Open-Set Recognition | Removes false alarms by statistics of the anomaly map before the remaining regions are compared with the known classes |
| **ECAS** (core) <br> Explore-and-Complete Active Sampling | Searches for new classes and then seeks the missing examples of those already found |
| **RFCE** <br> Retraining-Free Category Enrollment | Adds the completed classes by refitting a lightweight filter and classifier while the network stays fixed |

## 🏭 Benchmark

We use 42 of the 57 products of three public benchmarks, split into 14 development and 28 held-out products.

| Benchmark | Products | Development | Held-out | Defect classes | Annotated defects |
|---|---:|---:|---:|---:|---:|
| [VisA](https://github.com/amazon-science/spot-diff) | 12 | 4 | 8 | 67 | 2,026 |
| [MVTec AD](https://www.mvtec.com/company/research/datasets/mvtec-ad) | 13 | 4 | 9 | 65 | 1,549 |
| [Real-IAD](https://realiad4ad.github.io/Real-IAD/) | 17 | 6 | 11 | 68 | 5,646 |
| **Total** | **42** | **14** | **28** | **200** | **9,221** |

## 📊 Main Results

All results are on the 28 held-out products at an IoU of 0.5, averaged over seeds and then over products. Bold marks the best value.

### 🔄 Complete task

Every method has a budget of 20 queries per product, is updated once at the end of the stream, and is then evaluated on separate test images. The detectors have no query strategy, so their unknown detections are queried at random. E2E is the share of new-class defects that are localized and labeled correctly. The others are lost because their class was not completed (AE), because no box matches them (DE), or because the label is wrong (LE).

| Method | E2E ↑ | AE ↓ | DE | LE | Update time per benchmark |
|---|---:|---:|---:|---:|---:|
| [OrthogonalDet](https://github.com/feifeiobama/OrthogonalDet) | 0.262 | 0.417 | 0.226 | 0.095 | 3.82–11.77 h |
| [PROB](https://github.com/orrzohar/PROB) | 0.131 | 0.360 | 0.316 | 0.193 | 3.29–8.96 h |
| [OWOBJ](https://github.com/AI4Math-ShanZhang/OWOBJ) | 0.337 | 0.186 | 0.414 | 0.063 | 1.74–4.82 h |
| [Hyp-OW](https://github.com/boschresearch/hyp-ow) | 0.139 | 0.714 | 0.101 | 0.046 | 4.36–13.50 h |
| [YOLO-UniOW](https://github.com/THU-MIG/YOLO-UniOW) | 0.033 | 0.271 | 0.689 | 0.007 | 57–75 s |
| [SGROD](https://github.com/harrylin-hyl/SGROD) | 0.016 | 0.693 | 0.287 | 0.004 | 4.42–14.93 h |
| [DPOD](https://github.com/HelloHeeju/SA-OWOD) | 0.000 | 0.869 | 0.120 | 0.010 | 3.05–10.68 h |
| Prototype baseline | 0.105 | 0.670 | 0.189 | 0.035 | – |
| **OWDR (ours)** | **0.383** | **0.105** | 0.437 | 0.074 | 49–70 s |

- The paired difference in E2E between OWDR and OWOBJ is 0.046, with a 95% confidence interval of [−0.013, 0.103] that includes zero. For OrthogonalDet, it is 0.121 [0.035, 0.203].
- DE and LE carry no arrow, because they count only defects of completed classes and are lower if fewer classes are completed.
- The results are from the first of three arrival orders of the stream. SGROD and DPOD are run with one seed and the other methods with three. Times are ranges over the three benchmarks on one RTX 5090 GPU.
- The prototype baseline shares the localization and the false-alarm filter with OWDR but classifies by the nearest class mean.

### 🎯 Query strategies in OWDR

Only the query strategy changes. A class is found with its first confirmation, and the stall rate is the share of found classes that are not completed. The results are averaged over three arrival orders.

| Query strategy | Completion rate ↑ | Stall rate ↓ | E2E ↑ |
|---|---:|---:|---:|
| Random, unknown regions | 0.466 | 0.378 | 0.199 |
| TypiClust-style | 0.808 | 0.169 | 0.372 |
| ProbCover-style | 0.764 | 0.198 | 0.361 |
| AAD-style | 0.835 | 0.077 | 0.373 |
| Joda-style | 0.804 | 0.155 | 0.338 |
| **ECAS (ours)** | **0.895** | **0.040** | **0.377** |

With 10 queries, ECAS completes 0.776 of the new classes, whereas random queries on unknown regions complete 0.556 with a budget of 40.

### 🔌 ECAS in open-world detectors

ECAS replaces the random queries of three detectors, which are then retrained by their own procedures.

| Detector | Completion rate, random | Completion rate, ECAS | E2E, random | E2E, ECAS |
|---|---:|---:|---:|---:|
| OrthogonalDet | 0.565 | **0.833** | 0.262 | **0.323** |
| PROB | 0.619 | **0.786** | 0.131 | **0.147** |
| OWOBJ | 0.774 | **0.887** | 0.337 | **0.391** |

With ECAS, OWOBJ reaches an E2E of 0.391, slightly above the 0.383 of OWDR on the same arrival order, but its update takes hours instead of seconds.

<details>
<summary><b>Results before the update and with the same examples</b></summary>

<br>

Stage A measures detection before the update. U-Recall is the recall of new defects as unknown, and A-OSE is the rate of absolute open-set errors. These two and the known recall are read where 5% of the detected known defects are labeled unknown, with one label per box. Stage B gives every method the same three examples per new class. ΔKnown is the change of known recall from Stage A.

| Method | U-Recall ↑ | Known recall ↑ | AP<sub>K</sub> ↑ | A-OSE ↓ | New-class recall ↑ | AP<sub>N</sub> ↑ | ΔKnown |
|---|---:|---:|---:|---:|---:|---:|---:|
| OrthogonalDet | 0.216 | **0.674** | **0.596** | 0.233 | 0.279 | 0.281 | −0.016 |
| PROB | 0.260 | 0.591 | 0.326 | 0.416 | 0.078 | 0.077 | −0.009 |
| OWOBJ | 0.085 | 0.413 | 0.289 | 0.242 | 0.275 | 0.229 | +0.110 |
| Hyp-OW | 0.066 | 0.510 | 0.383 | 0.356 | 0.336 | 0.305 | +0.100 |
| YOLO-UniOW | 0.026 | 0.098 | 0.058 | 0.015 | 0.009 | 0.007 | +0.003 |
| SGROD | 0.005 | 0.085 | 0.017 | 0.023 | 0.022 | 0.023 | +0.020 |
| DPOD | 0.079 | 0.578 | 0.402 | 0.176 | 0.003 | 0.001 | −0.434 |
| Prototype baseline | 0.183 | 0.462 | 0.389 | 0.302 | **0.354** | **0.307** | −0.014 |
| **OWDR (ours)** | **0.350** | 0.469 | 0.346 | 0.135 | 0.332 | 0.275 | −0.009 |

No value of A-OSE is marked, because a method that keeps few detections also has a low A-OSE.

</details>

## 🚀 Code Release

The following will be released here after acceptance, together with a license.

- [ ] The evaluation protocol: product splits, streams, matching, and metrics
- [ ] The reference implementation of OWDR with FFOR, ECAS, and RFCE
- [ ] Adapters and training recipes for the compared open-world detectors
- [ ] Scripts that reproduce the tables of the paper

⭐ Star or 👀 watch this repository to follow the release.

## 📝 Citation

A BibTeX entry will be added when the paper is published.

## 🙏 Acknowledgements

We thank the authors of VisA, MVTec AD, and Real-IAD for their datasets, and the authors of the compared detectors for releasing their code. The figure above shows cropped and annotated images of the VisA product cashew, which is released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). This repository does not redistribute any dataset.

## 📬 Contact

Questions and suggestions are welcome as GitHub issues.
