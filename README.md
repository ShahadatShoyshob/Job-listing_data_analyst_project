# Job Listings Project (Web Scraping + Data Analysis)

A university data science project that **scrapes job listings from TimesJobs**, cleans the data, and performs exploratory analysis and visualisation in a Jupyter Notebook.

This project demonstrates an end‑to‑end pipeline:
1. **Web scraping** job postings (title, company, skills, location, salary, experience, posting age)
2. **Saving** the results into a CSV dataset
3. **Data cleaning & wrangling**
4. **Exploratory Data Analysis (EDA)** + storytelling charts (including a correlation heatmap)
5. **WordCloud** and skills analysis to understand in‑demand technologies

---

## What’s Included

- `Job_Listings_Project.ipynb` — the full notebook (scraping + EDA + charts)
- `job_data.csv` — collected dataset (**1953 rows**, 7 columns)
- `Job_Listings_Project.pdf` — exported report/summary
- `requirements.txt` / `Library requirements.txt` — required Python libraries (as a list)

---

## Dataset Columns

The scraped dataset contains the following fields:

- **Job Title**
- **Company**
- **Skills Required**
- **Job Posted Ago**
- **Location**
- **Salary (Lacs p.a.)**
- **Experience Required (Years)**

---

## Tech Stack

- Python 3.x
- **NumPy**
- **pandas**
- **matplotlib**
- **BeautifulSoup (bs4)**
- **wordcloud**

> Note: The notebook may also use standard libraries such as `requests` (for downloading HTML), and `warnings` for cleaner output.

---

## How to Run (Local)

### 1) Create and activate a virtual environment

**Windows (PowerShell)**
```bash
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**macOS / Linux**
```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 2) Install dependencies

Because `requirements.txt` is a library *list* (not pip format), install manually:

```bash
pip install numpy pandas matplotlib beautifulsoup4 wordcloud requests jupyter
```

### 3) Open the notebook

```bash
jupyter notebook
```

Then open:
- `Job_Listings_Project.ipynb`

---

## Re-Scraping the Data (Optional)

The notebook contains a scraping function that loops through pages of TimesJobs and builds a dataset.
If you re-run scraping today, results may differ because job listings change over time.

**Important:** Scraping should always respect:
- the website’s Terms of Service
- robots.txt rules
- reasonable request rate (avoid heavy traffic)

---

## Outputs

The notebook produces:
- Cleaned dataset (after removing nulls/duplicates)
- Multiple charts (8 charts total, including a **correlation heatmap**)
- WordCloud for skills/keywords
- Insights into job market trends (skills, locations, salary availability, experience distribution)

---
