# Novelty assessment | Supernumerary tooth detection at KMC

**Decision.** Build an established detector first. The strongest candidate contribution is measuring and predicting when a blinded panoramic reading undercounts extra teeth in a defined region, using independent CBCT counts and a fixed capacity for second review. This is a conditional proposal. KMC's archive size, findings and rights to use the data remain unknown.

## What survives comparison

| Proposed claim | Assessment on a subjective 10-point scale | Why |
|---|---|---|
| A new YOLO version detects mesiodens | 2 | Direct predecessors across model generations. Change the research question before spending compute. |
| Full-jaw, multi-tooth detection using tiles | 4 | Broader coverage is useful but detection, counting, overlap problems and multi-tooth AI already appear in related studies. |
| Does assistance improve complete detection on consecutive OPGs? | 6 | A reader experiment at a fixed false-alarm burden could show clinical value beyond model accuracy. Requires sufficient positives and readers. |
| Can an OPG-only review flag predict an independently verified regional undercount? | 7 | The combination of a frozen initial interpretation, anatomically matched reference, additional-tooth endpoint and review budget is the strongest gap found. An empirical contribution even if no architecture changes. |
| Predict an optimal surgical route from historical procedures | Unsupported | One observed route per operation cannot establish comparative benefit. Study planning disagreement or plan changes if documented. |

These scores express judgment about differentiation, independent of feasibility. No priority claim is established.

## Closest challenges to the proposed contribution

- [Zheng et al.](https://doi.org/10.1016/j.jormas.2025.102293) compared Faster R-CNN and YOLOv8 with eight residents on 469 periapical images. Multiple-tooth detection and clinician comparison are established. The proposed unit is one covered region per patient on an actual panoramic image with a separate volumetric reference.
- [Makrygiannakis et al.](https://doi.org/10.1093/ejo/cjaf054) already compared AI and expert counts and identified weak supernumerary sensitivity. [Human observer research](https://pubmed.ncbi.nlm.nih.gov/21740473/) also found missed teeth. A difference between AI and human counts alone is insufficient. Compare both to an independently read CBCT.
- [A pediatric CBCT study](https://www.mdpi.com/2673-6373/1/2/6) illustrates four additional teeth missed on a panoramic view. [Katheria et al.](https://pubmed.ncbi.nlm.nih.gov/20836949/) compared modalities for diagnosis and planning. Demonstrating that CBCT can add information is established. Test whether the cases can be prioritized before CBCT information is available to the model.
- [Quantitative mesiodens localization](https://pmc.ncbi.nlm.nih.gov/articles/PMC3174464/) used a phantom and two views. [Impacted canine work](https://doi.org/10.1186/s12903-026-08470-9) uses paired panoramas and CBCT for positional prediction. The general idea of learning 3D position from 2D already exists. Distinguish side, distance to cortex and vertical position.
- [CBCT mesiodens AI](https://doi.org/10.1155/2023/4415970), [a nine-tooth case](https://doi.org/10.3390/diagnostics13233563), [a treatment planning case](https://doi.org/10.3390/children10050839) and [position-based surgical access research](https://www.sciencedirect.com/science/article/pii/S221255582200151X) limit claims about first use of 3D AI or surgical support. CBCT is a reference at evaluation here, unavailable to the predictor.
- Further overlap includes [Kuwada's impacted incisor-region work](https://doi.org/10.1016/j.oooo.2020.04.813), [occlusal classification](https://www.sciencedirect.com/science/article/pii/S1991790225004817), [medical vs generic pretraining](https://doi.org/10.1007/s10278-024-01204-9), [pediatric charting](https://doi.org/10.3290/j.ijcd.b4200863), [multi-condition CBCT analysis](https://doi.org/10.1007/s10278-025-01595-3) and [panoramic report generation](https://doi.org/10.1007/s10278-026-01880-9). These are useful comparators or surrounding applications. None of the accessible descriptions established the proposed end-to-end evaluation.

## Comparison with all 19 original references

Numbers follow the [original bibliography](lit-review.md#references). No shared KMC cohort was established. Dataset entries below identify the population or imaging design that determines comparability.

| Ref | Relationship | Method and data | Boundary of overlap |
|---|---|---|---|
| 1 Uzel | Direct | YOLOv8, 140 annotated pediatric OPGs | Classification and segmentation already combined. Evaluate complete counts separately. |
| 2 Hartman | Direct | YOLO11, balanced anterior OPGs | Strong in-region comparator. Negative-region labeling differs from empty detections. |
| 3 Makrygiannakis | Direct | Commercial AI, 150 selected OPGs | Count comparison precedes us. Add independent reference and prospective-style review ranking. |
| 4 Kim H | Direct | U-Net, enriched pediatric test | Masks and expert comparison overlap. Missing additional teeth is a separate endpoint. |
| 5 Kim J | Direct | Automated anterior region selection | Cropping alone adds little. Evaluate effect on missed cases. |
| 6 Mine | Partial | Transfer learning, mixed dentition | Presence alone cannot measure complete detection. |
| 7 Hayashi-Sakai | Partial | Lightweight classification on OPGs | Efficiency is a baseline option. |
| 8 Sivari Resul | Partial | Transformer, 1,170 pediatric OPGs | Architecture and clinician comparison already explored. |
| 9 Kong | Complementary | CBCT and approaches in 625 children | Anatomical associations already studied. |
| 10 Hu | Complementary | Mixed-dentition CBCT segmentation | Potential annotation aid requiring expert review. |
| 11 Yu | Foundational | Review of impacted teeth | Generalization and standardization gaps motivate evaluation. |
| 12 Jeon | Partial | Periapical model comparison | Different field of view. |
| 13 Okazaki | Partial | Multiclass anomaly classification | Handling multiple anomaly types is established. |
| 14 Ceraulo | Foundational | Surgical evidence review | Limited comparative outcomes constrain optimization. |
| 15 Zhang | Complementary | Pediatric OPG disease datasets | Pretraining resource, no verified target labels. |
| 16 Wang | Complementary | Surgical aid, randomized single-tooth cases | A decision aid already exists. Compare against it before claiming benefit. |
| 17 Ha | Direct | YOLOv3, multiple dentition stages and external testing | Stage analysis and external validation already exist. |
| 18 Ahn | Partial | Balanced pediatric classifier | Presence baseline only. |
| 19 Dai | Direct | One-stage panoramic localization | End-to-end localization already done. |

## Search audit and limits

The [36-record Europe PMC screen](search-screen.csv) used title/abstract fields for each term in both groups, joined by AND. Terms within each group were joined by OR.

- mesiodens, "supernumerary teeth", "supernumerary tooth", hyperdontia
- "deep learning", "artificial intelligence", YOLO*, "machine learning", "neural network", "automated detection"

Supplementary web searches covered multiple teeth, undercount, missed findings, superimposition, observer agreement, extra teeth on CBCT, labial/palatal prediction, surgical difficulty, access, reader assistance, referral and uncertainty. Searches included Indian cohorts, Chinese and Korean terms and targeted preprint and patent domains. These searches overlap the original 19 and cannot be added to obtain a unique study total. Some comparisons rely on abstracts or indexed extracts. No exhaustive patent, paywalled database or trial-registry review was performed.

Before registration, rerun with citation tracking for Zheng, Makrygiannakis and the pediatric CBCT report. If a study already validates an OPG-only ranking of same-region CBCT undercounts at fixed review capacity, frame KMC as independent replication and test incremental reader benefit. If paired data are scarce, follow the [fallback plan](refined-idea.md).
