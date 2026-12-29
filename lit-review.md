# Supernumerary teeth on panoramic radiographs

**First KMC study.** Can a detector find every extra tooth across both jaws while keeping false alarms low enough for a dentist to review? Start with a pretrained detector. Test whether dental pretraining and a second pass at higher resolution each reduce missed teeth. Reserve depth and surgical planning for linked cases with independent reference measurements.

This targeted review covers 19 papers identified through web searches, PubMed, Europe PMC and publisher records. Search terms included mesiodens, supernumerary teeth, hyperdontia, mixed dentition, panoramic localization, CBCT, depth and surgical access. The review includes abstract-level evidence and is not a systematic review. Reference numbers link to the bibliography below.

## What the evidence supports

| Study | What the researchers evaluated | Implication for KMC |
|---|---|---|
| Uzel et al. [1] | Of 2,000 pediatric OPGs screened, 140 were annotated. YOLOv8 achieved 100% binary accuracy on small evaluation sets but only 38% segmentation recall. The segmentation test contained seven images. | Count each missed tooth, including second teeth on images already flagged positive. The small test makes the recall estimate uncertain. |
| Hartman et al. [2] | 240 positive and 240 negative images, anterior maxilla. YOLO11l achieved 96.78% inference F1. Negative images had their own labeled anterior region. | Reproduce the anatomical scope separately. A two-class region task differs from finding extra teeth across a full OPG with empty negative images. |
| Ha et al. [17] | YOLOv3 across dentition stages. External accuracy on original images was 89.8%. Contrast enhancement did not improve results. | Preserve originals and measure performance by stage and scanner. |
| Dai et al. [19], Kim et al. [5] | One-stage localization and automatic anterior region selection offer two ways to handle small targets. | Compare a full image with a high-resolution second pass. An anterior crop alone excludes posterior and mandibular cases. |
| Kim et al. [4] | Segmentation study with 750 training and 100 test images, including 80 positives in the test set. | Use masks on a subset to assess whether their extra annotation cost improves detection. |
| Makrygiannakis et al. [3] | Commercial software tested on 50 controls, 50 missing-tooth cases and 50 supernumerary cases. | Include missing teeth as a deliberate challenge group. Total tooth count is an unreliable shortcut. |

Mesiodens refers to an extra tooth at the upper midline. Performance on that location cannot establish performance elsewhere. The classification literature covers balanced pediatric cohorts [18], early mixed dentition [6], lightweight networks [7], multiple anomalies [13] and a transformer trained on a study cohort of 1,170 OPGs [8]. These provide image-level comparisons. Periapical imaging [12] has a different field of view. A broader systematic review [11] highlights the need for standardized evaluation across sites.

## Public data and reusable models

