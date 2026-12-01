# SiteWise.AI
**AI-Assisted Visual Inspection for HVAC Duct Installation QA/QC**

SiteWise.AI is an AI-assisted visual inspection framework developed as the Final Master's Project (Group 3) of the Master's in AI for Architecture & Construction (Zigurat, 2026).

It turns smartphone site photographs of HVAC ductwork into a structured, reviewable inspection checklist. The system is **decision support, not a verdict**: every flag goes to a human reviewer, who approves or returns the inspection.

## Capture-to-Intelligence workflow

1. **Capture**: the inspector takes site photos in a mobile interface (minimum 960×640).
2. **Enhance**: CLAHE + denoising pre-processing for poor lighting and dust.
3. **Detect**: two RF-DETR instance-segmentation models identify duct elements and installation state.
4. **Compare**: rule-based, feature-level comparison against the 2D reference drawing (counts, continuity, arrangement), classifying each expected element as PASS, MISSING, EXTRA or UNVERIFIED.
5. **Explain**: an LLM step summarises findings in plain language for the reviewer.
6. **Decide**: the resident engineer approves or returns the inspection.

## Results (from the final report)

**Baseline: YOLOv8s, six classes (since retired).** Trained in Google Colab on 157 images / 878 annotations and evaluated offline on a held-out set:

- F1 **0.92** for rectangular ducts and **0.85** for flexible ducts, the classes with the most data.
- Minority classes were weaker (F1 0.50–0.67), which led to the class restructure below.

**Current: two RF-DETR Seg (Large) models, trained on Roboflow (dataset v2, Sep 2026).**

| Model | Purpose | Classes | Validation mAP@50 |
|---|---|---|---|
| Model A | Site elements | rectangular, circular, flexible duct; HVAC grill | 51.2% |
| Model B | Duct completeness | continuous duct; unfinished duct | 47.6% |

- In a 578-detection scenario, overall **micro-F1 is 0.72** (macro-F1 0.71). Model A was 90% precise with 66% recall; Model B recovered every continuity instance (recall 1.00). Recall is prioritised on purpose, because a missed defect costs more than a false flag.
- In structured user testing, the generated checklist reached 70% accuracy.
- Modelled time saving: about 65% less engineer time per inspection. This is a modelled estimate, not a timed field trial.

## Dataset

- 1,300+ collected images (site photographs and drawings), of which **519 are labelled** (309 for Model A, 210 for Model B), carrying **2,133 annotations**.
- Labelling uses Roboflow's **SAM-assisted annotation**. SAM is used for labelling only, not at inference time.
- Imagery containing personal information was processed on local machines only.

## Deployment

- FastAPI backend with three web front-ends: mobile capture, reviewer workspace and executive dashboard. It is containerised and deployed as a Hugging Face Space, with role-based login.
- **Two deployment modes:** cloud-hosted for accessibility, or **fully local** so confidential site data need never leave the site.

## Current status and next steps

- Completed: dataset v2, Models A and B, the backend pipeline, the reviewer checklist, user-testing protocol and the final report.
- The drawing-comparison step and automatic result delivery are **built and tested offline, not yet wired into the live system**. This is the next development step.
- Roadmap: expand minority-class data; run a timed field trial; integrate BIM via IFC; extend to other MEP inspections (piping, cable containment, fire-stopping).

## AI methods and tools

RF-DETR (current detection) · YOLOv8s (baseline, retired) · SAM (assisted annotation) · rule-based comparison and checklist logic · Roboflow (annotation, versioning, training) · Google Colab (baseline training) · FastAPI · Hugging Face Spaces

## Repository structure

| Folder | Contents |
|---|---|
| `00_project_management/` | Meeting notes, mentor feedback, task planning |
| `01_documentation/` | FMP submissions, syllabus, literature review |
| `02_data/` | Raw, processed, annotated and Roboflow datasets |
| `03_notebooks/` | Google Colab notebooks (baseline training) |
| `04_src/` | Reusable Python scripts |
| `05_models/` | Trained model weights, logs, metrics |
| `06_sample_projects/` | Sample test projects with drawings, images, outputs |
| `07_outputs/` | Annotated images, checklists, reports |
| `08_demo/` | Pilot demo video, screenshots, presentation material |
| `09_archive/` | Superseded models, datasets and documents |

## Team

Group 3, Master's in AI for Architecture & Construction

| Name | Role |
|---|---|
| Peace Olaniyi | Wall penetration images, drawings |
| Shaima Husameldin | HVAC duct dataset |
| Rakesh Pandey | HVAC duct dataset |
| Mohammed Musleh | HVAC ductwork dataset |
| Moses Okwiri | Dataset and annotation lead; repository setup and management |

## Licence

MIT
