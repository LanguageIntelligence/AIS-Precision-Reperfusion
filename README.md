# Data Quality-Aware Multimodal AI for Precision Reperfusion in Acute Ischemic Stroke

## Supplementary Evidence, Imaging Datasets, Clinical Trials, and Methodological Resources

**Companion to the Mini Review submitted to Frontiers in Medicine**

Jie Huang, Lu Chen, Wei Mo, Peng Wang, Dengfeng Yao, and Cheng Xu

**Initial evidence compilation:** November 26, 2026  
**Revised evidence and documentation:** December 26, 2026  
**Current documentation version:** v1.1.0

This repository organizes the evidence supporting the narrative Mini Review *Data Quality-Aware Multimodal Artificial Intelligence for Precision Reperfusion in Acute Ischemic Stroke*. Its purpose is to make the relationship between source studies, imaging resources, clinical measurements, model evaluation, and treatment decision-making traceable. The resources are intended for researchers working on acute ischemic stroke (AIS), intravenous thrombolysis (IVT), endovascular thrombectomy (EVT), medical imaging, multimodal AI, clinical decision support, and trustworthy healthcare AI.

The revised collection includes four principal imaging datasets, five clinical/implementation source studies used for supplementary extraction, 15 representative evidence-matrix entries, and the full 93-entry bibliography of the revised manuscript (including dataset records, clinical guidelines, methodological sources and reviews). These categories overlap; the counts are not additive and are not counts of independent patients. The materials contain published aggregate data and research documentation, not an assembled patient-level dataset or new clinical experiments.

## Contents

