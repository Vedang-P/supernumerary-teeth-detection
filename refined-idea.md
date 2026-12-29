# KMC study plan | Which panoramic readings miss an additional tooth?

## Problem statement

In patients who already underwent both exams, can an OPG and an initial reader's assessment identify where that reader counted fewer supernumerary teeth than independent CBCT review confirms? The output prioritizes a second human review. Its value for ordering imaging or directing surgery is untested.

## Proposed approach

**Stage 0.** Obtain [aggregate counts](kmc/feasibility-counts.csv), then test linkage and annotation on the [pilot](kmc/data-request.md). Freeze definitions and register the analysis before testing. No additional exposure is needed. Keep pilot cases in development only.

**Stage 1.** Enroll consecutive eligible paired patients independent of findings. Use the earliest eligible real OPG followed within a proposed 90 days by clinically obtained CBCT, no intervening relevant treatment, and complete canine-to-canine anterior maxillary coverage. Repeat at 30 days as a sensitivity analysis. Record exclusions and indications. Analyze other regions separately if covered. Keep a parallel consecutive all-OPG cohort for visible tooth detection. Record why patients did or did not undergo CBCT when available.

**Stage 2.** Randomly assign a designated initial clinician per patient, balancing experience. Lock the OPG-only count, confidence and marks without reports, CBCT or knowledge of case enrichment where feasible. Mix paired and unpaired OPGs in reading batches. A second reader independently reviews a subset. Two independent volume readers blinded to the OPG result count teeth in the same region and adjudicate disagreements. After locking counts, match teeth across modalities and classify visibility. Include documented zero counts. Report uncertain and unevaluable cases separately. Do not infer zero from silence in reports.

**Primary event** = CBCT count greater than initial reader count. Evaluate all eligible pairs. Separately report 0 to any, 1 to multiple, larger increases and overcounts. Equal counts can hide a false alarm offsetting a miss, so include unmatched confirmed teeth as a secondary outcome. Unlocalizable teeth contribute to regional counts but have no fabricated pixel targets.

## What could be new

Test whether residual image evidence adds information beyond a clinician's own uncertainty. For example, two candidate boxes may overlap so strongly that standard suppression removes one. Retain the strongest discarded score and compare it with the score of the next retained candidate. Check whether these features recover true additional teeth or simply duplicate detections. This is a testable hypothesis, not a validated mechanism.

## Key assumptions and feasibility

| Archive result | Study to run |
|---|---|
| Few linked scans or no reliable regional counts | Full-OPG visible-tooth detection with adjudicated readings. Restrict claims to mesiodens if other sites are sparse. |
| Matched volumes but rare undercounts | Estimate discordance with intervals and describe visibility. Test a prespecified simple ranking descriptively. Defer model fitting. |
| Enough events for development and a later test | Compare a small risk model against reader confidence and detector-only ranking. |
| Reports only | Analyze explicit regional counts separately. Avoid millimeter regression and whole-jaw negative labels. |
| Plans and outcomes available | Describe plan changes and reasons in documented cases. Avoid causal claims about routes. |

Size the study by **undercount events**, not total OPGs. At assumed 80% event capture, about 62 independent test events give roughly ±10 percentage points by a normal approximation (1.96² × 0.8 × 0.2 / 0.10²). At a hypothetical 10% event rate this implies about 620 paired test patients alone. This illustration does not power a comparison. Estimate frequency from consecutive pairs, never the enriched pilot. Simulate paired differences using observed ranking discordance, reader clustering and a clinician-agreed minimum benefit. Size development separately using learning curves and feature count. If precision is inadequate, report exploratory estimates and seek another site.

## Evaluation plan

1. Split by patient before cropping. Reserve a later period or separate site. Use only development data for calibration, tuning and feature selection. Keep all visits together. Do not feed CBCT metadata, referral, subsequent reports or procedure information to the model.
2. Train a small pretrained YOLO11 detector on adjudicated visible OPG marks. Compare full resolution with overlapping tiles, then dental pretraining under matched budgets. Generate out-of-fold detector scores for training the risk model.
3. Compare random review, low reader confidence first, detector count exceeding reader count, and a regularized logistic model adding retained and suppressed candidate scores to reader count and confidence. Prespecify tie breaking. Remove each feature family in turn. Reject complexity if it fails to improve held-out review yield.
4. Primary metric is the fraction of undercount patients captured in the highest-ranked 20% of eligible pairs. Agree capacity with KMC before locking it. Compare with confidence alone at equal workload. Report absolute difference, patient-bootstrap 95% intervals, yield per 100 reviews, missed events, calibration and 10% and 30% budgets. Report per-reader results and interreader count agreement. A flag alone does not prove correction.
5. For visible full-jaw detection use one-to-one matching at IoU 0.5, recall at a validation target of 0.25 false positives per image, achieved test burden, complete detection among positives and exact counts. Show results by site, dentition, multiplicity, overlap and quality with denominators. Keep enriched and consecutive results separate.
6. If feasible, randomize second readers to see flags and candidate marks or review unaided at the same workload. Balance cases across readers without repeating a case for one reader. Compare corrected undercounts, new false alarms and time against the locked reference, accounting for patient and reader effects.

## Risks and follow-up

Paired patients are selected for imaging. Report referral indications and compare with the broader OPG population. Never extrapolate the paired rate to routine screening. A negative finding may mean available OPG evidence is insufficient. A reader's error can also vary with experience.

For depth, first test repeatability of a proposed shortest 3D distance from crown surface to each outer cortical surface in a defined region, with separate side labels and explicit handling of incomplete cortex. KMC radiology should ratify landmarks. Compare error against observer disagreement and a location-specific median. For surgery, distinguish access from outcome and record follow-up. Neither extension belongs in the primary endpoint.

## Next actions

KMC provides aggregate availability and identifies readers. The research team maps the approved pilot, audits linkage and disagreement, and returns a feasibility table before selecting the branch and finalizing the statistical plan.
