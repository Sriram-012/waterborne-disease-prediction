# Waterborne Disease Outbreak Risk Prediction and Spatial Surveillance System Using Machine Learning and GIS (PRJ_441)

**Presidency University, Bengaluru — School of Computer Science and Engineering**  
**Academic Year:** 2026–2027 | **Course:** CSE7102 Mini Project (Review-4 Final Viva)

## Team Details
| Sl. No. | Student Name | Roll Number |
| :---: | :--- | :--- |
| 1 | **K Sriram** | `20231COM0002` |
| 2 | **Hemraj N A** | `20231COM0055` |
| 3 | **Nagabhooshan** | `20231COM0029` |

- **Project Guide:** Mr. Irfan Rajab Bhat, Assistant Professor, PSCS, Presidency University
- **Program:** B.Tech in Computer Engineering (COM)
- **Public Repository:** https://github.com/Sriram-012/waterborne-disease-prediction

---

## Submission Deliverables Included in Repository

| Deliverable | Filename |
| :--- | :--- |
| **Final Review PPT (Viva Presentation)** | [`PRJ_441_Final_Review_PPT.pptx`](PRJ_441_Final_Review_PPT.pptx) |
| **Final Project Report (PDF)** | [`PRJ_441_Final_Project_Report.pdf`](PRJ_441_Final_Project_Report.pdf) |
| **Final Project Report (Editable DOCX)** | [`Final_Report_45_Pages.docx`](Final_Report_45_Pages.docx) |
| **IEEE Conference Paper (PDF)** | [`PRJ_441_IEEE_Paper.pdf`](PRJ_441_IEEE_Paper.pdf) |
| **IEEE Conference Paper (Editable DOCX)** | [`PRJ_441_IEEE_Conference_Paper_Final.docx`](PRJ_441_IEEE_Conference_Paper_Final.docx) |

---

## Source Code Architecture

| File / Folder | Purpose |
| :--- | :--- |
| `01_data_loading_and_cleaning.py` | Audits `water_potability.csv` (3,276 samples) and imputes 1,434 missing values via column medians (`pH=7.04`, `Sulfate=333.07`, `THM=66.62`) |
| `02_feature_engineering.py` | Computes min-max normalized Contamination Risk Index (`CRI`) and WHO pH deviation (`ph_deviation`) to construct an 11-feature dataset |
| `03_model_training.py` | Trains and compares Random Forest and Logistic Regression on an 80/20 stratified split |
| `04_feature_importance.py` | Generates Gini impurity feature importance and Pearson correlation heatmap diagnostics |
| `train_production_model.py` | Runs 5-fold stratified CV across 4 classifiers and serializes `RandomForestClassifier`, `StandardScaler`, and metadata into `models/` |
| `gis_outbreak_mapper.py` | Computes 60:40 composite risk (`0.6 * P(unsafe) + 0.4 * CRI`), assigns Critical/Elevated/Low tiers, and generates `outbreak_risk_map.html` |
| `app.py` | Interactive Streamlit web portal (Real-Time Risk Calculator, Folium GIS Map, Model Benchmarks, and Batch CSV Scoring) |
| `run_all.py` | Orchestrates the complete offline ML + GIS pipeline end to end |
| `pipeline_oop.py` | Object-oriented pipeline implementation |
| `models/` | Serialized production artifacts (`water_risk_rf_model.pkl`, `scaler.pkl`, `model_metadata.json`) |
| `report_assets/` | Architecture diagrams, workflow diagrams, ROC curves, confusion matrix, and UI figures |

---

## Setup & Execution

```bash
# 1. Install dependencies
pip install -r requirements.txt

# 2. Run the full ML + GIS pipeline
python run_all.py

# 3. Launch the Streamlit web dashboard
streamlit run app.py
```

---

## Key Benchmark Results (5-Fold Stratified Cross-Validation, N = 3,276)

| Classifier | CV Accuracy (Mean ± Std) | Precision | Recall | F1-Score | ROC-AUC |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Random Forest (Selected)** | **64.77% ± 1.07%** | **0.5587** | **0.4726** | **0.5111** | **0.6719** |
| Gradient Boosting | 65.45% ± 0.96% | 0.6087 | 0.3239 | 0.4217 | 0.6499 |
| Extra Trees | 63.80% ± 1.19% | 0.5420 | 0.4758 | 0.5059 | 0.6634 |
| Logistic Regression | 49.27% ± 1.24% | 0.3959 | 0.5696 | 0.4670 | 0.5281 |

- **Holdout Unsafe-Water Recall:** 76.0%–76.25% (`N = 656`, 80/20 stratified split)
- **Top Gini Predictors:** Sulfate (15.64%), pH (12.17%), Hardness (11.27%)

## License
MIT
