# Class Article Submission — EO/IR Capstone

**Article:** *From AI Output to Justified Use: Trust and Evidence Across Domains*
**Case:** Visible vs. infrared single-sensor pedestrian detection in low light (LLVIP)
**Evidence base:** `notebooks/01_prepare_data.ipynb`, `notebooks/02_train_VIS_IR_baselines.ipynb`, `notebooks/03_evaluate_baselines.ipynb`, `manifests/`, `requirements/versions.txt`, `results/metrics/dev_val_baselines.csv`

> Every number below is copied from saved notebook outputs or manifests in this repository. Items in **[brackets]** must be filled in by the team (other projects' names, matrix column names if the class template differs).

---

## 1. Thesis (one sentence)

For a team choosing a single-sensor reference detector for nighttime pedestrian detection in the LLVIP fixed-camera setting, our evidence supports the conclusion that an infrared-only YOLOv5s detector is more accurate than an identically trained visible-only detector (AP50–95 58.9% vs. 44.0%; recall 89.5% vs. 75.5%) on 1,995 development-validation pairs from four held-out scene groups, under a single seed, ten training epochs, and labels drawn on the infrared images, but does not support claims about official-test or deployment performance, other cameras, daytime or weather conditions, unsupervised operational use, or whether fusing the two sensors helps; evaluation on the still-unused official test set, repeated seeds with confidence intervals, an audit of pedestrians that are annotated but not visible in the visible-light image, and the planned fusion baseline would be needed before the broader conclusion could be made.

---

## 2. Standardized case summary (≈ 300 words)

**Domain and decision.** Electro-optical/infrared (EO/IR) perception for pedestrian detection in low light. The decision our evidence informs is which single sensor should serve as the reference detector, and the benchmark a later VIS–IR fusion model must beat.

**AI output.** Bounding boxes with confidence scores from a YOLOv5s detector (7.0 M parameters, COCO-pretrained).

**Data.** LLVIP, a paired visible/infrared dataset of mostly very dark scenes. We verified 12,025 registered training pairs (1280×1024, no missing or mismatched pairs, no train/test ID overlap) and 34,135 "person" annotations. Five zero-width boxes were discarded and two unannotated images whose negative status was uncertain were excluded. Pairs were split by filename-prefix group (a proxy for scene) so that validation scenes 05, 14, 15 and 18 never appear in training: 10,028 training and 1,995 validation pairs (5,246 pedestrians). The official 3,463-pair test set has not been used.

**Method.** Two detectors were trained separately from the same pretrained checkpoint with identical hyperparameters, image size (640), batch size (8), seed (42), 10 epochs, pinned code revision and checksummed data. The checkpoint with the highest validation AP50–95 was kept and then re-evaluated independently.

**Evidence.** IR exceeded VIS on every metric: AP50–95 +14.8 percentage points, recall +14.0, AP50 +10.7, precision +3.9. Re-evaluation reproduced the training-time numbers within 0.08 points, and IR led VIS on AP50–95 from the first epoch to the last.

**Limits.** One run per sensor, no confidence intervals, and model selection on the same validation set. Labels were drawn on the IR images, so pedestrians invisible to the visible camera still count as VIS misses, which partly measures what each sensor can see and partly favors IR by construction. Six paired examples show that the aggregate advantage does not hold on every image. No fusion model and no field data have been tested.

---

## 3. Comparison-matrix entry

*(Column names follow a generic template; rename to match the class matrix if it differs.)*

| Field | Entry |
|---|---|
| **Project / domain** | EO/IR capstone — low-light pedestrian detection from paired visible and thermal-infrared cameras |
| **AI output** | Person bounding boxes + confidence scores (YOLOv5s, COCO-pretrained, fine-tuned per sensor) |
| **User / decision supported** | Engineering team choosing a single-sensor reference detector and a benchmark for a later fusion model; *not* an operator acting on live detections |
| **Evidence type** | Controlled matched-protocol comparison on a scene-grouped held-out validation set; independent re-evaluation; learning curves; six reproducibly sampled paired examples |
| **Key result** | IR vs. VIS: AP50–95 58.9% vs. 44.0%; AP50 96.0% vs. 85.3%; recall 89.5% vs. 75.5%; precision 95.4% vs. 91.5% (n = 1,995 pairs, 5,246 pedestrians) |
| **Conditions under which the claim holds** | LLVIP-type fixed camera viewpoints, mostly very dark scenes, LLVIP annotation protocol (boxes drawn on IR), YOLOv5s at 640 px, 10 epochs, seed 42 |
| **What the evidence does not support** | Held-out test or field accuracy; other cameras, sites, daytime, weather, or thermal crossover; claims that IR is better on every image; any statement about fusion; unsupervised safety-critical use |
| **Main threats to trust** | Single seed / no uncertainty estimate; checkpoint chosen on the evaluation set; IR-derived labels; scene-prefix grouping is an assumed proxy for location; benchmark-to-deployment shift |
| **Trust-building practices used** | Checksummed data archive; pinned code and package versions; saved protocol checked on resume; pair-matched membership across sensors; group split with zero overlap; untouched official test set; train-vs-evaluation consistency check (≤ 0.08 pp) |
| **Evidence needed for broader use** | One-time official-test evaluation; ≥ 3 seeds with confidence intervals; annotation audit of VIS-invisible pedestrians; per-scene and per-size error analysis; equal-weight and adaptive fusion baselines; data from a deployment site |
| **Current status** | Bounded comparative claim supported at the development stage; not ready for operational reliance |

---

## 4. Self-contained table

**Table 1. Visible-only vs. infrared-only pedestrian detection on held-out LLVIP scenes (development validation).**

| Metric (%) | VIS-only | IR-only | IR − VIS (pp) |
|---|---:|---:|---:|
| AP50–95 (primary) | 44.0 | 58.9 | **+14.8** |
| AP50 | 85.3 | 96.0 | +10.7 |
| Recall | 75.5 | 89.5 | +14.0 |
| Precision | 91.5 | 95.4 | +3.9 |
| AP50–95 after epoch 1 | 36.9 | 50.7 | +13.8 |
| Selected epoch (of 10) | 9 | 10 | — |
| Inference, ms/image (T4, FP16) | 4.0 | 3.7 | −0.3 |

*Setup.* Two YOLOv5s detectors (commit `f957879`), each fine-tuned from the same COCO-pretrained weights on one sensor only, with identical settings (640 px, batch 8, SGD, seed 42, 10 epochs). Training: 10,028 VIS/IR pairs. Validation: the same 1,995 pairs (5,246 annotated pedestrians) for both sensors, drawn from four scene groups (filename prefixes 05, 14, 15, 18) withheld entirely from training. The checkpoint with the best validation AP50–95 was selected and re-evaluated separately; re-evaluated values (shown) differ from training-time values by ≤ 0.08 pp. Precision and recall are at each model's maximum-F1 confidence threshold, so the operating point can differ between sensors. AP50–95 averages average precision over box-overlap (IoU) thresholds from 0.50 to 0.95.

*How to read it.* IR is better on every metric in this setting. The results come from a single training run per sensor, without confidence intervals. Ground-truth boxes were drawn on the infrared images, so some pedestrians counted as visible-light misses may not be visible to that camera at all. The official LLVIP test set (3,463 pairs) was not used. The table does not evaluate VIS–IR fusion.

---

## 5. Central references

1. Jia, X., Zhu, C., Li, M., Tang, W., & Zhou, W. (2021). LLVIP: A visible-infrared paired dataset for low-light vision. In *Proceedings of the IEEE/CVF International Conference on Computer Vision Workshops* (pp. 3496–3504). — *Dataset, annotation protocol, and the single-modality comparison our baselines are modeled on.*
2. Jocher, G., et al. (2022). *ultralytics/yolov5: v7.0* [Computer software]. Zenodo. https://doi.org/10.5281/zenodo.7347926 — *Detector, training, and evaluation code (pinned commit f9578796).*
3. Lin, T.-Y., Maire, M., Belongie, S., Hays, J., Perona, P., Ramanan, D., Dollár, P., & Zitnick, C. L. (2014). Microsoft COCO: Common objects in context. In *European Conference on Computer Vision* (pp. 740–755). Springer. — *Source of the pretrained weights and the AP50–95 metric.*
4. Hwang, S., Park, J., Kim, N., Choi, Y., & Kweon, I. S. (2015). Multispectral pedestrian detection: Benchmark dataset and baseline. In *Proceedings of the IEEE Conference on Computer Vision and Pattern Recognition* (pp. 1037–1045). — *Established visible–thermal pedestrian detection as a benchmark task; context for fusion as next step.*
5. Kapoor, S., & Narayanan, A. (2023). Leakage and the reproducibility crisis in machine-learning-based science. *Patterns, 4*(9), 100804. — *Justifies the scene-grouped split, untouched test set, and the limits we place on our claim.*

---

## 6. Synthesis across class projects (≈ 200 words)

> **Draft — the team must replace [Project B] and [Project C] with two real class projects and confirm the bracketed descriptions match them.** No other team's results are in this repository, so none are stated here.

Our case fits the article's central pattern: an AI output becomes usable only for a decision whose conditions match the evidence behind it. Our detector's boxes justify a design choice, using infrared as the reference sensor for dark scenes, but not operational trust, because the evidence is a single-run, development-stage benchmark with labels drawn on one of the two sensors being compared. Compared with [Project B], which [evaluates outputs against expert judgment in a different domain], our evidence is more controlled and reproducible but less connected to real users: we can show that the gap between sensors is large and stable across training, yet we have no field data or human-in-the-loop measure. Compared with [Project C], where [the reference labels or ground truth are themselves uncertain], we share a measurement-validity concern. Because the LLVIP annotations come from infrared images, part of the visible camera's deficit reflects what that sensor physically cannot see rather than detector error. Across all three cases, bounded claims depended on the same practices: held-out data separated by the factor most likely to leak (scene, patient, time, or source), explicit operating thresholds, and a named condition that would trigger re-evaluation. For us, that condition is moving from the benchmark to a new camera or site.