| Resource | What is available | Best use and limits |
|---|---|---|
| [Zhang et al. images](https://doi.org/10.6084/m9.figshare.21621705.v1), [models](https://doi.org/10.6084/m9.figshare.22117004.v1), [supplement](https://doi.org/10.6084/m9.figshare.22495645.v1) [15] | Figshare API lists a 1.65 GB dental ZIP, 593 MB trained-model ZIP and 63 MB supplement, all marked CC0. | First choice for pediatric image adaptation. Caries and broader disease annotations do not establish tooth-specific supernumerary labels. Inspect model architecture before attempting weight transfer. |
| [DENTEX files](https://huggingface.co/datasets/ibrahimhamamci/DENTEX/tree/main/DENTEX) and [protocol](https://github.com/ibrahimethemhamamci/DENTEX) | Training, validation and test archives listed. The authors describe 693 quadrant, 634 enumeration and 1,005 diagnostic images. Data under CC BY-NC-SA 4.0. | Train a tooth locator or learn local anatomical context. Unlabeled extra teeth must not become presumed negatives. |
| [Tespit teeth](https://universe.roboflow.com/last-solkv/tespit-teeth) | Indexed listing shows 742 images, 59 classes including Supernumerary tooth, CC BY 4.0. | Candidate boxes only. |
| [Merigrad dataset teeth](https://universe.roboflow.com/merigrad-axwqk/dataset-teeth) | Indexed listing shows about 4,700 images, instance segmentation, mesiodens class, CC BY 4.0. | Candidate masks only. |
| [TSG-GCN](https://github.com/GaryNico517/TSG-GCN) | CBCT code assigns class 14 to extra teeth and expects user-prepared data. | Potential 3D comparator alongside Hu et al. [10]. No paired OPG reference set verified. |

The two Roboflow totals include every class. Direct access returned HTTP 403. Positive counts, modality, original sources, duplicate images, label quality and rights remain unverified. Before using either, count unique positive images and instances, check overlap across sources, and have KMC dentists review examples. Keep these data outside the clinical test set. Uzel et al. describe annotations and metadata available by author request [1]. I found no verified public release of their raw OPGs.

I checked file listings without downloading the full archives or running weights. The [DentexAI file listing](https://huggingface.co/beaunix/dentex-ai/tree/main) showed ONNX exports for numbering and lesions despite references to trainable weights in the model card. I could not verify a downloadable, trained full-jaw supernumerary detector.

## KMC pilot and model comparison

1. Ask for aggregate counts of unique patients, positives by jaw and location, multiple extra teeth, linked CBCTs and operations. Pilot 20–30 de-identified cases spanning positives, difficult negatives and different dentition stages. Use this pilot to refine labeling.
2. Record one image row per OPG, including reviewed negatives. Give each tooth a stable ID, original-pixel box, location including midline, status, certainty and confirmation source. Record whether a CBCT-confirmed tooth was visible on the OPG. Have two readers independently label a subset and adjudicate disagreements.
3. Split by patient before generating crops. Reserve a consecutive later cohort or a separate site for testing. Keep enriched training prevalence separate from clinical prevalence. If almost all positives are mesiodens, restrict the primary claim accordingly.
4. Compare the same small YOLO11 detector with generic initialization, dental pretraining, then overlapping high-resolution tiles plus the full image. Keep splits and training budgets fixed. Merge duplicate boxes. Inspect false alarms on tooth germs, retained primary teeth and impacted normal teeth.
5. Match predictions one-to-one at a prespecified IoU, initially 0.5. Compare tooth recall at a validation-selected threshold targeting 0.25 false positives per image. Report achieved test false alarms, patient-level sensitivity, specificity, all-teeth-found rate and patient-bootstrap confidence intervals. Treat the proposed operating point as provisional until clinician review.

## Depth and surgical planning

Kong et al. [9] related orientation to access in 625 children. Wang et al. [16] evaluated a structured surgical aid in 100 randomized single-mesiodens cases. Mean operative times were 31.87 versus 36.32 minutes, with no statistically significant complication difference. The surgical review [14] found limited comparative evidence. A historical operation records one choice and gives no outcome for alternative routes.

For existing paired scans, have KMC define the tooth landmark, cortical surface and measurement direction before labeling depth. Record side and millimeters separately, scan interval, intervening treatment and reader disagreement. Start with side classification, then compare millimeter error with a location-specific median baseline. Report absolute error and large misses separately. Check how patients selected for CBCT differ from the entire cohort.

For surgery, separate the preoperative recommendation, actual route, surgeon, duration, anesthesia, complications and follow-up. Compare clinician agreement with a simple anatomy-based aid first. Predicting a surgeon's choice cannot establish which approach yields the best outcome. I found no verified open cohort linking OPGs, tooth-level CBCT depth, surgical access and outcomes.

## References

1. Uzel İ et al. (2025). [Deep learning-based automated detection of supernumerary teeth in pediatric panoramic radiographs](https://doi.org/10.1371/journal.pone.0335845). *PloS one*.
2. Hartman H et al. (2026). [Generalizability of YOLOv11 models for mesiodens detection in pediatric panoramic radiographs](https://doi.org/10.1186/s12903-026-07713-z). *BMC oral health*.
3. Makrygiannakis MA et al. (2025). [Diagnostic accuracy of an artificial intelligence-based software in detecting supernumerary and congenitally missing teeth in panoramic radiographs](https://doi.org/10.1093/ejo/cjaf054). *European journal of orthodontics*.
4. Kim H et al. (2024). [Image segmentation of impacted mesiodens using deep learning](https://doi.org/10.22514/jocpd.2024.059). *The Journal of clinical pediatric dentistry*.
5. Kim J et al. (2022). [Deep learning-based identification of mesiodens using automatic maxillary anterior region estimation in panoramic radiography of children](https://doi.org/10.1259/dmfr.20210528). *Dento maxillo facial radiology*.
6. Mine Y et al. (2022). [Detecting the presence of supernumerary teeth during the early mixed dentition stage using deep learning algorithms: A pilot study](https://doi.org/10.1111/ipd.12946). *International journal of paediatric dentistry*.
7. Hayashi-Sakai S et al. (2025). [Deep learning with convolution neural network detecting mesiodens on panoramic radiographs: comparing four models](https://doi.org/10.1007/s10266-024-00980-8). *Odontology*.
8. Sivari Resul E et al. (2026). [Compact Involutional Transformer for Automated Detection of Pediatric Tooth Number Anomalies on Panoramic Radiographs](https://doi.org/10.1007/s10278-026-01887-2). *Journal of imaging informatics in medicine*.
9. Kong J et al. (2022). [Clinical Analysis of Approach Selection of Extraction of Maxillary Embedded Mesiodens in Children](https://doi.org/10.1155/2022/6517024). *Disease markers*.
10. Hu Y et al. (2024). [Fully automated method for three-dimensional segmentation and fine classification of mixed dentition in cone-beam computed tomography using deep learning](https://doi.org/10.1016/j.jdent.2024.105398). *Journal of dentistry*.
11. Yu L et al. (2026). [Artificial Intelligence assisted diagnosis of impacted teeth other than third molars: A systematic review](https://doi.org/10.1016/j.jdent.2026.106612). *Journal of dentistry*.
12. Jeon KJ et al. (2022). [Performance comparison of three deep learning models for impacted mesiodens detection on periapical radiographs](https://doi.org/10.1038/s41598-022-19753-w). *Scientific reports*.
13. Okazaki S et al. (2022). [Analysis of the feasibility of using deep learning for multiclass classification of dental anomalies on panoramic radiographs](https://doi.org/10.4012/dmj.2022-098). *Dental materials journal*.
14. Ceraulo S et al. (2026). [The Surgical Approach in the Treatment of the Mesiodens: A Systematic Review of the Literature with Narrative Synthesis](https://doi.org/10.3390/dj14110697). *Dentistry journal*.
15. Zhang Y et al. (2023). [Children's dental panoramic radiographs dataset for caries segmentation and dental disease detection](https://doi.org/10.1038/s41597-023-02237-5). *Scientific data*.
16. Wang ZY et al. (2024). [A New Surgical Assistance Aid for Mesiodens Extraction Based on the Ideal Approach](https://doi.org/10.1016/j.joms.2023.12.003). *Journal of oral and maxillofacial surgery : official journal of the American Association of Oral and Maxillofacial Surgeons*.
17. Ha EG et al. (2021). [Automatic detection of mesiodens on panoramic radiographs using artificial intelligence](https://doi.org/10.1038/s41598-021-02571-x). *Scientific reports*.
18. Ahn Y et al. (2021). [Automated Mesiodens Classification System Using Deep Learning on Panoramic Radiographs of Children](https://doi.org/10.3390/diagnostics11081477). *Diagnostics (Basel, Switzerland)*.
19. Dai Xiubin et al. (2023). [A one-stage deep learning method for fully automated mesiodens localization on panoramic radiographs](https://doi.org/10.1016/j.bspc.2022.104315). *Biomedical Signal Processing and Control*.
