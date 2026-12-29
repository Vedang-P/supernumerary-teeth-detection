# Supernumerary Teeth Detection and Clinical Support

## Purpose and recommendation

We propose starting with detection and localization of supernumerary teeth on panoramic dental X-rays (OPGs), using established models as baselines and KMC's clinical data for evaluation. An adult-focused study covering both jaws, including posterior sites and multiple teeth, is a candidate direction if KMC has sufficient cases. If enough paired OPG and existing cone-beam CT (CBCT) scans are available, we can study whether OPG-based review can flag patients whose initial tooth count is lower than an independently verified CBCT count. Anatomical position and surgical support are further possibilities, subject to the available clinical data.

A supernumerary tooth is an extra tooth. Mesiodens is a type of extra tooth near the upper midline. OPG is a two-dimensional panoramic X-ray; CBCT provides three-dimensional information over the region scanned. CBCT has already been used to confirm mesiodens in prior AI research, so the use of CBCT alone is not a new contribution [1].

## Existing research and reported evaluations

The figures below are reference points, not a common leaderboard. Studies use different datasets, tasks, evaluation units and patient populations. A numerical difference across studies does not establish that one model is better.

| Study and task | Data and method | Reported result | Relevance and limitation |
| --- | --- | --- | --- |
| [1] Ha et al., 2021 | Mesiodens detection; 612 training patients, 130 internal and 118 external test images; YOLOv3. | External accuracy 89.8%, sensitivity 87.9%, specificity 91.7%. | External testing is a useful precedent. Multiple mesiodens were excluded. CBCT was used to confirm mesiodens in the test images. |
| [2] Kim et al., 2024 | Pediatric mesiodens segmentation; 850 OPGs including 100 test images; U-Net. | Diagnostic accuracy 91–92%, F1 94–95%; Dice and Jaccard above 90% as reported. | A segmentation comparison for the upper anterior region. Different tasks and test data limit direct comparison. |
| [3] Hartman et al., 2026 | 480 pediatric OPGs, balanced positive/negative; anterior maxillary region; YOLOv11. | YOLOv11l inference precision 99.11%, recall 94.57%, F1 96.78%. | A recent comparator for mesiodens. The cohort and anatomical scope differ from full-jaw detection. |
| [4] Uzel et al., 2025 | 140 annotated pediatric images selected from a larger screened collection; YOLOv8 classification and segmentation. | 100% classification accuracy on small test sets; 38% segmentation recall on a seven-image test set. | Illustrates that classification and segmentation can yield different results. The very small test makes the recall estimate uncertain. |
| [5] Makrygiannakis et al., 2025 | 150 selected OPGs, including 50 supernumerary cases; commercial Diagnocat system. | Supernumerary sensitivity 43.9% versus expert assessment. | Highlights missed findings in a selected cohort. It is not directly comparable to the other research models. |
| [6] Zheng et al., 2025 | 469 periapical radiographs; Faster R-CNN and YOLOv8 compared with dental residents. | YOLOv8 had higher precision and average precision than Faster R-CNN. | Multiple-tooth AI detection and human comparison have already been studied. Periapical radiographs show a smaller region than OPGs. |

**Evaluation terms.** Sensitivity or recall measures how many true findings are detected. Precision measures how many detected findings are correct. F1 combines precision and recall. Dice and Jaccard measure the overlap of a predicted outline with a reference outline. These metrics describe different tasks and are not interchangeable.

For KMC, the primary detection comparison should use the same held-out patients for every model and report tooth-level recall, false positives per image and the proportion of positive patients for whom all extra teeth were found. Image-level sensitivity and specificity should also be reported. Confidence intervals and results for multiple teeth, jaw region and dentition stage should accompany the estimates where sample sizes permit.

## Public datasets

Counts refer to entire datasets, not confirmed supernumerary cases. Access, current files and reuse rights should be checked before downloading or training. No public dataset was downloaded or independently audited for this briefing.

