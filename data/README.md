# Data

## Source

**Bank Marketing** dataset, University of California, Irvine (UCI) Machine Learning Repository (dataset 222).

- Dataset page: https://archive.ics.uci.edu/dataset/222/bank+marketing
- DOI: https://doi.org/10.24432/C5K306
- Licence: [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)

### Citation

Moro, S., Rita, P. and Cortez, P. (2014). *Bank Marketing* [Dataset]. University of California, Irvine (UCI) Machine Learning Repository. https://doi.org/10.24432/C5K306

The data was first described in: Moro, S., Laureano, R. and Cortez, P. (2011). Using Data Mining for Bank Direct Marketing: An Application of the CRISP-DM Methodology. In P. Novais et al. (Eds.), *Proceedings of the European Simulation and Modelling Conference (ESM 2011)*, pp. 117-121, Guimaraes, Portugal.

## Files in this folder

| File | What it is |
|---|---|
| `bank-train.csv` | The full data (UCI's `bank-full.csv`): 45,211 calls, 16 inputs and the target `y`, in date order from May 2008 to November 2010. **This is the only dataset we model on.** |
| `bank-test.csv` | UCI's `bank.csv`: a 10% random sample (4,521 rows) of the full data. Every one of its rows is also in `bank-train.csv`, so we do not merge the two files and we do not use this file to judge the model. The app uses it as a sample call list to try out. |
| `bank-names.txt` | The notes that come with the data: source, citation and column descriptions. |

Both CSV files separate values with **semicolons** (`;`), so they open in one column in Excel unless split with Data > Text to Columns. In pandas, read them with `pd.read_csv(path, sep=';')`.

Missing values are written as the word `unknown` (in `job`, `education`, `contact` and `poutcome`), not as empty cells.

## Columns

| Column | Meaning |
|---|---|
| age | Age in years |
| job | Type of job |
| marital | Marital status ("divorced" also covers widowed) |
| education | Highest education level |
| default | Has credit in default? |
| balance | Average yearly balance, in euros |
| housing | Has a housing loan? |
| loan | Has a personal loan? |
| contact | How the client was contacted (cellular, telephone) |
| day | Day of the month of the last contact (1 to 31) |
| month | Month of the last contact |
| duration | Length of the last call, in seconds (only known after the call) |
| campaign | Number of contacts in this campaign, including the last one |
| pdays | Days since the client was last contacted in an earlier campaign (-1 means never) |
| previous | Number of contacts before this campaign |
| poutcome | Outcome of the earlier campaign |
| y | Did the client subscribe to a fixed deposit? (yes/no). The original data says "term deposit". |
