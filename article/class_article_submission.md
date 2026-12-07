# Class Article Submission — EO/IR Capstone

**Article:** *From AI Output to Justified Use: Trust and Evidence Across Domains*
**Case:** Visible–infrared (VIS–IR) image fusion for low-light pedestrian detection (LLVIP)
**Evidence base:** notebooks `01`–`06` in `notebooks/`, `manifests/`, `requirements/versions.txt`, `results/metrics/official_test_final_methods.csv`, `results/metrics/dev_val_baselines.csv`

> Every number below is copied from saved notebook outputs or manifests in this repository. Items in **[brackets]** must be filled in by the team (other projects' names, and matrix column names if the class template differs).

---

## 1. Thesis (one sentence)

For an engineering team deciding whether a nighttime pedestrian detector should fuse visible and thermal cameras or rely on thermal alone, our evidence supports image-level VIS–IR fusion as a safeguard against a degraded thermal channel (on the 3,463-pair LLVIP test set, both fusion methods held AP50–95 near 64% when simulated thermal noise lowered thermal-only to 56.9%) under LLVIP's fixed cameras, simulated degradations and single-seed training, but does not support claims that fusion improves accuracy on clean images (+0.8 points at most), that learned adaptive weighting outperforms a simple 50/50 blend, or that detector confidence can flag unreliable images for human review; repeated training runs with confidence intervals, real rather than simulated sensor faults at new sites, and a review rule shown to catch errors would be needed before fusion could be trusted operationally.

---

## 2. Standardized case summary (≈ 330 words)

**Domain and decision.** Electro-optical/infrared (EO/IR) perception for detecting pedestrians at night. The decision our evidence informs is whether a detector should combine visible and thermal cameras or rely on thermal alone, and whether a learned fusion rule is worth its added complexity.

**AI output.** Pedestrian bounding boxes with confidence scores from YOLOv5s, plus, for adaptive fusion, a per-image visible/thermal weight from a 7,122-parameter CNN.

**Data.** LLVIP, a dataset of registered visible/thermal image pairs of mostly very dark street scenes. Training used 10,028 pairs; 1,995 pairs from four withheld scene groups served for model selection. The official test set (3,463 pairs, 8,302 pedestrians) was reserved for one final evaluation.

**Methods compared.** (1) visible-only and (2) thermal-only detectors trained separately with identical settings; (3) a fixed 50/50 pixel blend and (4) an adaptive blend whose weights a CNN predicts. Methods 3 and 4 share one frozen detector trained on a mix of visible, thermal and blended images. Robustness was tested by dimming the visible image (to 75, 50 and 25% brightness), adding Gaussian noise to it, and adding noise to the thermal image while visible stayed at 25%. Noise conditions were never used in training.

**Evidence.** Clean test AP50–95 was 51.7% visible-only, 63.4% thermal-only, 63.3% fixed blend and 64.1% adaptive blend. Visible-only fell to 43.8% with visible noise, and fusion was unaffected. With noisy thermal input, thermal-only fell to 56.9% while the fixed and adaptive blends held at 64.5% and 64.2%.

**Limits.** Each method was trained once, so differences under about one point are unproven. The adaptive CNN put about 90% of its weight on thermal and did not shift away from it when thermal was noisy, so its robustness reflects the blend rather than real adaptation. Flagging low-confidence images for review did not isolate errors in a 300-pair audit. Labels were drawn on thermal images, all degradations were simulated, and nothing was tested on another camera or site.

---

## 3. Comparison-matrix entry

*(Column names follow a generic template; rename to match the class matrix if it differs.)*

| Field | Entry |
|---|---|
| **Project / domain** | EO/IR capstone: nighttime pedestrian detection from paired visible and thermal cameras |
| **AI output** | Person bounding boxes + confidence scores (YOLOv5s); for adaptive fusion, a per-image VIS/IR blend weight from a small CNN |
| **User / decision supported** | Engineering team choosing a sensor configuration (thermal-only vs. fixed or adaptive VIS–IR fusion); *not* an operator acting on live detections |
| **Evidence type** | One-time evaluation of four methods on the untouched official LLVIP test set (3,463 pairs) under six clean and simulated-degradation conditions; development-validation model selection on held-out scene groups; 300-pair error audit; review-flag test |
| **Key result** | Clean AP50–95: thermal-only 63.4%, fixed 63.3%, adaptive 64.1% (VIS-only 51.7%). Noisy thermal: thermal-only 56.9% vs. fixed 64.5% / adaptive 64.2%. Fusion's measured benefit is robustness to a degraded thermal channel, not clean-image accuracy |
| **Conditions under which the claim holds** | LLVIP fixed-camera night scenes; registered VIS/IR pairs; simulated faults (VIS dimming to 25%, Gaussian noise σ = 0.05); YOLOv5s at 640 px; one seed (42) |
| **What the evidence does not support** | Fusion improving clean-image accuracy; adaptive weighting outperforming a 50/50 blend; the adaptive CNN responding to a failing sensor; confidence-based review flags; real-world faults, other cameras, sites, weather, or daytime; unsupervised safety-critical use |
| **Main threats to trust** | Single training run per method with no confidence intervals; fusion methods use a different (shared) detector than the single-sensor baselines; simulated rather than real degradations; labels drawn on the thermal image; the "adaptive" output's name implies a behavior the weights do not show |
| **Trust-building practices used** | Checksummed data; pinned code and package versions; scene-grouped split with zero overlap; official test set reserved until the final run; degradation conditions excluded from training; saved protocols and per-condition result files; error audit separating false positives, misses and small-pedestrian misses |
| **Evidence needed for broader use** | ≥ 3 seeds per method with confidence intervals; single-sensor baselines retrained on the shared detector; real sensor faults (fog, thermal crossover, calibration drift) at new sites; an input-quality or sensor-health monitor validated to catch failures; an annotation audit of pedestrians invisible in the visible image |
| **Current status** | Fusion is justified as a redundancy design choice under simulated thermal faults; clean-image gains, adaptive weighting and automated review are not yet justified |

---

## 4. Self-contained table

**Table 1. Pedestrian detection accuracy (AP50–95, %) on the official LLVIP test set under clean and simulated-degradation conditions.**

| Condition | VIS-only | IR-only | Fixed 50/50 fusion | Adaptive fusion | Best fusion − IR-only (pp) | Adaptive mean IR weight |
|---|---:|---:|---:|---:|---:|---:|
| Clean | 51.7 | **63.4** | 63.3 | **64.1** | +0.8 | 93% |
| VIS dimmed to 25% | 48.3 | 63.4 | **64.3** | 64.2 | +0.9 | 88% |
| VIS Gaussian noise | 43.8 | 63.4 | 63.8 | **64.1** | +0.7 | 93% |
| VIS 25% + IR Gaussian noise | 48.3 | 56.9 | **64.5** | 64.2 | **+7.5** | 89% |

*Setup.* 3,463 test image pairs (8,302 annotated pedestrians), evaluated once after all model choices were fixed on a separate development set. VIS-only and IR-only are YOLOv5s detectors, each fine-tuned on one sensor (10 epochs, 640 px, seed 42). Both fusion methods feed a blended image to a single shared YOLOv5s detector trained on a mix of VIS, IR and 50/50-blended images and then frozen. Fixed fusion weights the two images equally. Adaptive fusion uses a small CNN (7,122 parameters) that predicts one VIS and one IR weight per image pair, trained only on clean and dimmed VIS. Noise is Gaussian with σ = 0.05 on a 0–1 pixel scale and was never seen in training. Single-sensor models are unaffected by degradation of the other sensor. AP50–95 averages average precision over box-overlap (IoU) thresholds from 0.50 to 0.95. The VIS-only column is identical in the second and fourth rows because only the thermal image changes between them.

*How to read it.* Thermal alone is about 12 points more accurate than visible alone. On clean images fusion adds less than one point, which is within what a single training run cannot distinguish from noise. Fusion's clear benefit appears only when the thermal image is degraded: thermal-only loses 6.4 points while both fusion methods hold. The adaptive CNN keeps roughly 90% of the weight on thermal in every condition, including when thermal is the noisy sensor, so it is not detecting the failing sensor. All degradations are simulated, labels were drawn on thermal images, and each method was trained once.

---

## 5. Central references

1. Jia, X., Zhu, C., Li, M., Tang, W., & Zhou, W. (2021). LLVIP: A visible-infrared paired dataset for low-light vision. In *Proceedings of the IEEE/CVF International Conference on Computer Vision Workshops* (pp. 3496–3504). — *Dataset, official test split, and IR-based annotation protocol.*
2. Jocher, G., et al. (2022). *ultralytics/yolov5: v7.0* [Computer software]. Zenodo. https://doi.org/10.5281/zenodo.7347926 — *Detector, training and evaluation code (pinned commit f9578796).*
3. Hwang, S., Park, J., Kim, N., Choi, Y., & Kweon, I. S. (2015). Multispectral pedestrian detection: Benchmark dataset and baseline. In *Proceedings of the IEEE Conference on Computer Vision and Pattern Recognition* (pp. 1037–1045). — *Establishes visible–thermal fusion for pedestrian detection as a benchmark problem.*
4. Hendrycks, D., & Dietterich, T. (2019). Benchmarking neural network robustness to common corruptions and perturbations. In *International Conference on Learning Representations*. — *Basis for testing with held-out synthetic corruptions, and for the limits of that approach.*
5. Guo, C., Pleiss, G., Sun, Y., & Weinberger, K. Q. (2017). On calibration of modern neural networks. In *Proceedings of the 34th International Conference on Machine Learning* (pp. 1321–1330). — *Why raw detector confidence is not a reliable trigger for human review.*
6. Kapoor, S., & Narayanan, A. (2023). Leakage and the reproducibility crisis in machine-learning-based science. *Patterns, 4*(9), 100804. — *Justifies the scene-grouped split, the reserved test set, and the bounds on our claims.*

---

## 6. Synthesis across class projects (≈ 220 words)

> **Draft — the team must replace [Project B] and [Project C] with two real class projects and confirm the bracketed descriptions match them.** No other team's results are in this repository, so none are stated here.

Our case shows that the use an AI output justifies can differ from the use it was built for. We built adaptive fusion to make a detector smarter about which sensor to trust, but the evidence justifies something narrower: a blended input as cheap redundancy when the thermal camera degrades. The adaptive model's own output, its sensor weights, did not behave as its name implies, which is a reminder that an interpretable-looking output still needs to be checked against behavior. Compared with [Project B], which [evaluates outputs against expert judgment in another domain], our evidence is more controlled and reproducible but less connected to real conditions, because every fault we tested was simulated. Compared with [Project C], where [the AI output is meant to route uncertain cases to a person], we share a negative result worth stating plainly: confidence-based flagging did not concentrate our detector's errors, so human review cannot rest on model confidence alone. Across the three cases, bounded claims rested on the same practices: data held out by the factor most likely to leak (scene, patient, time or source), a test set touched once, and an explicit change in conditions that would trigger re-evaluation. For us, that change is a real sensor fault or a new camera site.