| Resource | Data and possible use | Benefits | Limits and access |
| --- | --- | --- | --- |
| [7] Dual-labeled dental dataset | OPGs with individual-tooth masks, numbering and tooth-state labels. Published numbering scheme includes class 91 for supernumerary teeth. The paper describes 2,000 self-collected OPGs; a later analysis reports 2,066 publicly available samples. | Strong candidate for tooth segmentation and investigating class-91 labels. | The actual number of positive patients and teeth remains unverified. Primary and mixed dentition were excluded in the published study. Inspect the files and current licence. |
| [8] Merigrad dataset teeth | Roboflow listing shows 4,684 images and instance segmentation classes including mesiodens. | Potential task-specific masks. Listing advertises CC BY 4.0. | Positive count, modality, source, annotation quality and underlying rights unverified. Direct access was previously blocked. |
| [9] Tespit Teeth | Roboflow listing showed 742 images and a supernumerary-tooth class. | Potential task-specific detection examples. Listing advertises CC BY 4.0. | Positive count, modality, annotation completeness and rights unverified. Direct access was previously blocked. |
| [10] DENTEX | OPG groups with quadrant, tooth-numbering and diagnosis annotations. | Useful for tooth localization and dental-domain pretraining. Public train, validation and test archives. | Its four stated diagnosis classes do not include supernumerary teeth. The repository describes CC BY-NC-SA 4.0 for the data. |
| [11] Children's dental panoramic dataset | Pediatric OPGs for disease detection and caries segmentation, with additional pediatric and adult images for segmentation. | Pediatric imaging and segmentation workflow; downloadable models are listed separately. | Pediatric cohort is small. Individual supernumerary labels have not been verified. |
| [12] Tufts Dental Database | 1,000 OPGs with tooth masks, abnormality information and expert eye-tracking material. | General tooth segmentation and anatomical context. | Original paper describes request-based access. A relevant supernumerary class and current terms have not been verified. |
| [13] PanoraDent | 1,295 adult OPGs from two hospitals, with boxes and tooth-level findings. | Dental detection pretraining and challenging examples involving missing teeth. CC BY 4.0. | Target classes listed do not include supernumerary teeth. Adult data; some tooth-level findings derive from automatic matching. |
| [14] ToothPix | Reported 8,655 OPGs with tooth-level annotations. | Potential large-scale tooth segmentation pretraining. | Reported restricted access with an application and data-use agreement. Supernumerary labels unverified. |

Public dental data can teach a model general anatomical features. They cannot automatically be treated as negative examples for supernumerary detection when that class was not annotated. Before reuse, check individual-tooth labels, patient overlap, source permissions and the licence. Evaluate whether dental pretraining improves the same baseline on the same KMC test set.

No openly downloadable cohort was verified for this briefing that links OPG, tooth-level CBCT reference, operative approach and outcomes for supernumerary teeth. [15] TSG-GCN is relevant CBCT segmentation code, but its instructions expect users to prepare data; it does not establish such a paired cohort.

## Proposed directions for KMC

Many AI studies reviewed focus on pediatric mesiodens. Adult full-jaw OPG detection, including posterior and lower-jaw extra teeth, appears less represented in this search and merits further study. This is a provisional assessment, not a systematic count or a claim that no prior work exists. Kuwada et al. studied patients with fully erupted incisors in the upper incisor region [16], and AI detection of extra teeth in different jaw regions has also been studied on CBCT [17].

An adult-focused study requires enough confirmed positive patients in each intended jaw and region, not merely a large total image count. If KMC has too few adult lower-jaw or posterior cases, include children and adults where available and report age and dentition groups separately, or restrict the primary claim to the adequately represented population and region. Rare subgroups should be described with denominators and uncertainty.

| Direction | Research question | Data required | Assessment |
| --- | --- | --- | --- |
| Full-jaw detection | Can an adult-focused model find extra teeth across both jaws, including posterior, multiple and overlapping teeth? | Adult positive and reviewed negative OPGs, with a box for each visible extra tooth; retain younger cases for a possible broader study. | Practical first study. Its contribution depends on case diversity, comparisons and results. |
| OPG undercount | Can an OPG-only system flag cases where a blinded OPG count is lower than the independently assessed CBCT count in the same region? | Linked scans, known CBCT coverage and timing, initial OPG-only reading and separate CBCT review. | Distinctive candidate if enough undercount events exist. CBCT use and multiple-tooth detection already have precedents, so no first claim is made. |
| Position and surgical support | What anatomical position or clinically useful information can be estimated from OPGs? | Paired scans, agreed 3D measurement protocol and, for surgery, preoperative plans, actual route and follow-up. | An exploratory extension. Historical routes alone do not prove which approach is optimal. |

A CBCT-confirmed tooth may not be localizable on an OPG. Record visible, retrospectively visible, unlocalizable and uncertain findings separately, with clinicians deciding the protocol. The model should not be trained on guessed boxes.

## Data request and working targets

Ask KMC for availability counts first. These are planning targets, not statistically established minimums. The required sample size depends on the research question, the number of events and the desired precision.

| Data | Working target | Purpose |
| --- | --- | --- |
| Positive OPGs | Aim for 250 or more unique positive patients across available ages; ideally 500+ if available. Report adult cases separately. | Train and evaluate detection. |
| Reviewed negative OPGs | Aim for 250 or more unique reviewed negative patients across available ages; ideally 500+ if available. Report adult cases separately. | Estimate false alarms and negative performance. |
| Adult location breakdown | Request all available; separately count upper and lower jaw, anterior and posterior sites, including midline. | Establish whether a full-jaw adult study is feasible; no validated per-region minimum is set. |
| Multiple extra teeth | All available, with 30+ as an initial working target. | Analyze missed, overlapping and multiple findings. |
| Existing paired OPG and CBCT | All available; first determine whether 100+ eligible pairs exist. | Assess feasibility of CBCT-confirmed count and position studies. Undercount-event frequency, coverage and selection determine the final sample requirement. |
| Surgical records | All available for linked patients. | Assess feasibility of a later planning study. |
| Later or consecutive cases | Preserve a separate group where available. | More realistic evaluation on patients from the intended clinical setting. |