- [1. Supplementary data and repository structure](#1-supplementary-data-and-repository-structure)
- [2. Evidence identification and extraction](#2-evidence-identification-and-extraction)
- [3. Imaging datasets and source documentation](#3-imaging-datasets-and-source-documentation)
- [4. Clinical evidence and source cohorts](#4-clinical-evidence-and-source-cohorts)
- [5. Baseline characteristics, timing, and outcomes](#5-baseline-characteristics-timing-and-outcomes)
- [6. Multimodal AI evidence matrix](#6-multimodal-ai-evidence-matrix)
- [7. Decision-time data quality and validation](#7-decision-time-data-quality-and-validation)
- [8. Complete literature and resource register](#8-complete-literature-and-resource-register)
- [9. Reporting and translational evaluation](#9-reporting-and-translational-evaluation)
- [10. Source discrepancies and reproducibility](#10-source-discrepancies-and-reproducibility)
- [11. Version history and reuse](#11-version-history-and-reuse)

## 1. Supplementary data and repository structure

The five supplementary tables are distributed separately to allow selective downloading, independent version control and direct citation of each table. Their identifiers correspond to the revised manuscript.

| Table | Download | Main contents | Source IDs |
|---|---|---|---|
| S1 | [Supplementary_Table_S1.xlsx](Supplementary_Table_S1.xlsx) | Clinical cohorts and imaging resources: populations, partitions, modalities, reference labels, outcome availability and access conditions | D1–D4, C1–C5 |
| S2 | [Supplementary_Table_S2.xlsx](Supplementary_Table_S2.xlsx) | Baseline characteristics: age, neurological severity, clinical risk factors, laboratory results, medications and prestroke disability | D1, C1, C4 |
| S3 | [Supplementary_Table_S3.xlsx](Supplementary_Table_S3.xlsx) | Treatment selection windows, workflow timestamps, imaging criteria and reference-label timing | D1, D3–D4, C1–C4 |
| S4 | [Supplementary_Table_S4.xlsx](Supplementary_Table_S4.xlsx) | Data partitions, annotation agreement, acquisition properties, data availability and the resource-by-quality-domain matrix | D1–D4 |
| S5 | [Supplementary_Table_S5.xlsx](Supplementary_Table_S5.xlsx) | Clinical outcomes, primary and secondary endpoints, safety, implementation analysis and reported versus recalculated registry rates | D1, C1–C5 |

Each Excel file contains one worksheet with its own source notes. The table titles, source IDs, units, population definitions, and assessment times remain aligned with the manuscript. The five files should be read together when interpreting how a model's data inputs relate to clinical decision timing.

## 2. Evidence identification and extraction

### 2.1 Scope and search approach

This work is a **focused narrative Mini Review**, not a systematic review, meta-analysis or registry of every study in the field. Literature identification drew on PubMed, Web of Science, Google Scholar, published reviews, primary studies, and dataset documentation. The revised manuscript cites literature from 2015–2026, with targeted checks and supplementary searches on December 26, 2026.

Core search concepts included:

| Topic | Illustrative search terms |
|---|---|
| Clinical condition | acute ischemic stroke, large-vessel occlusion, medium-vessel occlusion, distal-vessel occlusion |
| Reperfusion | intravenous thrombolysis, tenecteplase, alteplase, endovascular thrombectomy, bridging therapy, adjunctive intra-arterial therapy |
| Imaging | NCCT, CTA, CTP, DWI, ADC, FLAIR, infarct core, penumbra, reference labels |
| Multimodal AI | multimodal fusion, deep learning, clinical metadata, decision support, large language model |
| Data quality | completeness, acquisition protocol, temporal validity, missing predictors, representativeness, reference-label agreement |
| Clinical inference | outcome prediction, treatment-related risk, heterogeneous treatment effect, clinical utility, prospective validation |

Studies were selected for relevance to defined reperfusion populations, decision timing, data modalities, treatment comparisons, endpoints or validation design. Primary reports and dataset documentation are linked when available. The cited publications and datasets illustrate the evidence framework, rather than establish an exhaustive count of the research field.

### 2.2 Study selection and evidence assessment

- Jie Huang selected the studies.
- Wei Mo assigned descriptive evidence codes in the manuscript's Table 1.
- Lu Chen checked the evidence ratings.
- Coding describes what a study reports or evaluates. It is not a formal risk-of-bias rating, independent duplicate-review procedure, or graded certainty-of-evidence system.
- Numerical data retain their original units, study arms, analysis populations and assessment times. When an available denominator differs from the enrolled population, the available denominator is retained.
- Recalculations are labelled as derived values and kept apart from original published values.
- Where study design or data availability is not sufficiently established, the relevant evidence feature remains unconfirmed rather than inferred.

The full bibliography in Section 8 is a register of the revised manuscript's cited items. The presence of an item in the bibliography does not imply patient-level access, exhaustive full-text verification, independent external validation, or clinical effectiveness.

## 3. Imaging datasets and source documentation

### 3.1 Main imaging resource catalogue

| ID / resource | Cohort and official partition | Imaging and clinical variables | Reference target and intended research scope | Access and original source |
|---|---|---|---|---|
| D1 — ISLES'24 | 245 cases, 149 public training and 96 hidden test; two centers | Hyperacute NCCT, CTA, 4D CTP; follow-up DWI/ADC/FLAIR; demographic, clinical, laboratory, workflow and outcome fields | Final infarct and vessel-related labels; post-intervention MRI is reference information, not a pretreatment feature | [2026 published paper](https://doi.org/10.1148/ryai.250603); [challenge](https://isles-24.grand-challenge.org/); [Zenodo dataset DOI](https://doi.org/10.5281/zenodo.16731717); [download version](https://zenodo.org/records/16748089) |
| D2 — ISLES'22 | 400 cases, 250 public training and 150 hidden test; three centers | Acute/subacute MRI (DWI, ADC, FLAIR), scanner information | Expert-annotated ischemic lesion masks; MRI segmentation rather than a standardized reperfusion-treatment/outcome comparison | [Scientific Data paper](https://doi.org/10.1038/s41597-022-01875-5); [Zenodo training data](https://zenodo.org/records/7153326) |
| D3 — AISD | 397 NCCT cases, 345 development and 52 test | NCCT acquired within 24 hours of onset; DWI reference acquired within 24 hours after CT | NCCT lesion annotations guided by later DWI; five source label categories; no standardized baseline/outcome table reported | [Original repository and data terms](https://github.com/GriffinLiang/AISD); [MICCAI paper](https://hub.hku.hk/handle/10722/316290) |
| D4 — CPAISD | 112 NCCT studies, 92 training / 10 validation / 10 test; one center | NCCT DICOM/arrays; clinical metadata schema including NIHSS, onset time, DSA and lethality | Manual core/penumbra contours on CT; field schema alone does not establish completeness or physiological tissue viability | [Zenodo v1](https://doi.org/10.5281/zenodo.10892316); CC BY 4.0 according to record |

Access to the original data is subject to the providers' terms. The ISLES'24 public training release is identified using the standard licence name CC BY-NC-SA 4.0, while test data remain held out. AISD's original repository describes non-commercial access conditions. No original raw scans, patient identifiers, segmentation masks or source articles are redistributed here.

### 3.2 Dataset-specific usage constraints

| Resource | Key information documented in supplementary tables | Important consequence |
|---|---|---|
| ISLES'24 | Follow-up MRI 2–9 days after intervention; published selection after successful reperfusion; mTICI grades available for 147 of 245 cases | Reference MRI may be a training target. Its pixels and derived infarct measures cannot be treated as available before intervention. Missing grades do not establish failed reperfusion. |
| ISLES'24 / ISLES'22 | 46 shared patients with DWI/ADC; ISLES'24 final infarct masks use an ISLES'22 ensemble followed by manual review/revision | The two releases cannot automatically be treated as independent external cohorts. Shared model and reference-label provenance may create circularity. |
| ISLES'24 | Released clinical time/laboratory values include ±5% privacy perturbation | Timing analyses inherit imprecision; do not infer exact unperturbed clinical timestamps. |
| ISLES'22 | Reference-versus-external-rater and between-rater segmentation agreement | A label agreement metric is not a model's treatment benefit or clinical utility; values are not ISLES'24 label-agreement estimates. |
| AISD | 5-mm NCCT slices, later DWI reference, supplemented missing DICOM files, distinct source categories | Model validation must retain patient/scan-level units, explicitly document label mapping and consider lesion evolution and acquisition limitations. |
| CPAISD | 8,376 training, 980 validation and 809 test slices; 112 imaging studies | Slices are not independent patients. Clinical field completeness, mortality time and perfusion-validated tissue viability are not inferred from the schema or contour names. |

### 3.3 ISLES'22 label-agreement measurements

These published examples illustrate how uncertainty in the reference affects model evaluation; the values concern ISLES'22 only. See S4 and the [dataset paper](https://doi.org/10.1038/s41597-022-01875-5).

| Comparison | Dice, mean ± SD | Dice range | Absolute volume difference, mean ± SD (mL) |
|---|---:|---:|---:|
| Reference vs external rater II | 0.90 ± 0.09 | 0.69–0.98 | 2.37 ± 2.59 |
| Reference vs external rater III | 0.86 ± 0.13 | 0.61–0.98 | 6.56 ± 13.37 |
| External rater II vs III | 0.83 ± 0.12 | 0.57–0.98 | 7.22 ± 11.32 |

The complete ranges and notes are included in [S4](Supplementary_Table_S4.xlsx). Differences between rater measurements, spatial agreement, and clinical decision reliability should not be conflated.

## 4. Clinical evidence and source cohorts

### 4.1 Five studies with structured supplementary extraction

| ID / study | Design and population | Principal comparison / scope | Endpoint context | Original report |
|---|---|---|---|---|
| C1 — DEFUSE 3 | RCT; 182 participants, 92 EVT / 90 medical; 38 centers; imaging-selected anterior LVO | EVT plus standard medical treatment versus standard medical treatment; 6–16 h from last known well | 90-day mRS distribution and functional independence; early safety and imaging endpoints | [NEJM 2018](https://doi.org/10.1056/NEJMoa1713973) |
| C2 — WAKE-UP | RCT; 503 randomized, 254 alteplase / 249 placebo; unknown-onset stroke | MRI DWI–FLAIR mismatch-selected IVT; planned thrombectomy excluded | 90-day mRS 0–1; mortality and sICH; outcome-specific denominators | [NEJM 2018](https://doi.org/10.1056/NEJMoa1804355) |
| C3 — ESCAPE-MeVO | RCT; 530 randomized, 255 EVT / 275 usual care; selected MeVO within 12 h | EVT plus usual care versus usual care | 90-day mRS 0–1; safety analysis populations differ from efficacy populations | [NEJM 2025](https://doi.org/10.1056/NEJMoa2411668) |
| C4 — GOLDEN BRIDGE II | Cluster RCT; 21,603 patients, 77 hospitals; within seven days of onset | Broad stroke-care decision support versus usual care; secondary prevention and inpatient care | Primary 3-month new vascular events; 6/12-month events, disability and mortality secondary | [BMJ 2026](https://doi.org/10.1136/bmj-2025-085810) |
| C5 — England implementation | Prospective observational evaluation; 452,952 stroke admissions at 107 hospitals during 2019–2023 | Brainomix 360 Stroke imaging support; 26 evaluation and 81 comparison hospitals | EVT uptake and observed workflow associations; nested patient-level subsets | [Lancet Digital Health 2025](https://doi.org/10.1016/j.landig.2025.100927) |

These publications yield aggregate evidence for S1–S5. They are not five downloadable patient-level databases, and their denominators cannot be pooled as independent observations.

### 4.2 Clinical evidence timeline and treatment context

The chronology below helps distinguish clinical treatment evidence from the evaluation of AI. The complete publication register and direct source links are in Section 8.

| Period | Evidence stream | Representative trials and sources | Interpretation for multimodal AI |
|---|---|---|---|
| 2015–2016 | Early-window EVT for LVO | MR CLEAN, ESCAPE, EXTEND-IA, SWIFT PRIME, REVASCAT, HERMES | Clinical benefit in the studied populations establishes the context for decision support; it is not an evaluation of an AI policy. |
| 2018–2019 | Imaging-selected extended-window EVT and IVT | DAWN, DEFUSE 3; WAKE-UP, EXTEND | Distinguish EVT eligibility from tissue-based IVT selection and later outcome/reference imaging. |
| 2022–2023 | Large-core and posterior-circulation EVT | RESCUE-Japan LIMIT, ATTENTION, BAOCHE, ANGEL-ASPECT, SELECT2 | Prior large-vessel criteria cannot be transferred uncritically across these populations. |
| 2025–2026 | Medium/distal vessel EVT | ESCAPE-MeVO, DISTAL, DISCOUNT | Neutral average results do not show a validated individualized treatment rule or establish benefit in any specific subgroup. |
| 2025–2026 | Bridging IVT, extended-window IVT, thrombolytic comparison | BRIDGE-TNK, TNK-PLUS, OPTION, T-FLAVOR | Intervention, comparator, timing and safety are distinct; T-FLAVOR compares standard-dose tenecteplase with low-dose alteplase. |
| 2022–2026 | Adjunctive therapy during/after EVT | CHOICE, PEARL, CHOICE-2, ATTRACTION, POST-TNK, POST-UK, ANGEL-TNK, ATTENTION-IA, IAT-TOP, INSIST-IT, RESCUE-TNK, BRETIS-TNK2 | Functional, angiographic and safety endpoints are not interchangeable. Use each trial's reperfusion eligibility, administration route and endpoint. |
| 2026 | Late basilar-artery and very-late LVO treatment studies | ATTENTION LATE; LATE-MT | Do not treat one trial's population, intervention or safety profile as applicable to every late-window treatment decision. |

### 4.3 Selected trial reporting corrections in the December revision

| Source | Updated evidence interpretation |
|---|---|
| [BRIDGE-TNK](https://doi.org/10.1056/NEJMoa2503867) / [TNK-PLUS](https://doi.org/10.1001/jama.2026.4292) | Bridging tenecteplase and 90-day functional independence addressed in distinct populations; results are not treated as interchangeable. |
| [T-FLAVOR](https://doi.org/10.1001/jamaneurol.2026.1590) | Comparator is low-dose alteplase (0.6 mg/kg), which limits cross-trial generalization. |
| [OPTION](https://doi.org/10.1001/jama.2026.0210) | Selected non-LVO population; functional outcome and sICH evidence are reported together. |
| [PEARL](https://doi.org/10.1001/jama.2025.16876) | Publication year is 2025. Functional outcome and mortality signals are distinguished. |
| [ATTRACTION](https://doi.org/10.1016/s0140-6736(26)00983-9) | Intra-arterial tirofiban bolus followed by intravenous infusion; sICH was numerically higher without a statistically significant difference. |
| [ANGEL-TNK](https://doi.org/10.1001/jama.2025.10800) | Intra-arterial tenecteplase; 90-day mRS 0–1 and secondary endpoints distinguished. |
| [INSIST-IT](https://doi.org/10.1038/s41467-026-79177-2) | Early stopping for safety and lack of efficacy; 90-day mortality 41.3% versus 26.5% (reported P=0.063), not interpreted as a statistically significant mortality difference. |
| [LATE-MT](https://doi.org/10.1056/nejmoa2609362) | Selected 24–72-hour population; sICH 4.8% versus 0% and 90-day case fatality 6.0% versus 1.8% accompany the efficacy result. |

This is an evidence catalogue, not a treatment protocol or clinical recommendation. Consult the original clinical reports and applicable clinical guidelines.

## 5. Baseline characteristics, timing, and outcomes

### 5.1 Baseline and case-mix comparison

[S2](Supplementary_Table_S2.xlsx) preserves the reported summary statistics rather than harmonizing disparate populations as if they were exchangeable.

| Measure | ISLES'24 (published overall cohort) | DEFUSE 3 EVT / medical | GOLDEN BRIDGE II CDSS / control |
|---|---|---|---|
| Age (years) | 70.9 ± 14.4 (mean ± SD) | 70 (59–79) / 71 (59–80), median (IQR) | 67 (58–74) / 66 (57–74), median (IQR) |
| NIHSS at presentation | 11.6 ± 6.2 (mean ± SD) | 16 (10–20) / 16 (12–21), median (IQR) | 3 (1–5) / 3 (1–5), median (IQR) |
| Sex recording | 131 male and 112 female, both with denominator 244; sum is 243 | Arm-specific counts in S2 | Arm-specific counts in S2 |
| Clinical risk factors | Variable-specific denominators | Trial-specific variables in S2 | Independent recording and variable definitions |

ISLES'24 includes clinical and laboratory variables such as prestroke mRS, admission mRS, glucose, CRP, INR, anticoagulation, and lipid-lowering/platelet-inhibition medication fields. The DEFUSE 3 and GOLDEN BRIDGE II baseline populations reflect their trial selection criteria. Differences in means versus medians, case mix, variable definitions and recording are retained in S2's notes rather than interpreted as direct population prevalence differences.

### 5.2 Decision-time versus reference time

[S3](Supplementary_Table_S3.xlsx) distinguishes eligibility windows, measured workflow intervals and outcome reference times.

| Data or event | Reported timing or context | Role |
|---|---|---|
| DEFUSE 3 treatment eligibility | 6–16 h from last known well; target mismatch profile specified in original trial | Clinical selection context |
| WAKE-UP DWI–FLAIR mismatch | Unknown onset; imaging evidence used for selection | Pretreatment selection context in the studied population |
| ISLES'24 baseline CT | Hyperacute CT imaging | Candidate decision-time data when technically available |
| ISLES'24 reference MRI | 2–9 days after intervention | Later segmentation reference, not pretreatment input |
| AISD NCCT and DWI | CT within 24 h of onset; DWI within 24 h after CT | CT predictor versus later reference-label information |
| Procedural and post-reperfusion records | Recanalization grade, later NIHSS, post-treatment imaging and laboratory data | Monitoring or prognostic inputs only if already available at the specified decision |

The spreadsheet also records ISLES'24 onset-to-door, alert-to-door, door-to-imaging, door-to-groin, door-to-first angiographic series, intervention duration, and door-to-recanalization summaries in their published clock notation, with the ±5% privacy-perturbation caveat.

### 5.3 Selected functional and safety outcomes

The following examples are traceable to S5, not a pooled estimate. Different outcome thresholds and analysis populations are maintained.

| Study | Endpoint | Arms (as defined in S5) | Published result or qualification |
|---|---|---|---|
| DEFUSE 3 | Day-90 mRS 0–2 | EVT + medical / medical | 41 (45%) versus 15 (17%); published RR 2.67 (95% CI 1.60–4.48) |
| WAKE-UP | Day-90 mRS 0–1 | Alteplase / placebo | 131/246 (53.3%) versus 102/244 (41.8%); adjusted OR 1.61 (1.09–2.36) |
| ESCAPE-MeVO | Day-90 mRS 0–1 | EVT + usual care / usual care | 106/255 (41.6%) versus 118/274 (43.1%); adjusted RR 0.95 (0.79–1.15) |
| GOLDEN BRIDGE II | New vascular events, 3 months (primary) | CDSS / usual care | 320/11,054 (2.9%) versus 416/10,549 (3.9%); adjusted HR 0.74 (0.58–0.93) |
| ISLES'24 | mRS, 3 months | Published 2026 cohort, both sets | Mean 1.9 ± SD 2.1; field-specific N not inferred |
| England implementation | Post-implementation AI review and EVT receipt | AI review / no AI review | Adjusted OR 1.57 (1.33–1.86); observational association, not causal treatment benefit |

S5 additionally contains the recorded safety outcomes and follow-up endpoints, including mortality, symptomatic intracranial hemorrhage (sICH), neurological deterioration, parenchymal hematoma, bleeding, disability, care metrics, and NIHSS trajectories where reported.

### 5.4 England AI implementation denominator reconciliation

| Analysis level | Population or period | Interpretation |
|---|---|---|
| All admissions | 452,952 admissions across 107 hospitals, January 2019–December 2023 | Overall study population; not the sum of two selected comparison windows |
| Hospital-period analysis | 210,009 admissions; baseline Jan 2019–Feb 2020 and implementation Jan 2022–Feb 2023 | Total of the four comparison cell denominators 15,969 + 15,428 + 88,712 + 89,900 |
| AIS at evaluation sites | 71,017 patient-level records at 26 hospitals | Nested subset, not additional admissions |
| Patient-level AI-review comparison | 28,670 (15,377 AI review; 13,293 no AI review) after implementation | Adjusted observational comparison |
| Transfer workflow | 747 patients with relevant door-in–door-out data | 128 versus 192 minutes reported medians, distinct from whole-cohort outcome |

Published EVT uptake at the 26 evaluation sites is 2.3% to 4.6%; calculating from the reported counts (376/15,969 and 751/15,428) gives 2.35% to 4.87%. The differences are explicitly retained in S5, without an invented explanation. Some investigators disclosed employment, share options or consultancy ties to the software manufacturer. These considerations limit causal interpretation of the prospective observational evaluation.

## 6. Multimodal AI evidence matrix

### 6.1 Four inference domains

| Evidence domain | Question | Correct interpretation | Common error |
|---|---|---|---|
| P — Post-treatment outcome prediction | What outcome is expected under observed care? | Prognosis conditional on observed treatment and available predictors | Interpreting prognostic discrimination as comparative treatment benefit |
| R — Treatment-related risk prediction | What complications may occur under observed treatment? | Risk prediction, with predictor timing stated, including monitoring after treatment | Interpreting risk among treated patients as excess risk attributable to treatment |
| ITE — Individualized treatment-effect estimation | How would expected outcomes differ between assignable strategies for patients with the same characteristics? | Comparative counterfactual estimate under stated causal assumptions | Estimating benefit from a treated-only cohort or an unassignable post-treatment intermediate |
| CU — Clinical utility | Does using a system affect decisions, workflow or patient outcomes? | Evidence specific to the actual evaluated use, population and endpoint | Treating reader agreement or technical performance as proven patient benefit |

Data quality (DQ) crosses all four evidence domains. External validation (EV), prospective evaluation/design (PE) and randomized controlled trials (RCTs) are study-design features, not a mandatory sequence of mutually exclusive stages.

### 6.2 Representative evidence matrix (15 study entries)

The following matrix reproduces the scope coding in the revised manuscript's Table 1. It is **not** a numerical quality score and does not establish superiority between studies.

**Key:** ★ directly evaluated; ▲ component or indirect evidence; ◆ exploratory or decision-analytic; ○ not evaluated or insufficiently reported; † explicitly post-treatment inputs; ‡ broad stroke care rather than reperfusion-specific use.


| Study | P | R | ITE | CU | DQ | EV | PE | RCT |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| [von Braun et al.: EVT outcome prediction](https://doi.org/10.1093/brain/awaf013) | ★ | ○ | ○ | ○ | ○ | ○ | ○ | ○ |
| [Amador et al.: 4D-CTP multimodal prediction](https://doi.org/10.1038/s41598-025-21945-z) | ★ | ○ | ○ | ○ | ○ | ○ | ○ | ○ |
| [Ding et al.: Post-EVT 2D multimodal outcome prediction](https://doi.org/10.1016/j.isci.2026.117754) | ★† | ○ | ○ | ◆ | ○ | ★ | ○ | ○ |
| [Giles et al.: Prescriptive treatment-effect inference](https://doi.org/10.1038/s41467-025-64593-7) | ○ | ○ | ★ | ○ | ○ | ○ | ○ | ○ |
| [Doheim et al.: DUSK counterfactual treatment model](https://doi.org/10.1002/ana.78168) | ○ | ○ | ★ | ○ | ○ | ★ | ○ | ○ |
| [Farmani et al.: Causal ML treatment comparison](https://doi.org/10.1186/s12911-026-03802-9) | ○ | ○ | ▲ | ○ | ○ | ○ | ○ | ○ |
| [Thormann et al.: CTP software agreement and core validation](https://doi.org/10.1186/s12880-025-02002-7) | ○ | ○ | ○ | ○ | ★ | ○ | ○ | ○ |
| [Yang et al.: Post-reperfusion sICH prediction](https://doi.org/10.1159/ced/accag010) | ○ | ★† | ○ | ○ | ○ | ○ | ▲ | ○ |
| [Le et al.: CTA-based complication prediction](https://doi.org/10.3389/fmed.2026.1934591) | ○ | ★ | ○ | ○ | ○ | ○ | ▲ | ○ |
| [Lan et al.: Multimodal PH2 risk prediction](https://doi.org/10.1016/j.ejrad.2026.113070) | ○ | ★ | ○ | ○ | ○ | ★ | ○ | ○ |
| [Song et al.: Post-EVT malignant edema prediction](https://doi.org/10.3389/fmed.2026.1857047) | ○ | ★† | ○ | ○ | ○ | ★ | ○ | ○ |
| [Zhang et al.: GOLDEN BRIDGE II broad stroke-care trial‡](https://doi.org/10.1136/bmj-2025-085810) | ○ | ○ | ○ | ★ | ○ | ○ | ★ | ★ |
| [Nagaratnam et al.: AI imaging implementation](https://doi.org/10.1016/j.landig.2025.100927) | ○ | ○ | ○ | ★ | ○ | ○ | ★ | ○ |
| [Yan et al.: Imaging-grounded MLLM, clinician agreement](https://doi.org/10.1038/s41746-026-03066-7) | ○ | ○ | ○ | ▲ | ○ | ▲ | ○ | ○ |
| [Yan et al.: Multiagent LLM, physician experiment](https://doi.org/10.2196/96304) | ○ | ○ | ○ | ▲ | ○ | ▲ | ★ | ○ |

### 6.3 Interpretation of individual model studies

| Study and source | Input or decision context | Evidence finding in the revised review | Important limitation |
|---|---|---|---|
| [von Braun et al.](https://doi.org/10.1093/brain/awaf013) | Tissue and clinical thrombectomy outcome prediction | Illustrative post-treatment outcome prediction | Predictive performance alone does not identify counterfactual benefit. |
| [Amador et al. (CTPredict)](https://doi.org/10.1038/s41598-025-21945-z) | Four-dimensional CTP and clinical metadata | Multitask lesion and functional-outcome prediction | Clinical utility and ITE require separate validation. |
| [Ji et al.](https://doi.org/10.3389/fneur.2026.1849525) | DWI, ADC and clinical variables | Example of multimodal MRI prognosis | Distinguish imaging acquisition time and intention of use. |
| [Ding et al.](https://doi.org/10.1016/j.isci.2026.117754) | Immediate post-EVT NCCT hyperdensity and clinical variables | External cohort n=94; AUC 0.803; unfavorable outcome 69/94; sensitivity 60.9%, specificity 88.0%, PPV 93.3%, implied NPV 44.9% | High outcome prevalence affects PPV; post-EVT inputs support early prognosis, not pretreatment selection. |
| [Giles et al.](https://doi.org/10.1038/s41467-025-64593-7) | Prescriptive inference and semi-synthetic experiments | Individualized prescriptive modeling methodology | Not a clinical trial or proof of a patient-benefiting policy. |
| [Doheim et al. (DUSK)](https://doi.org/10.1002/ana.78168) | Observational EVT versus medical management in medium/distal-vessel occlusion | Development n=321, external n=86; external favorable-outcome AUC 0.74 (0.63–0.84) | External outcome validation is not benefit validation; counterfactual inference relies on causal identification assumptions. |
| [Farmani et al.](https://doi.org/10.1186/s12911-026-03802-9) | Successful versus unsuccessful recanalization in treated patients | Causal ML model comparison; exploratory treatment-rule agreement | Post-treatment intermediate is not assignable at a pretreatment decision; partial ITE evidence. |
| [Thormann et al.](https://doi.org/10.1186/s12880-025-02002-7) | CTP software comparison | Direct data-quality component, including core estimates | Not an integrated quality-aware multimodal treatment decision system. |
| [Yang et al.](https://doi.org/10.1159/ced/accag010) | Serial measurements up to 72 h after reperfusion | Dynamic sICH monitoring, 2,158 analyzed, 576 held out; AUC 0.83–0.90 | Accessible report does not establish random, temporal or geographic split; post-reperfusion use, EV not established. |
| [Lan et al.](https://doi.org/10.1016/j.ejrad.2026.113070) | CTP core features, clinical information, dual-phase CTA | PH2 risk after EVT; external AUC 0.845 | Conditional harm risk does not estimate treatment-attributable harm. |
| [Le et al.](https://doi.org/10.3389/fmed.2026.1934591) | Pretreatment dual-phase CTA filling in 80 late-window EVT patients | Prospective association cohort; delayed/poor vs good filling composite event 56% vs 20%, optimism-corrected AUC 0.867 | Prospective data collection is not evaluation of a deployed decision tool. |
| [Song et al.](https://doi.org/10.3389/fmed.2026.1857047) | Post-thrombectomy NCCT hyperdensity and textual representations of structured admission variables | MCE prediction in 373 patients; external AUC 0.800 | Postprocedural imaging is monitoring information; text encoding does not demonstrate incremental value of free-text notes. |
| [Zhang et al.](https://doi.org/10.1136/bmj-2025-085810) | Broad AIS decision support in GOLDEN BRIDGE II | Cluster-randomized clinical outcome evidence for the evaluated system | Target is broad stroke care and secondary prevention, not an AI reperfusion policy. |
| [Nagaratnam et al.](https://doi.org/10.1016/j.landig.2025.100927) | Brainomix 360 Stroke implementation | Real-world workflow and EVT-uptake evidence | Observational association; distinguish site, period and patient-level subsets. |
| [Yan et al., npj Digital Medicine](https://doi.org/10.1038/s41746-026-03066-7) | Imaging-grounded MLLM, 1,658 suspected-AIS cases | Retrospective agreement with clinician management decisions | Not established clinical correctness or patient benefit. |
| [Yan et al., JMIR](https://doi.org/10.2196/96304) | Separate multiagent LLM study and physician experiment | Agreement with reference management decisions 73.1% without versus 88.6% with assistance | Physician decision agreement is not prospective patient-outcome evidence. |
| [Meddeb et al.](https://doi.org/10.1136/jnis-2026-025429) | Two-center vignette assessment of LLM/clinician reasoning | Complementary decision-level evidence | Vignette performance is not a pragmatic deployment result. |

### 6.4 Comparative treatment-effect inference

For pretreatment characteristics (X=x), an observed prognostic contrast is distinct from a causal contrast between well-defined, assignable strategies:

- Prognosis: E(Y | A=a, X=x).
- Conditional average treatment effect: τ(x) = E[Y(1) − Y(0) | X=x], where larger Y represents a more favorable outcome and is opposite to raw mRS direction.
- Identification by observed conditional outcome differences requires consistency, conditional exchangeability and positivity. Randomized and observational designs have different threats to these assumptions.
- Treated-only risk prediction estimates P(H=1 | A=1, X), not the excess harm P(H(1)=1 | X) − P(H(0)=1 | X).

Earlier stroke treatment-benefit tools such as MR PREDICTS and IVT decision models are included in Section 8. The particular research gap is externally validated **multimodal AI estimation of comparative benefit and harm**. Benefit-oriented calibration and discrimination (e.g., calibration-for-benefit and c-for-benefit) are distinct from prognosis AUC.

## 7. Decision-time data quality and validation

### 7.1 Operational definition

For a specified clinical decision time, a quality-aware multimodal AI system should document which information is available, check the suitability and provenance of its data, and apply prespecified responses to failures. Responses can include a validated fallback model, explicit uncertainty adjustment, clinician confirmation or abstention. These behaviors need validation under realistic failure and missingness patterns.

| Domain | Operational check | Stroke-specific issue | Example action or evaluation |
|---|---|---|---|
| Completeness | Are required modalities and critical clinical variables available? | Missing CTA/CTP, coagulation or timing fields | Assess availability by patient and missingness pattern; validate fallback or abstention. |
| Technical fidelity | Are measurements technically adequate? | Motion, acquisition protocol, scanner/vendor, contrast timing, CTP software | Record acquisition and quality failures; test robustness across equipment and settings. |
| Temporal validity | Was each predictor available at the intended decision? | Follow-up MRI, postoperative NIHSS, recanalization grade, perturbed timestamps | Exclude future information from pretreatment input; specify the permissible time window. |
| Provenance and representativeness | What site, protocol, population and software produced the observation? | Trial eligibility, hospital case mix, successful-reperfusion selection, population shift | Document sources, groups, version and calibration on relevant target populations. |
| Label reliability | What reference definition and acquisition time underpin the label? | LVO agreement, lesion/core reference, label timing, sICH definition and mRS | Report agreement, uncertainty, annotation provenance, and endpoint definition. |
| Separate validation requirement: patient-level independence | Are development, tuning and test units independent patients? | Cross-release ISLES overlap and correlated slices/scans | Deduplicate and validate at patient or study level; avoid using the same patient in an external evaluation. |

The crosswalk is grounded in Kahn's data-quality terminology, the METRIC framework, STANDING Together, and Datasheets for Datasets ([Section 8](#8-complete-literature-and-resource-register)). S4 includes the detailed resource-by-domain mapping.

### 7.2 Data quality mapping by selected dataset

| Quality domain | ISLES'24 | ISLES'22 | AISD | CPAISD |
|---|---|---|---|---|
| Completeness | Field-specific availability; 147/245 postinterventional mTICI | Imaging metadata; standardized treatment/outcome table not reported | NCCT and DWI-based reference; standardized clinical variables not reported | Metadata schema, field-level completeness unestablished |
| Technical fidelity | Multimodal acquisition, co-registration and scan quality | Scanner field strength and vendor heterogeneity | 5-mm NCCT slices; four missing DICOM files supplemented | Manufacturer/model retained and scanner shift relevant |
| Temporal validity | Later MRI; ±5% perturbation | Acute/subacute MRI; no uniform decision-time clock documented | Subsequent DWI reference | Onset-time field may be number, range or unknown |
| Provenance / representativeness | Two centers; post-reperfusion selection | Three centers; MRI-selected cohort | Official 345/52 partition; limited cohort detail | One center; 92/10/10 partitions |
| Label reliability | Hybrid final-infarct masks and different vessel-label types | Expert reference versus external raters | Manual NCCT lesion annotation with DWI reference | CT core/penumbra contours, physiological viability not established |
| Patient-level independence | 46 patients overlap D2 | 46 patients overlap D1 | Use patient/scan partitions | Preserve study-level fold partitions rather than individual slices |

These are descriptions of documented properties and data provenance, not a benchmark score or an assertion that a dataset is suitable for a specific clinical task without further validation.

### 7.3 Missing modalities, fusion and deployment

| Strategy | Development / evaluation requirement |
|---|---|
| Early fusion | Align input representations and document acquisition/predictor timing. |
| Intermediate fusion | Integrate modality-specific learned features; evaluate each modality's incremental contribution. |
| Late fusion | Combine model predictions; assess calibration, missing-modality behavior and component reliability. |
| Decision-level fusion | Apply clinical constraints and clinician review beyond prediction aggregation. Recommendations are not verified clinical facts. |
| Development-time imputation | Fit preprocessing and imputation using training data and apply the frozen transform to validation data without refitting. |
| Real-time missing predictor handling | Evaluate validated missingness-pattern submodels, fixed imputation/indicators, uncertainty adjustment or abstention without introducing avoidable workflow delay. |
| Robustness evaluation | Report failure/missingness rate, calibration, subgroup behavior, performance by available modality pattern, and unimodal comparisons. |

## 8. Complete literature and resource register

The following thematic register contains every cited item in the December 26 revised manuscript. Reference keys are stable identifiers from the BibTeX source, not manuscript citation numbers (which may change after recompilation). Title and metadata reflect the revised bibliography; DOI/primary resource links are provided for traceability. This is not a claim that every publication has open full text or that each numerical datum was independently double-extracted. An individual source may be discussed in more than one section above, but appears only once in this bibliographic register.


### 8.1 Clinical guidelines and research positioning (6 entries)

| Reference key | Publication / resource | Source | Relevance to review |
|---|---|---|---|
| Prabhakaran2026Guideline | Prabhakaran et al. — 2026 Guideline for the Early Management of Patients With Acute Ischemic Stroke: A Guideline From the American Heart Association/American Stroke Association (2026; *Stroke*) | [DOI](https://doi.org/10.1161/str.0000000000000513) | Current clinical context for acute AIS management; not evidence of AI efficacy. |
| GuidelineCorrection | Prabhakaran et al. — Correction to: 2026 Guideline for the Early Management of Patients With Acute Ischemic Stroke: A Guideline From the American Heart Association/American Stroke Association (2026; *Stroke*) | [DOI](https://doi.org/10.1161/str.0000000000000530) | Official guideline correction; use corrected clinical source. |
| Deguchi2026Review | Deguchi et al. — Beyond Conventional Imaging: From Time-Based to Data-Driven Decision-Making in Acute Ischemic Stroke (2026; *Journal of Atherosclerosis and Thrombosis*) | [DOI](https://doi.org/10.5551/jat.RV22050) | Recent review of imaging-based and data-driven treatment decisions. |
| Acosta2022Multimodal | Acosta et al. — Multimodal biomedical AI (2022; *Nature Medicine*) | [DOI](https://doi.org/10.1038/s41591-022-01981-2) | General multimodal biomedical AI design and validation context. |
| Huang2020Fusion | Huang et al. — Fusion of medical imaging and electronic health records using deep learning: a systematic review and implementation guidelines (2020; *npj Digital Medicine*) | [DOI](https://doi.org/10.1038/s41746-020-00341-z) | Imaging–EHR fusion strategies and implementation context. |
| Duarte2026StrokeLLM | Duarte et al. — Systematic Review of Large Language Models and Natural Language Processing in Stroke Care: Applications, Challenges, and Future Directions (2026; *Stroke: Vascular and Interventional Neurology*) | [DOI](https://doi.org/10.1161/SVIN.125.002261) | Stroke-care review of LLM/NLP applications, challenges and research direction. |

### 8.2 Landmark EVT, imaging-selected IVT and anatomical subgroups (18 entries)

| Reference key | Publication / resource | Source | Relevance to review |
|---|---|---|---|
| Berkhemer2015MRclean | Berkhemer et al. — A Randomized Trial of Intraarterial Treatment for Acute Ischemic Stroke (2015; *New England Journal of Medicine*) | [DOI](https://doi.org/10.1056/nejmoa1411587) | MR CLEAN; early LVO EVT clinical trial. |
| Goyal2015ESCAPE | Goyal et al. — Randomized Assessment of Rapid Endovascular Treatment of Ischemic Stroke (2015; *New England Journal of Medicine*) | [DOI](https://doi.org/10.1056/nejmoa1414905) | ESCAPE; early rapid EVT in selected ischemic stroke. |
| Campbell2015EXTENDIA | Campbell et al. — Endovascular Therapy for Ischemic Stroke with Perfusion-Imaging Selection (2015; *New England Journal of Medicine*) | [DOI](https://doi.org/10.1056/nejmoa1414792) | EXTEND-IA; perfusion imaging-selected EVT. |
| Saver2015SWIFT | Saver et al. — Stent-Retriever Thrombectomy after Intravenous t-PA vs. t-PA Alone in Stroke (2015; *New England Journal of Medicine*) | [DOI](https://doi.org/10.1056/nejmoa1415061) | SWIFT PRIME; stent-retriever thrombectomy compared with IV thrombolysis alone. |
| Jovin2015REVASCAT | Jovin et al. — Thrombectomy within 8 Hours after Symptom Onset in Ischemic Stroke (2015; *New England Journal of Medicine*) | [DOI](https://doi.org/10.1056/nejmoa1503780) | REVASCAT; thrombectomy within an early treatment window. |
| Goyal2016HERMES | Goyal et al. — Endovascular thrombectomy after large-vessel ischaemic stroke: a meta-analysis of individual patient data from five randomised trials (2016; *The Lancet*) | [DOI](https://doi.org/10.1016/s0140-6736(16)00163-x) | Individual-patient-data synthesis of five early thrombectomy trials. |
| Nogueira2018DAWN | Nogueira et al. — Thrombectomy 6 to 24 Hours after Stroke with a Mismatch between Deficit and Infarct (2018; *New England Journal of Medicine*) | [DOI](https://doi.org/10.1056/nejmoa1706442) | DAWN; late-window mismatch-selected LVO EVT. |
| Albers2018DEFUSE3 | Albers et al. — Thrombectomy for Stroke at 6 to 16 Hours with Selection by Perfusion Imaging (2018; *New England Journal of Medicine*) | [DOI](https://doi.org/10.1056/nejmoa1713973) | DEFUSE 3; 6–16 h imaging selection, C1 source. |
| Thomalla2018WAKEUP | Thomalla et al. — MRI-Guided Thrombolysis for Stroke with Unknown Time of Onset (2018; *New England Journal of Medicine*) | [DOI](https://doi.org/10.1056/nejmoa1804355) | WAKE-UP; unknown-onset MRI-selected IVT, C2 source. |
| Ma2019EXTEND | Ma et al. — Thrombolysis Guided by Perfusion Imaging up to 9 Hours after Onset of Stroke (2019; *New England Journal of Medicine*) | [DOI](https://doi.org/10.1056/nejmoa1813046) | EXTEND; perfusion imaging-selected extended-window IVT. |
| Yoshimura2022RESCUELIMIT | Yoshimura et al. — Endovascular Therapy for Acute Stroke with a Large Ischemic Region (2022; *New England Journal of Medicine*) | [DOI](https://doi.org/10.1056/nejmoa2118191) | RESCUE-Japan LIMIT; selected large ischemic region. |
| ATTENTION2022 | Tao et al. — Trial of Endovascular Treatment of Acute Basilar-Artery Occlusion (2022; *New England Journal of Medicine*) | [DOI](https://doi.org/10.1056/NEJMoa2206317) | ATTENTION; acute basilar-artery occlusion. |
| BAOCHE2022 | Jovin et al. — Trial of Thrombectomy 6 to 24 Hours after Stroke Due to Basilar-Artery Occlusion (2022; *New England Journal of Medicine*) | [DOI](https://doi.org/10.1056/nejmoa2207576) | BAOCHE; late-window basilar-artery occlusion. |
| Huo2023ANGEL | Huo et al. — Trial of Endovascular Therapy for Acute Ischemic Stroke with Large Infarct (2023; *New England Journal of Medicine*) | [DOI](https://doi.org/10.1056/nejmoa2213379) | ANGEL-ASPECT; selected large infarct population. |
| Sarraj2023SELECT2 | Sarraj et al. — Trial of Endovascular Thrombectomy for Large Ischemic Strokes (2023; *New England Journal of Medicine*) | [DOI](https://doi.org/10.1056/nejmoa2214403) | SELECT2; selected large ischemic strokes. |
| Goyal2025ESCAPEMeVO | Goyal et al. — Endovascular Treatment of Stroke Due to Medium-Vessel Occlusion (2025; *New England Journal of Medicine*) | [DOI](https://doi.org/10.1056/nejmoa2411668) | ESCAPE-MeVO; C3 source, neutral functional efficacy in enrolled MeVO. |
| Psychogios2025DISTAL | Psychogios et al. — Endovascular Treatment for Stroke Due to Occlusion of Medium or Distal Vessels (2025; *New England Journal of Medicine*) | [DOI](https://doi.org/10.1056/nejmoa2408954) | DISTAL; treatment of medium/distal-vessel occlusion. |
| Clarencon2026DISCOUNT | Claren con et al. — Mechanical Thrombectomy in Ischemic Stroke With a Medium or Distal Arterial Occlusion: The DISCOUNT Randomized Clinical Trial (2026; *JAMA*) | [DOI](https://doi.org/10.1001/jama.2026.8977) | DISCOUNT; medium/distal arterial occlusion trial. |

### 8.3 Bridging, late-window and adjunctive reperfusion therapies (18 entries)

| Reference key | Publication / resource | Source | Relevance to review |
|---|---|---|---|
| Qiu2025BRIDGETNK | Qiu et al. — Intravenous Tenecteplase before Thrombectomy in Stroke (2025; *New England Journal of Medicine*) | [DOI](https://doi.org/10.1056/nejmoa2503867) | BRIDGE-TNK; intravenous tenecteplase before thrombectomy. |
| Xiong2026TNKPLUS | Xiong et al. — Intravenous Tenecteplase Prior to Endovascular Treatment for Ischemic Stroke at 4.5 to 24 Hours: The TNK-PLUS Randomized Clinical Trial (2026; *JAMA*) | [DOI](https://doi.org/10.1001/jama.2026.4292) | TNK-PLUS; late-window IV tenecteplase prior to EVT. |
| Inoue2026TFLAVOR | Inoue et al. — Standard-Dose Tenecteplase vs Low-Dose Alteplase for Acute Ischemic Stroke From Large-Vessel Occlusion: A Randomized Clinical Trial (2026; *JAMA Neurology*) | [DOI](https://doi.org/10.1001/jamaneurol.2026.1590) | T-FLAVOR; standard-dose tenecteplase versus low-dose alteplase. |
| Ma2026OPTION | Ma et al. — Tenecteplase for Acute Non–Large Vessel Occlusion 4.5 to 24 Hours After Ischemic Stroke: The OPTION Randomized Clinical Trial (2026; *JAMA*) | [DOI](https://doi.org/10.1001/jama.2026.0210) | OPTION; late-window selected non-LVO IVT. |
| CHOICE2022 | Renu et al. — Effect of Intra-arterial Alteplase vs Placebo Following Successful Thrombectomy on Functional Outcomes in Patients With Large Vessel Occlusion Acute Ischemic Stroke: The CHOICE Randomized Clinical Trial (2022; *JAMA*) | [DOI](https://doi.org/10.1001/jama.2022.1645) | CHOICE; adjunctive intra-arterial alteplase after successful thrombectomy. |
| PEARL2025 | Writing Committee for the PEARL Investigators — Intra-Arterial Alteplase After Successful Endovascular Reperfusion in Acute Stroke: The PEARL Randomized Clinical Trial (2025; *JAMA*) | [DOI](https://doi.org/10.1001/jama.2025.16876) | PEARL; intra-arterial alteplase following successful EVT; publication year 2025. |
| Renu2026CHOICE2 | Renu et al. — Adjunctive Intra-Arterial Alteplase After Successful Thrombectomy for Acute Ischemic Stroke: The CHOICE-2 Randomized Clinical Trial (2026; *JAMA*) | [DOI](https://doi.org/10.1001/jama.2026.5164) | CHOICE-2; adjunctive intra-arterial alteplase; efficacy and safety. |
| ATTRACTION2026 | Huang et al. — Efficacy and safety of tirofiban after successful endovascular reperfusion in acute ischaemic stroke (ATTRACTION) in China: a multicentre, double-blind, randomised controlled trial (2026; *The Lancet*) | [DOI](https://doi.org/10.1016/s0140-6736(26)00983-9) | ATTRACTION; tirofiban intra-arterial bolus followed by IV infusion. |
| POSTTNK2025 | Huang et al. — Intra-Arterial Tenecteplase Following Endovascular Reperfusion for Large Vessel Occlusion Acute Ischemic Stroke: The POST-TNK Randomized Clinical Trial (2025; *JAMA*) | [DOI](https://doi.org/10.1001/jama.2024.23466) | POST-TNK; post-reperfusion intra-arterial tenecteplase. |
| POSTUK2025 | Liu et al. — Intra-Arterial Urokinase After Endovascular Reperfusion for Acute Ischemic Stroke: The POST-UK Randomized Clinical Trial (2025; *JAMA*) | [DOI](https://doi.org/10.1001/jama.2024.23480) | POST-UK; post-reperfusion intra-arterial urokinase. |
| ANGELTNK2025 | Miao et al. — Intra-arterial Tenecteplase for Acute Stroke After Successful Endovascular Therapy: The ANGEL-TNK Randomized Clinical Trial (2025; *JAMA*) | [DOI](https://doi.org/10.1001/jama.2025.10800) | ANGEL-TNK; intra-arterial tenecteplase after successful EVT. |
| ATTENTIONIA2025 | Hu et al. — Intra-arterial tenecteplase after successful endovascular recanalisation in patients with acute posterior circulation arterial occlusion (ATTENTION-IA): multicentre randomised controlled trial (2025; *BMJ*) | [DOI](https://doi.org/10.1136/bmj-2024-080489) | ATTENTION-IA; posterior circulation adjunctive IA tenecteplase. |
| IATTOP2026 | Chen et al. — Intra-arterial Alteplase Thrombolysis After Successful Thrombectomy for AIS in the Posterior Circulation: The IAT-TOP Randomized Clinical Trial (2026; *JAMA Neurology*) | [DOI](https://doi.org/10.1001/jamaneurol.2026.1074) | IAT-TOP; adjunctive IA alteplase after posterior circulation thrombectomy. |
| INSISTIT2026 | Liu et al. — Intra-arterial tenecteplase for acute basilar artery occlusion with sufficient recanalization after thrombectomy: the INSIST-IT randomized clinical trial (2026; *Nature Communications*) | [DOI](https://doi.org/10.1038/s41467-026-79177-2) | INSIST-IT; sufficient recanalization after basilar artery thrombectomy; safety signal. |
| Zhao2026RESCUETNK | Zhao et al. — Rescue treatment for medium vessel occlusion by intra-arterial tenecteplase: the RESCUE-TNK randomized clinical trial (2026; *Nature Communications*) | [DOI](https://doi.org/10.1038/s41467-026-79062-y) | RESCUE-TNK; rescue IA tenecteplase for MeVO. |
| BRETISTNK22026 | Zhao et al. — Intra-arterial tenecteplase during thrombectomy for acute ischemic stroke: the BRETIS-TNK2 trial (2026; *Nature Communications*) | [DOI](https://doi.org/10.1038/s41467-026-79178-1) | BRETIS-TNK2; intra-arterial tenecteplase during thrombectomy. |
| ATTENTIONLATE2026 | Li et al. — Tenecteplase Before Thrombectomy at 4.5 to 24 Hours for Basilar Artery Occlusion: The ATTENTION LATE Randomized Clinical Trial (2026; *JAMA*) | [DOI](https://doi.org/10.1001/jama.2026.15496) | ATTENTION LATE; tenecteplase before thrombectomy for late-window basilar artery occlusion. |
| Yang2026LATEMT | Yang et al. — Mechanical Thrombectomy 24 to 72 Hours after Large-Vessel Ischemic Stroke (2026; *New England Journal of Medicine*) | [DOI](https://doi.org/10.1056/nejmoa2609362) | LATE-MT; mechanical thrombectomy in selected 24–72 h LVO; safety outcomes retained. |

### 8.4 Imaging datasets, segmentation and reference documentation (5 entries)

| Reference key | Publication / resource | Source | Relevance to review |
|---|---|---|---|
| ISLES24 | Riedel et al. — The Ischemic Stroke Lesion Segmentation Challenge (ISLES)'24 Dataset: A Multimodal Stroke Imaging Dataset with Hyperacute CT, Acute Postinterventional MRI, and 3-month Clinical Outcomes (2026; *Radiology: Artificial Intelligence*) | [DOI](https://doi.org/10.1148/ryai.250603) | D1; published hyperacute CT, postinterventional MRI and clinical outcomes. |
| ISLES22 | Hernandez Petzsche et al. — ISLES 2022: A multi-center magnetic resonance imaging stroke lesion segmentation dataset (2022; *Scientific Data*) | [DOI](https://doi.org/10.1038/s41597-022-01875-5) | D2; multicenter MRI lesion segmentation and reference agreement. |
| AISD | Liang et al. — Acute ischemic stroke dataset (AISD) (2021; *Dataset documentation*) | [Repository](https://github.com/GriffinLiang/AISD) | D3; original data documentation, release partition and label classes. |
| AISDpaper | Liang et al. — Symmetry-Enhanced Attention Network for Acute Ischemic Infarct Segmentation with Non-Contrast CT Images (2021; *Medical Image Computing and Computer Assisted Intervention – MICCAI 2021, Part VII*) | [Paper record](https://hub.hku.hk/handle/10722/316290) | D3; original repository’s requested MICCAI segmentation citation. |
| CPAISD | Umerenkov et al. — CPAISD: Core-Penumbra Acute Ischemic Stroke Dataset (2024; *Dataset documentation*) | [DOI](https://doi.org/10.5281/zenodo.10892316) | D4; Zenodo NCCT core/penumbra dataset and metadata schema. |

### 8.5 Imaging AI, detection and post-treatment outcome prediction (12 entries)

| Reference key | Publication / resource | Source | Relevance to review |
|---|---|---|---|
| Chung2025NCCT | Chung et al. — Multicenter Validation of Artificial Intelligence Predicting Anterior Circulation Large Vessel Occlusion Using Noncontrast Head CT (2025; *Stroke: Vascular and Interventional Neurology*) | [DOI](https://doi.org/10.1161/svin.125.001788) | Multicenter anterior-circulation LVO prediction on NCCT. |
| Yum2025CTA | Yum et al. — A multicenter validation and calibration of automated software package for detecting anterior circulation large vessel occlusion on CT angiography (2025; *BMC Neurology*) | [DOI](https://doi.org/10.1186/s12883-025-04107-6) | Automated anterior-circulation LVO CTA validation and calibration. |
| Rai2025NCCT | Rai et al. — Artificial Intelligence–Driven Detection of Large Vessel Occlusions on NCCT: A Multi-Institutional Study (2025; *American Journal of Neuroradiology*) | [DOI](https://doi.org/10.3174/ajnr.a8923) | Multi-institutional NCCT LVO detection. |
| Cendrero2026CTA | Cendrero et al. — Multicenter Validation of an AI-Based CTA Tool for Anterior Circulation Large Vessel Occlusion Detection (2026; *American Journal of Neuroradiology*) | [DOI](https://doi.org/10.3174/ajnr.a9575) | Multicenter AI-based CTA LVO detection validation. |
| Sunwoo2026NCCT | Sunwoo et al. — AI assisted detection of large vessel occlusion on non-contrast CT: multinational validation and reader study (2026; *Journal of NeuroInterventional Surgery*) | [DOI](https://doi.org/10.1136/jnis-2026-025339) | Multinational NCCT validation and reader assistance. |
| Sachdev2026DUEL | Sachdev et al. — Detection of Large Vessel Occlusion Using AI: Evaluating Performance of RapidAI LVO Versus Viz.ai LVO in 1589 Consecutive Code Strokes (DUEL) (2026; *American Journal of Neuroradiology*) | [DOI](https://doi.org/10.3174/ajnr.a9418) | Commercial LVO tool comparison in consecutive code strokes. |
| vonBraun2025 | von Braun et al. — Prediction of tissue and clinical thrombectomy outcome in acute ischaemic stroke using deep learning (2025; *Brain*) | [DOI](https://doi.org/10.1093/brain/awaf013) | Tissue and clinical outcome prediction after thrombectomy, Table 1. |
| Amador2025CTPredict | Amador et al. — A multimodal multitask deep learning model for predicting stroke lesion and functional outcomes using 4D CTP imaging and clinical metadata (2025; *Scientific Reports*) | [DOI](https://doi.org/10.1038/s41598-025-21945-z) | 4D CTP and clinical metadata multitask prediction, Table 1. |
| Ji2026DWIADC | Ji et al. — Multimodal data fusion of dual-modal DWI-ADC MRI and clinical variables for prognostic prediction in acute ischemic stroke (2026; *Frontiers in Neurology*) | [DOI](https://doi.org/10.3389/fneur.2026.1849525) | DWI/ADC with clinical variables for prognosis. |
| Yoshie2026Outcome | Yoshie et al. — Prediction of Stroke Outcome After Endovascular Thrombectomy From Clinical Characteristics: A Machine Learning Approach (2026; *Journal of the American Heart Association*) | [DOI](https://doi.org/10.1161/jaha.125.047479) | Clinical-variable ML prediction of post-thrombectomy outcome. |
| Li2026PostEVTReview | Li et al. — Post-thrombectomy models for outcome prediction in ischemic stroke: systematic review and external validation (2026; *Journal of NeuroInterventional Surgery*) | [DOI](https://doi.org/10.1136/jnis-2026-025297) | Review and external validation of outcome models after thrombectomy. |
| Ding2026Fusion | Ding et al. — Streamlined 2D multimodal fusion framework predicts 90 day functional outcomes in acute ischemic stroke (2026; *iScience*) | [DOI](https://doi.org/10.1016/j.isci.2026.117754) | Immediate post-EVT NCCT and clinical-variable prognosis, Table 1. |

### 8.6 Treatment-effect estimation and individualized benefit methodology (11 entries)

| Reference key | Publication / resource | Source | Relevance to review |
|---|---|---|---|
| Giles2025Prescriptive | Giles et al. — Individualized prescriptive inference in ischaemic stroke (2025; *Nature Communications*) | [DOI](https://doi.org/10.1038/s41467-025-64593-7) | Semi-synthetic prescriptive inference, Table 1, not a clinical trial. |
| Doheim2026DUSK | Doheim et al. — Individualized Treatment in Distal and Medium Vessel Occlusion Stroke Using a Validated Explainable Counterfactual Treatment Estimation Model (2026; *Annals of Neurology*) | [DOI](https://doi.org/10.1002/ana.78168) | DUSK observational EVT-versus-medical comparison, Table 1. |
| Farmani2026CausalML | Farmani et al. — A comparative study of causal machine learning models for personalized treatment of acute ischemic stroke (2026; *BMC Medical Informatics and Decision Making*) | [DOI](https://doi.org/10.1186/s12911-026-03802-9) | Causal ML comparison of recanalization groups; post-treatment intermediate, Table 1. |
| Wager2018 | Wager et al. — Estimation and Inference of Heterogeneous Treatment Effects using Random Forests (2018; *Journal of the American Statistical Association*) | [DOI](https://doi.org/10.1080/01621459.2017.1319839) | Random forests for heterogeneous treatment effects. |
| Kunzel2019 | Kunzel et al. — Metalearners for estimating heterogeneous treatment effects using machine learning (2019; *Proceedings of the National Academy of Sciences*) | [DOI](https://doi.org/10.1073/pnas.1804597116) | Meta-learners for heterogeneous treatment effects. |
| Kent2020PATH | Kent et al. — The Predictive Approaches to Treatment effect Heterogeneity (PATH) Statement (2020; *Annals of Internal Medicine*) | [DOI](https://doi.org/10.7326/M18-3667) | PATH Statement for treatment-effect heterogeneity. |
| vanKlaveren2018Benefit | van Klaveren et al. — The proposed concordance-statistic for benefit provided a useful metric when modeling heterogeneous treatment effects (2018; *Journal of Clinical Epidemiology*) | [DOI](https://doi.org/10.1016/j.jclinepi.2017.10.021) | Concordance statistic for predicted benefit. |
| Hoogland2024ITE | Hoogland et al. — Evaluating individualized treatment effect predictions: A model-based perspective on discrimination and calibration assessment (2024; *Statistics in Medicine*) | [DOI](https://doi.org/10.1002/sim.10186) | Model-based discrimination and calibration of individualized effects. |
| Venema2017MR | Venema et al. — Selection of patients for intra-arterial treatment for acute ischaemic stroke: development and validation of a clinical decision tool in two randomised trials (2017; *BMJ*) | [DOI](https://doi.org/10.1136/bmj.j1710) | MR PREDICTS development and validation in randomized trial data. |
| Venema2021MR | Venema et al. — Prediction of Outcome and Endovascular Treatment Benefit: Validation and Update of the MR PREDICTS Decision Tool (2021; *Stroke*) | [DOI](https://doi.org/10.1161/STROKEAHA.120.032935) | External validation and update of MR PREDICTS. |
| McMeekin2015IVT | McMeekin et al. — Development of a decision analytic model to support decision making and risk communication about thrombolytic treatment (2015; *BMC Medical Informatics and Decision Making*) | [DOI](https://doi.org/10.1186/s12911-015-0213-z) | Individualized decision-analytic model for thrombolysis risk communication. |

### 8.7 Treatment-related risk and harm modeling (4 entries)

| Reference key | Publication / resource | Source | Relevance to review |
|---|---|---|---|
| Yang2026sICH | Yang et al. — Dynamic, Explainable Artificial Intelligence Framework for Sequential Prediction of Symptomatic Intracranial Hemorrhage after Reperfusion Therapy in Acute Ischemic Stroke (2026; *Cerebrovascular Diseases*) | [DOI](https://doi.org/10.1159/ced/accag010) | Dynamic post-reperfusion sICH surveillance; held-out split type unconfirmed, Table 1. |
| Lan2026PH2 | Lan et al. — Multimodal deep learning model based on CT perfusion-defined infarct core for predicting parenchymal hematoma type 2 after endovascular therapy in acute ischemic stroke (2026; *European Journal of Radiology*) | [DOI](https://doi.org/10.1016/j.ejrad.2026.113070) | CTP-defined infarct core and multimodal PH2 risk prediction, Table 1. |
| Le2026CTAComplications | Le et al. — Dual-phase CTA filling pattern is associated with reperfusion-related complications after mechanical thrombectomy in late-window anterior circulation stroke (2026; *Frontiers in Medicine*) | [DOI](https://doi.org/10.3389/fmed.2026.1934591) | Prospective dual-phase CTA association cohort and composite complications, Table 1. |
| Song2026MCE | Song et al. — Malignant cerebral edema after endovascular thrombectomy: a multimodal prediction model based on post-thrombectomy cerebral hyperdensity and natural language processing (2026; *Frontiers in Medicine*) | [DOI](https://doi.org/10.3389/fmed.2026.1857047) | Post-thrombectomy imaging and malignant cerebral edema model, Table 1; [affiliation correction](https://doi.org/10.3389/fmed.2026.1976286), not a new outcome study. |

### 8.8 Data quality, missingness and trustworthy AI (8 entries)

| Reference key | Publication / resource | Source | Relevance to review |
|---|---|---|---|
| Thormann2025CTP | Thormann et al. — Comparison of CT-perfusion software packages and validation with true infarct core in patients with acute ischemic stroke (2025; *BMC Medical Imaging*) | [DOI](https://doi.org/10.1186/s12880-025-02002-7) | CTP software comparisons and core-reference validation, Table 1. |
| Kahn2016DQ | Kahn et al. — A Harmonized Data Quality Assessment Terminology and Framework for the Secondary Use of Electronic Health Record Data (2016; *eGEMs*) | [DOI](https://doi.org/10.13063/2327-9214.1244) | Harmonized health-record data-quality terminology and framework. |
| Schwabe2024METRIC | Schwabe et al. — The METRIC-framework for assessing data quality for trustworthy AI in medicine: a systematic review (2024; *npj Digital Medicine*) | [DOI](https://doi.org/10.1038/s41746-024-01196-4) | Medical AI data-quality framework. |
| Alderman2025STANDING | Alderman et al. — Tackling algorithmic bias and promoting transparency in health datasets: the STANDING Together consensus recommendations (2025; *The Lancet Digital Health*) | [DOI](https://doi.org/10.1016/S2589-7500(24)00224-3) | Health dataset representativeness, bias and transparency recommendations. |
| Gebru2021Datasheets | Gebru et al. — Datasheets for Datasets (2021; *Communications of the ACM*) | [DOI](https://doi.org/10.1145/3458723) | Dataset documentation and provenance. |
| Hoogland2020Missing | Hoogland et al. — Handling missing predictor values when validating and applying a prediction model to new patients (2020; *Statistics in Medicine*) | [DOI](https://doi.org/10.1002/sim.8682) | Handling missing predictor values in validation and new-patient use. |
| Sisk2023Missing | Sisk et al. — Imputation and missing indicators for handling missing data in the development and deployment of clinical prediction models: A simulation study (2023; *Statistical Methods in Medical Research*) | [DOI](https://doi.org/10.1177/09622802231165001) | Imputation and missingness indicators for development and deployment. |
| FUTUREAI2025 | Lekadir et al. — FUTURE-AI: international consensus guideline for trustworthy and deployable artificial intelligence in healthcare (2025; *BMJ*) | [DOI](https://doi.org/10.1136/bmj-2024-081554) | International trustworthy and deployable AI guidance. |

### 8.9 Clinical utility, implementation and decision assistance (5 entries)

| Reference key | Publication / resource | Source | Relevance to review |
|---|---|---|---|
| Zhang2026GBII | Zhang et al. — Effect of a clinical decision support system on stroke care quality and outcomes in patients with acute ischaemic stroke (GOLDEN BRIDGE II): cluster randomised clinical trial (2026; *BMJ*) | [DOI](https://doi.org/10.1136/bmj-2025-085810) | C4; broad stroke care decision support, cluster RCT, Table 1. |
| Nagaratnam2025Implementation | Nagaratnam et al. — Artificial intelligence imaging decision support for acute stroke treatment in England: a prospective observational study (2025; *The Lancet Digital Health*) | [DOI](https://doi.org/10.1016/j.landig.2025.100927) | C5; England observational implementation, Table 1. |
| Yan2026MLLM | Yan et al. — A Multi-Agent MLLM Framework for Imaging-Grounded Treatment Recommendation in Acute Ischemic Stroke (2026; *npj Digital Medicine*) | [DOI](https://doi.org/10.1038/s41746-026-03066-7) | Imaging-grounded MLLM and clinician decision agreement, Table 1. |
| Yan2026JMIR | Yan et al. — A Multiagent Large Language Model Framework for Emergency Treatment Recommendation in Acute Ischemic Stroke: Development and Validation Study (2026; *Journal of Medical Internet Research*) | [DOI](https://doi.org/10.2196/96304) | Separate multiagent LLM and physician experiment, Table 1. |
| Meddeb2026LLM | Meddeb et al. — Evaluating accuracy and reasoning capabilities of large language models for acute ischemic stroke management (2026; *Journal of NeuroInterventional Surgery*) | [DOI](https://doi.org/10.1136/jnis-2026-025429) | Clinical vignette evaluation of LLM reasoning and decision agreement. |

### 8.10 Reporting, quality appraisal and clinical evaluation frameworks (6 entries)

| Reference key | Publication / resource | Source | Relevance to review |
|---|---|---|---|
| Collins2024TRIPODAI | Collins et al. — TRIPOD+AI statement: updated guidance for reporting clinical prediction models that use regression or machine learning methods (2024; *BMJ*) | [DOI](https://doi.org/10.1136/bmj-2023-078378) | Prediction model reporting. |
| Tejani2024CLAIM | Tejani et al. — Checklist for Artificial Intelligence in Medical Imaging (CLAIM): 2024 Update (2024; *Radiology: Artificial Intelligence*) | [DOI](https://doi.org/10.1148/ryai.240300) | Medical imaging AI reporting checklist. |
| Moons2025PROBASTAI | Moons et al. — PROBAST+AI: an updated quality, risk of bias, and applicability assessment tool for prediction models using regression or artificial intelligence methods (2025; *BMJ*) | [DOI](https://doi.org/10.1136/bmj-2024-082505) | Prediction model risk-of-bias and applicability appraisal. |
| STARD2025 | Sounderajah et al. — The STARD-AI reporting guideline for diagnostic accuracy studies using artificial intelligence (2025; *Nature Medicine*) | [DOI](https://doi.org/10.1038/s41591-025-03953-8) | Diagnostic accuracy reporting with AI. |
| Vasey2022DECIDE | Vasey et al. — Reporting guideline for the early-stage clinical evaluation of decision support systems driven by artificial intelligence: DECIDE-AI (2022; *Nature Medicine*) | [DOI](https://doi.org/10.1038/s41591-022-01772-9) | Early-stage clinical decision support evaluation. |
| Liu2020CONSORTAI | Liu et al. — Reporting guidelines for clinical trial reports for interventions involving artificial intelligence: the CONSORT-AI extension (2020; *Nature Medicine*) | [DOI](https://doi.org/10.1038/s41591-020-1034-x) | Randomized intervention trial reporting. |


## 9. Reporting and translational evaluation

### 9.1 Reporting and assessment frameworks

| Framework | Relevance to this review | Source |
|---|---|---|
| TRIPOD+AI | Reporting prediction-model development and validation | [BMJ, 2024](https://doi.org/10.1136/bmj-2023-078378) |
| CLAIM | Reporting medical-imaging AI studies | [Radiology: Artificial Intelligence, 2024](https://doi.org/10.1148/ryai.240300) |
| PROBAST+AI | Risk-of-bias, applicability and quality appraisal of prediction models | [BMJ, 2025](https://doi.org/10.1136/bmj-2024-082505) |
| STARD-AI | Diagnostic accuracy reporting | [Nature Medicine, 2025](https://doi.org/10.1038/s41591-025-03953-8) |
| FUTURE-AI | Trustworthy deployment and lifecycle design | [BMJ, 2025](https://doi.org/10.1136/bmj-2024-081554) |
| DECIDE-AI | Early clinical evaluation of AI decision support | [Nature Medicine, 2022](https://doi.org/10.1038/s41591-022-01772-9) |
| CONSORT-AI | Reporting randomized evaluation of AI interventions | [Nature Medicine, 2020](https://doi.org/10.1038/s41591-020-1034-x) |
| PATH | Predictive approaches to treatment-effect heterogeneity | [Annals of Internal Medicine, 2020](https://doi.org/10.7326/M18-3667) |

Reporting-framework adherence alone does not demonstrate patient benefit or clinical feasibility.

### 9.2 Recommended research and evaluation progression

| Evaluation setting | Core research question | Suggested reporting |
|---|---|---|
| Retrospective development and external validation | Does the model perform in an independent target population? | Patient independence, training-only preprocessing, calibration, discrimination, missingness patterns, subgroup performance |
| Benefit-oriented validation | Does an estimated treatment contrast agree with appropriately identified comparative evidence? | Assigned strategies, causal assumptions, treatment overlap, calibration-for-benefit, discrimination-for-benefit, sensitivity to modeling choices |
| Silent prospective testing | Does the model work with real-time data while outputs are concealed from the clinical team? | Availability and failure rates, temporal validity, latency, calibration, abstention rate and performance in recommended cases |
| Clinician/reader and workflow evaluation | Does the system change decisions or efficiency safely? | Clinician agreement, treatment appropriateness, decision stability, delays, confirmed errors and override behavior |
| Pragmatic or randomized clinical evaluation | Does using the system improve patient outcomes in the intended care setting? | Comparison with guideline-based care, 90-day functional outcomes, sICH and other safety outcomes, equity, treatment delays |

These are research priorities, not a claim that every study completed each stage. The selected evidence matrix does not establish a validated integrated quality-aware multimodal reperfusion decision system.

## 10. Source discrepancies and reproducibility

### 10.1 Source issues addressed in the revised tables

| Issue | Treatment in the revised material | Location |
|---|---|---|
| ISLES'24 preprint vs published values | Identify the 2026 published version and combined training/test cohort context for S5 trajectory; do not mix versions silently | S1–S5 |
| ISLES'24 sex denominator | Keep reported 131 male, 112 female and denominator 244. The categories sum to 243; no new category or value is invented. | S2 |
| GBII risk-factor prevalence | Preserve source values; caution that case mix, definitions and data ascertainment differ from ISLES'24. | S2 |
| Timing unit and privacy perturbation | Retain the source clock formatting and note ±5% perturbation rather than treating values as precise unperturbed records. | S3, S4 |
| 147/245 recorded mTICI grades | Distinguish successful-reperfusion eligibility from available grade field; do not interpret missing grades as treatment failure. | S4 |
| ISLES'22/ISLES'24 overlap | Document 46 shared patients and possible reference-model circularity; avoid treating the releases as independent external cohorts without deduplication. | S1, S4 |
| Annotation agreement | Identify ISLES'22 reference and external raters II/III; do not transfer the metrics to ISLES'24. | S4 |
| CPAISD partitions | Preserve study counts separately from CT slice counts; lack of a field denominator remains unconfirmed. | S4 |
| ESCAPE-MeVO efficacy versus safety denominators | Retain original population and endpoint-specific denominators. | S1, S5 |
| England study overall vs nested cohorts | Distinguish total admissions, hospital-period comparisons, patient-level AIS cohort and post-implementation comparison. Preserve count-based and source-reported rates separately. | S1, S5 |
| GOLDEN BRIDGE II endpoints | Distinguish 3-month new vascular event primary endpoint from secondary follow-up, disability and mortality. | S1, S5 |
| Model evidence coding | Separate the two Yan studies, flag post-treatment inputs and broad stroke care; do not infer Yang external split type. | Manuscript Table 1 / Section 6 |

### 10.2 How to trace a value

1. Locate the relevant table and the source ID in the row, heading or source notes.
2. Follow the original article, dataset repository, or DOI link in this README.
3. Check study arm, time point, population or analysis denominator and reported statistic.
4. For numerical comparisons, retain the published figure and any independently recalculated quantity separately. Do not silently substitute missing values.
5. If a source is updated, record its edition/version and the changed field; preserve previous repository snapshots.
6. For any future patient-level work, obtain authorized source access and confirm patient independence, modality availability and ethical/data-use requirements before analysis.

The aggregate values can support reproducible source checking, but this repository supplies no patient-level data, original training code, trained model, clinical decision engine or reproduction of underlying clinical trials.

## 11. Version history and reuse

| Version | Date | Content and update |
|---|---|---|
| v1.0.0 | 2026-11-26 | Initial evidence compilation for the original Mini Review: clinical evidence, imaging datasets, supplementary tables S1–S5, and the original four-domain decision-time review framework. |
| v1.1.0 | 2026-12-26 | Revision following peer-review feedback: expanded literature and resource register; clarified methods and evidence-coding responsibilities; explicit decision-time quality definition; updated trial terminology and safety interpretation; additional ITE assumptions and benefit-validation references; clarified external validation and clinical-utility scope; updated S1–S5, source metadata, denominator notes, quality crosswalk and this single-page documentation. |

The dates record manuscript evidence compilation and revision, not a claim of public GitHub deployment before the repository is actually available.

### Citation and reuse

Please cite the associated Mini Review once formally published, and cite the relevant original primary source when using specific data or reproducing a table entry. The intent of this repository is evidence organization and traceability. Source dataset access and use remain governed by the licences and terms of the original providers. No third-party raw clinical data are redistributed. Do not use the aggregate tables as a stand-alone clinical decision rule.

**Acknowledgment:** Generative AI assisted manuscript drafting, language editing and evidence organization. The authors retain responsibility for source verification, interpretation and the final content. This revision includes targeted primary-source checks; access varied by publication and the source register does not certify exhaustive independent double-extraction.
