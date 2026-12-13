<div align="center">

# Where Do New Defect Types Get Lost?

### Evaluating Open-World Defect Recognition as a Closed Loop

<img src="https://img.shields.io/badge/paper-in%20preparation-orange" alt="Paper: in preparation">
<img src="https://img.shields.io/badge/code-after%20acceptance-blue" alt="Code: after acceptance">
<img src="https://img.shields.io/badge/benchmarks-VisA%20%7C%20MVTec%20AD%20%7C%20Real--IAD-2ea44f" alt="Benchmarks: VisA, MVTec AD, Real-IAD">

</div>

> 📢 **Preview.** The paper is in preparation. This page previews the task and the main results, and the code will be released here after the paper is accepted.

<p align="center">
  <img src="assets/teaser.png" width="100%" alt="The closed loop of deployment, detection, review, and recognition, and the four fates of a novel-type test region">
</p>

## 📰 News

- **2026-12** 🎉 Preview of the task and the main results.

## 💡 Overview

Industrial inspection systems must learn defect types that appear after deployment, yet on a running line, detections far outnumber what inspectors can confirm. We study open-world defect recognition as a closed loop and ask where the new defect types get lost.

- 🔁 **Closed loop.** Rejection, budgeted review, registration, and recognition are evaluated together. Each product receives 20 reviews, and a new type is registered once it is confirmed in three distinct images.
- 🧭 **Error accounting.** Every novel-type test region ends in exactly one fate. It is recognized (E2E), or it is lost to an acquisition error (AE), a detection error (DE), or a labeling error (LE), so that E2E + AE + DE + LE = 1.
- ⚖️ **Matched comparison.** In open-world detection, methods are compared at the same known-type false-rejection rate, with one label per box.
- 🛠️ **OWDR.** Our Open-World Defect Recognizer reviews beyond its rejected detections and seeks further confirmations of the types it has found.

## 🏭 Benchmark

We use 42 of the 57 products of three public benchmarks, split into 14 development and 28 held-out products.

| Benchmark | Products | Development | Held-out | Defect types | Regions |
|---|---:|---:|---:|---:|---:|
| [VisA](https://github.com/amazon-science/spot-diff) | 12 | 4 | 8 | 67 | 2,026 |
| [MVTec AD](https://www.mvtec.com/company/research/datasets/mvtec-ad) | 13 | 4 | 9 | 65 | 1,549 |
| [Real-IAD](https://realiad4ad.github.io/Real-IAD/) | 17 | 6 | 11 | 68 | 5,646 |
| **Total** | **42** | **14** | **28** | **200** | **9,221** |

## 📊 Main Results

All results are on the 28 held-out products at IoU 0.5, averaged over seeds and then over products with equal weight. Bold marks the best value in each higher-is-better column. The prototype baseline shares OWDR's front end and recognizes types with a nearest-class-mean classifier.

**🔍 Stage A · Open-world detection.** U-Recall, known recall, and A-OSE are read where the detection-level false-rejection rate of known types equals 0.05, with one label per box. AP<sub>K</sub> uses each method's own operating point.

| Method | U-Recall ↑ | Known recall ↑ | AP<sub>K</sub> ↑ | A-OSE ↓ |
|---|---:|---:|---:|---:|
| [OrthogonalDet](https://github.com/feifeiobama/OrthogonalDet) | 0.216 | **0.674** | **0.596** | 0.233 |
| [PROB](https://github.com/orrzohar/PROB) | 0.260 | 0.591 | 0.326 | 0.416 |
| [OWOBJ](https://github.com/AI4Math-ShanZhang/OWOBJ) | 0.085 | 0.413 | 0.289 | 0.242 |
| Prototype baseline | 0.183 | 0.462 | 0.389 | 0.302 |
| **OWDR (ours)** | **0.350** | 0.469 | 0.346 | 0.135 |

**🧩 Stage B · Registration.** Every method receives the same three regions per novel type and updates itself in its own way. Stages B and C use each method's own operating point, and ΔKnown is the change of known recall from Stage A.

| Method | Novel-type recall ↑ | AP<sub>N</sub> ↑ | ΔKnown |
|---|---:|---:|---:|
| OrthogonalDet | 0.279 | 0.281 | −0.016 |
| PROB | 0.078 | 0.077 | −0.009 |
| OWOBJ | 0.275 | 0.229 | +0.110 |
| Prototype baseline | **0.354** | **0.307** | −0.014 |
| **OWDR (ours)** | 0.332 | 0.275 | −0.009 |

**🔄 Stage C · End to end.** Each method runs the loop with 20 reviews per product on the first of three arrival orders. The detectors have no review step, so their unknown detections are reviewed at random. DE and LE carry no arrow, because registering fewer types can lower them. Up to rounding, E2E + AE + DE + LE = 1.

| Method | E2E ↑ | AE ↓ | DE | LE | ΔKnown |
|---|---:|---:|---:|---:|---:|
| OrthogonalDet | 0.262 | 0.417 | 0.226 | 0.095 | +0.007 |
| PROB | 0.131 | 0.360 | 0.316 | 0.193 | +0.019 |
| OWOBJ | 0.337 | 0.186 | 0.414 | 0.063 | +0.109 |
| Prototype baseline | 0.105 | 0.670 | 0.189 | 0.035 | −0.001 |
| **OWDR (ours)** | **0.383** | 0.105 | 0.437 | 0.074 | −0.005 |

The paper also compares Hyp-OW, YOLO-UniOW, SGROD, and DPOD, and analyzes where novel-type regions get lost.

## 🚀 Code Release

The following will be released here after acceptance, together with a license.

- [ ] The evaluation setting: product splits, streams, matching, and metrics
- [ ] The OWDR reference implementation
- [ ] Adapters and training recipes for the compared open-world detectors
- [ ] Scripts that reproduce the tables of the paper

⭐ Star or 👀 watch this repository to follow the release.

## 📝 Citation

A BibTeX entry will be added when the paper is published.

## 🙏 Acknowledgements

We thank the authors of VisA, MVTec AD, and Real-IAD for their datasets, and the authors of the compared detectors for releasing their code. The figure above shows cropped images of the VisA product pcb4, which is released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). This repository does not redistribute any dataset.

## 📬 Contact

Questions and suggestions are welcome as GitHub issues.