Groups can overlap. Ask for original de-identified OPGs, a matching image-level spreadsheet, each visible tooth's location and a clinician-reviewed annotation. For paired cases, request the existing CBCT, coverage, scan interval, intervening treatment and prior OPG interpretation where available. For surgical cases, ask for recorded plans, approach, reason, outcome and follow-up. Use institutionally approved data handling. The pilot of 20–30 patients helps test linkage and annotation; it is not sufficient to establish clinical performance.

## Proposed plan

1. **Feasibility and pilot.** Obtain case counts by age, dentition, jaw, location and multiplicity; review an approved sample, agree on labels and determine whether paired scans and reader assessments can be linked.
2. **Baseline.** Split by patient, hold out a later or separate test cohort where feasible, and train an established detector. Compare a general pretrained model with dental-domain pretraining using the same splits.
3. **Error analysis.** Compare a full-image baseline with high-resolution regional processing. Inspect missed and falsely detected teeth by multiplicity, dentition stage, image quality and location.
4. **Select contribution.** If paired cases include enough undercounts, evaluate an OPG-only review flag against clinician confidence and simple detector-based rules at a fixed review workload. Otherwise prioritize detection and reader evaluation.
5. **Extensions.** Define CBCT position measurements with clinicians and assess available surgical records. Further validation is required before clinical use.

## References and dataset links

[1] Ha et al. (2021), [Automatic detection of mesiodens on panoramic radiographs using artificial intelligence](https://doi.org/10.1038/s41598-021-02571-x).  
[2] Kim et al. (2024), [Image segmentation of impacted mesiodens using deep learning](https://doi.org/10.22514/jocpd.2024.059).  
[3] Hartman et al. (2026), [Generalizability of YOLOv11 models for mesiodens detection](https://doi.org/10.1186/s12903-026-07713-z).  
[4] Uzel et al. (2025), [Deep learning-based automated detection of supernumerary teeth](https://doi.org/10.1371/journal.pone.0335845).  
[5] Makrygiannakis et al. (2025), [Diagnostic accuracy of AI software](https://doi.org/10.1093/ejo/cjaf054).  
[6] Zheng et al. (2025), [Recognition of multiple supernumerary teeth](https://doi.org/10.1016/j.jormas.2025.102293).  
[7] [Dual-labeled dataset](https://www.kaggle.com/datasets/zwbzwb12341234/a-dual-labeled-dataset); [dataset paper](https://pmc.ncbi.nlm.nih.gov/articles/PMC11465503/).  
[8] [Merigrad dataset teeth](https://universe.roboflow.com/merigrad-axwqk/dataset-teeth).  
[9] [Tespit Teeth](https://universe.roboflow.com/last-solkv/tespit-teeth).  
[10] [DENTEX repository and licence](https://github.com/ibrahimethemhamamci/DENTEX).  
[11] [Children's dental panoramic dataset paper](https://doi.org/10.1038/s41597-023-02237-5); [data](https://doi.org/10.6084/m9.figshare.21621705.v1); [models](https://doi.org/10.6084/m9.figshare.22117004.v1).  
[12] [Tufts Dental Database](https://tdd.ece.tufts.edu/).  
[13] [PanoraDent](https://data.mendeley.com/datasets/2w8ppb94s4/1).  
[14] [ToothPix](https://doi.org/10.5281/zenodo.18439233).  
[15] [TSG-GCN repository](https://github.com/GaryNico517/TSG-GCN).

[16] Kuwada et al. (2020), [Deep learning systems for impacted supernumerary teeth in the maxillary incisor region](https://doi.org/10.1016/j.oooo.2020.04.813).

[17] Ari et al., [Evaluation of cone-beam computed tomography images with artificial intelligence](https://pmc.ncbi.nlm.nih.gov/articles/PMC13103123/).

## Direct dataset links

- Dual-labeled dental dataset: https://www.kaggle.com/datasets/zwbzwb12341234/a-dual-labeled-dataset
- Merigrad dataset teeth: https://universe.roboflow.com/merigrad-axwqk/dataset-teeth
- Tespit Teeth: https://universe.roboflow.com/last-solkv/tespit-teeth
- DENTEX archives: https://huggingface.co/datasets/ibrahimhamamci/DENTEX/tree/main/DENTEX
- Children's dental panoramic dataset: https://doi.org/10.6084/m9.figshare.21621705.v1
- Tufts Dental Database: https://tdd.ece.tufts.edu/
- PanoraDent: https://data.mendeley.com/datasets/2w8ppb94s4/1
- ToothPix: https://doi.org/10.5281/zenodo.18439233
