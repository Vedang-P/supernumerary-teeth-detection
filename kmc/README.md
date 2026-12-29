# KMC collection guide

Send the [two-page request](KMC-data-request.pdf) and [aggregate response sheet](feasibility-counts.csv) first. Use the [editable request](data-request.md) for revisions. Only the research team needs to map records to the optional [CSV headers](templates). Completed records stay in approved clinical storage.

## How the tables link

- **images** uses one row per study. Codes for patient and image must be unique across sites. OPG and CBCT have separate IDs. Day zero is the patient's index OPG. Use patient orientation. Record reconstructed views separately and exclude them from the real OPG analysis. Sampling groups distinguish consecutive and enriched recruitment.
- **readings** uses one row per image, reader, session and region. Record a whole-image read plus the predefined regions before revealing CBCT. Sessions include unaided, assisted and adjudicated. Use a numeric count including zero, or unknown for unevaluable regions. Use low, medium or high confidence. Retain disagreements.
- **marks** records individual suspected teeth, even false alarms. Use globally unique mark IDs. Boxes use top-left x,y and width,height in original image pixels. Zero readings have no marks. Readings and marks must reconcile for evaluable regions.
- **pairs** uses a unique pair ID per OPG, CBCT and region. Define boundaries before reading, including how to assign midline and boundary teeth. Start with the anterior maxilla from canine to canine. Count only fully covered regions for the primary comparison. Record partial coverage as unknown for region count. Distinguish direct volume review from a report.
- **teeth** uses one consensus row per tooth at the index visit. Use globally unique tooth IDs. Pair ID may be absent. Evidence may include OPG consensus, CBCT, operative confirmation or follow-up. Use confirmed, probable or unresolved. Side is patient left, right or midline. FDI refers to a neighbor. Derive laterality from the set of teeth. Record visible, retrospectively visible, unlocalizable or uncertain after comparison.
- **matches** links each reference tooth to each reader session via a mark ID or a blank for missed teeth. Use matched, missed or ambiguous. Unmatched marks remain available for false-positive analysis. Do not force a one-to-one match when two teeth project together.
- **operations** uses one row per procedure. Use **treated_teeth** for the many-to-many link. Plans and actual routes can include labial, buccal, palatal, lingual, combined or other. Record the source of any inferred change separately or leave unknown. Never duplicate duration across teeth for analysis.

Use unknown for unavailable values and NA for inapplicable fields. No names, hospital numbers, exact dates or free-text identifiers. For optional distances, oral refers to palatal or lingual cortex. Freeze a measurement protocol with radiology before filling those columns. Keep repeat measurements in separate reader-specific copies keyed by tooth ID.
