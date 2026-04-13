# Weibull Reliability Analysis: Five-Domain Comparison of Treatment Dropout

Five-domain comparison (HIV/ART, Antipsychotic, Substance Use, Cardiac Rehab, Clinical Trial) applying Weibull distribution to characterise universal decreasing failure rate patterns in open-ended clinical treatment dropout (27 datasets, N=787,882).

## Key Finding

All 27 datasets across all 5 open-ended treatment domains yield k < 1, demonstrating a universal DFR pattern.

| Domain | Datasets | Total N | Mean k | Range |
|--------|----------|---------|--------|-------|
| HIV/ART | 5 | 516,000 | 0.597 | 0.582-0.627 |
| Antipsychotic | 6 | 63,682 | 0.857 | 0.683-0.958 |
| Substance Use | 6 | 75,000 | 0.639 | 0.511-0.733 |
| Cardiac Rehab | 5 | 34,200 | 0.689 | 0.613-0.775 |
| Clinical Trial | 5 | 99,000 | 0.708 | 0.679-0.742 |

## Requirements

```
pip install scipy numpy matplotlib seaborn python-docx python-pptx pandas
```

## Usage

```bash
python scripts/weibull_analysis_all.py
python scripts/generate_all_manuscripts.py
```
