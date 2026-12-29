# Supernumerary Teeth Detection & Surgical Support

## KMC collaboration

[Professor briefing (PDF)](dataset_info_summary.pdf) | [Editable briefing](dataset_info_summary.md)

Start with the [two-page request](kmc/KMC-data-request.pdf) and [aggregate counts sheet](kmc/feasibility-counts.csv). The [collection guide](kmc/README.md) links the blank clinical templates.

The [novelty assessment](novelty-assessment.md) and [current study plan](refined-idea.md) refine the objectives below. The first decision depends on whether paired scans can support a study of missed additional teeth. See the [original literature review and datasets](lit-review.md) and [supplementary search screen](search-screen.csv).

## Objective

Develop supervised machine-learning models using panoramic dental X-rays to:

1. Detect the presence of supernumerary teeth and localize each tooth.
2. Investigate estimation of tooth depth within the jaw using suitable 3D ground truth.
3. Investigate suggestions for surgical approach direction as decision support for dentists, not as a replacement for clinical judgment.

Depth and approach prediction are research goals, not established capabilities. A panoramic image is a 2D projection; the reliability and feasibility of inferring depth or an appropriate surgical approach from it require validation against 3D imaging and clinical evidence. The approach used in a prior operation is not necessarily an optimal approach.

## Data requirements

### Images

- Full panoramic X-rays (OPG) in high-resolution DICOM or an uncompressed/lossless image format; retain the original acquisition when possible.
- Both positive cases (supernumerary teeth present) and negative cases.
- Cases spanning missing teeth (<28), typical adult counts (28–32), and counts >32, across ages and dentition stages. Tooth count alone does not establish whether a supernumerary tooth is present, particularly in mixed dentition or when teeth are missing.
- A target of 500–1,000+ cases. A spreadsheet alone is insufficient for image-model training.

### Structured clinical labels

For each image and/or tooth, as applicable:

- Number of supernumerary teeth.
- Quadrant: upper right, upper left, lower right, or lower left; jaw: maxilla or mandible.
- Tooth type: incisor, canine, premolar, or molar; FDI tooth number if available.
- Laterality: unilateral or bilateral.
- Status: erupted, impacted, or unerupted; confidence: confirmed or probable.
- Patient age, gender, and dentition stage (mixed or permanent).

### Localization annotations

- A bounding box or segmentation mask around each supernumerary tooth, in a standard format such as COCO JSON or YOLO, with coordinates tied to the corresponding image.
- Image-level records for negative cases as well as positive cases, so images without tooth rows are not mistaken for missing annotations.

### Depth and surgical data

- Operative notes for patients who have already undergone removal, including location, depth, approach direction used, outcome, duration, and anesthesia notes where available.
- CBCT scans or reports, where available, to establish 3D depth ground truth. Record how and from which anatomical reference each depth measurement was made.

### Metadata and documentation

- De-identified patient and file IDs, without names or other protected health information.
- The dental team's annotation protocol and labeling guidelines.
- Ethics/IRB approval and consent status for data sharing and research use.

## Proposed annotation template

One row per supernumerary tooth:

| Image ID | Age | Gender | Quadrant | Jaw | Tooth Type | FDI | Erupted/Impacted | Confirmed/Probable | BBox (x, y, w, h) | Depth (mm / source) | Surgical Approach | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |

Maintain a separate image-level record for every image, including negatives, and specify the bounding-box coordinate convention in the annotation protocol.

## Requested deliverables

- Raw images in a named folder.
- CSV or JSON labels matching image IDs.
- Signed data-sharing and ethics approval documentation.
- Optionally, an initial annotated sample of 20–30 cases to begin developing the data pipeline before the full dataset arrives. This sample is not sufficient to establish model performance.

This repository currently documents the project objective and data requirements; no images, labels, or trained models have been supplied here. Clinical data should be shared only through an approved access-controlled process, after appropriate de-identification and authorization.
