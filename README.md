# T1: Prepare, clean and validate a real-world dataset using Python

- **Intern:** Krishnan S
- **Domain:** Data Science with Python (26T-M2-DSP)
- **Project:** 26T-M2-DSP-P02, Lead Conversion Prediction
- **Main output:** Analysis-ready dataset (clean_data.csv)

## Goal
Turn the raw bank marketing data into a clean, validated, analysis-ready dataset.

## What was done
- Loaded the public UCI Bank Marketing data (41,188 rows, 21 columns).
- Checked for empty cells (none) and removed 12 duplicate rows.
- Counted "unknown" values per column and kept "unknown" as its own category.
- Removed call duration, because it is known only after the call (data leakage).
- Converted the yes/no target to 1/0 and checked the age range (17 to 98).
- Saved the result as clean_data.csv.

## Dataset
Public [UCI Bank Marketing](https://archive.ics.uci.edu/dataset/222/bank+marketing) data (bank-additional-full.csv) from a Portuguese bank's phone campaigns. It is not company data.

## Results
The analysis-ready dataset has 41,176 rows and 20 columns, and 11.3% of clients said yes.

| Check | Result |
|---|---|
| Rows and columns in the raw data | 41,188 x 21 |
| Empty cells | 0 |
| Duplicate rows removed | 12 |
| Rows and columns after cleaning | 41,176 x 20 |
| Age range | 17 to 98 |
| Share who said yes | 11.3% |

Columns with "unknown" values (kept as a category): job 330, marital 80, education 1,730, default 8,596, housing 990, loan 990.

Why duration was removed: the length of a call is known only after the call has happened, so a model using it would look better than it really is when predicting before a call.

## Files
- `T1_Data_Preparation.ipynb`
- `T1_Report.pdf`
- `requirements.txt`

Data files that are not stored here: clean_data.csv (download it from the Colab file panel after running the notebook).

## How to run
1. Open the notebook in Google Colab (or Jupyter).
2. Run all cells from top to bottom. The first cell downloads the dataset.
3. Install the packages in `requirements.txt` first if you run it on your own computer: `pip install -r requirements.txt`.

## Notes
- Everything is for learning and the internship; the model should support decisions, not make them alone.
- The data is from 2008 to 2010, so a real use would need retraining on current company data.
