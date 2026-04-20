# Data Wrangling: Wrangling and Analyzing @dog_rates Twitter Data

## 📌 Project Overview
This project was completed as part of the **Udacity Big Data Analyst Nanodegree**. The main objective is to demonstrate a full data engineering and analysis workflow: gathering data from multiple sources, assessing data quality and integrity, and performing complex cleaning before extracting insights.

The dataset analyzed is the tweet archive of Twitter user **@dog_rates**, a popular account that rates people's dogs with humorous commentary.

Credits: Dataset provided by Udacity as part of the Big Data Analyst Nanodegree. Original data sourced from the @dog_rates Twitter account.

## 🛠 Tech Stack
*   **Language:** Python 3.9
*   **Data Manipulation:** `Pandas 1.5.3`, `NumPy 1.26.4`
*   **Data Collection:** `Requests` (API interaction & programmatic downloads), `JSON` parsing
*   **Visualization:** `Seaborn 0.13.2` (Statistical plotting), `Matplotlib 3.9.2` (Core visualization)
*   **Environment:** Anaconda / Jupyter Notebook

## 📄 Documentation
Detailed documentation of the wrangling process is available in the `docs/` folder:
*   **[Wrangling Report](docs/wrangle_report.pdf)**: A technical report describing the gathering, assessing, and cleaning operations performed on the dataset.
*   **[Act Report](docs/act_report.pdf)**: The analysis based on the golden dataset, comparing results for differents dogs breeds. 

## 💾 Data Output
The final result of this wrangling pipeline is a clean, unified dataset named `twitter_archive_master.csv`. This "Golden Dataset" is automatically generated and stored in the `data/processed/` directory, ready for immediate high-quality analysis and visualization.

## 🚀 Setup & Installation

You can set up the environment using either **Conda** (recommended) or **Pip**.

### Option 1: Using Conda (Recommended)
```bash
conda env create -f environment.yml
conda activate udacity_bda_DataWrangling
````

### Option 2: Using Pip
````bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
````