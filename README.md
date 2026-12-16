###### Austin Animal Center Analytics: A MongoDB Medallion Pipeline

Final project for **Big Data Tools \& Techniques (Fall 2026)**.

This project loads Austin Animal Center shelter data into **MongoDB**, refines it through a **Bronze → Silver → Gold** Medallion architecture, builds the Gold layer with MongoDB aggregation pipelines, and visualizes the results with **Matplotlib**.

* **Dataset:** [Animal Shelter Analytics (Kaggle, jackdaoud)](https://www.kaggle.com/datasets/jackdaoud/animal-shelter-analytics): 124,120 intakes and 124,491 outcomes, 12 columns each
* **Database:** MongoDB Community Server (runs unchanged on Atlas by changing `MONGO\\\\\\\\\\\\\\\_URI`)
* **Processing:** Python (`pymongo`, `pandas`) in a Jupyter notebook
* **Visualization:** Matplotlib (10 charts, saved to `charts/`)



###### Architecture



Kaggle CSVs ──►  BRONZE ──► SILVER ─►  GOLD ─────────────►  Matplotlib
bronze\_intakes        silver\_intakes            gold\_monthly\_\*           charts/\*.png
bronze\_outcomes       silver\_outcomes           gold\_outcome\_mix
(raw strings +        silver\_stays              gold\_live\_release\_rate
lineage metadata)    (cleaned, typed, joined)  gold\_los\_\* … (12 total)

```

|Layer|What happens|How|
|-|-|-|
|Bronze|CSVs loaded unchanged, plus `\\\\\\\\\\\\\\\_source\\\\\\\\\\\\\\\_file` and `\\\\\\\\\\\\\\\_ingested\\\\\\\\\\\\\\\_at`|`insert\\\\\\\\\\\\\\\_many` in batches|
|Bronze profiling|Row/column counts, empty fields, duplicate rows|`count\\\\\\\\\\\\\\\_documents`, `$objectToArray`, `$group`|
|Silver|10 cleaning rules (duplicates, blanks, date/age parsing, sex split, breed/color normalization)|pandas → `insert\\\\\\\\\\\\\\\_many`, plus indexes|
|Silver join|Each intake matched to its outcome → `silver\\\\\\\\\\\\\\\_stays` with `length\\\\\\\\\\\\\\\_of\\\\\\\\\\\\\\\_stay\\\\\\\\\\\\\\\_days`|`merge\\\\\\\\\\\\\\\_asof` (forward, by `animal\\\\\\\\\\\\\\\_id`)|
|Gold|11 insight tables + a KPI summary|aggregation pipelines ending in `$out`, and `$facet`|
|Visualization|10 charts, each read straight from a Gold collection|`db.gold\\\\\\\\\\\\\\\_\\\\\\\\\\\\\\\*.find()` → Matplotlib|

## Why MongoDB?

1. \\\\\\\*\\\\\\\*Schema-on-read Bronze layer.\\\\\\\*\\\\\\\* Raw records with missing or inconsistent fields go in unchanged, so nothing is lost before cleaning.
2. \\\\\\\*\\\\\\\*Aggregation pipeline.\\\\\\\*\\\\\\\* All Gold tables are computed inside the database, close to the data.
3. \\\\\\\*\\\\\\\*Scale-out.\\\\\\\*\\\\\\\* Replica sets give high availability, and sharding (for example on `animal\\\\\\\\\\\\\\\_id`) spreads the data across machines.
4. \\\\\\\*\\\\\\\*Document model.\\\\\\\*\\\\\\\* Each intake, outcome, or stay is a self-contained event document.

\\\\\\\\---

## How to run (Windows)

1. Install \\\\\\\*\\\\\\\*MongoDB Community Server\\\\\\\*\\\\\\\* (msi) with "Install MongoD as a Service" checked.
2. Install the Python packages from this folder: `pip install -r requirements.txt`
3. Download the Kaggle dataset and put `Austin\\\\\\\\\\\\\\\_Animal\\\\\\\\\\\\\\\_Center\\\\\\\\\\\\\\\_Intakes.csv` and `Austin\\\\\\\\\\\\\\\_Animal\\\\\\\\\\\\\\\_Center\\\\\\\\\\\\\\\_Outcomes.csv` in `data/`.
4. Run `jupyter notebook animal\\\\\\\\\\\\\\\_shelter\\\\\\\\\\\\\\\_mongodb.ipynb`, then \\\\\\\*\\\\\\\*Kernel → Restart Kernel and Run All Cells\\\\\\\*\\\\\\\*.

The notebook can be re-run safely: every collection is dropped and rebuilt. Charts are saved to `charts/` and Gold CSVs to `exports/`.

## Repository layout

```

├── animal\_shelter\_mongodb.ipynb   # the whole pipeline (committed with outputs)
├── charts/                        # 10 PNG charts (created by the notebook)
├── exports/                       # Gold collections as CSV (created by the notebook)
├── requirements.txt
├── README.md
└── data/                          # Kaggle CSVs (not committed; see .gitignore)

```

\\\\\\\\---

## Results

|Layer|Collection|Rows|Columns|
|-|-|-|-|
|Bronze|bronze\\\\\\\\\\\\\\\_intakes|124,120|12|
|Bronze|bronze\\\\\\\\\\\\\\\_outcomes|124,491|12|
|Silver|silver\\\\\\\\\\\\\\\_intakes|124,097|20|
|Silver|silver\\\\\\\\\\\\\\\_outcomes|124,454|20|
|Silver|silver\\\\\\\\\\\\\\\_stays|124,097|28|
|Gold|12 collections|1 – 373 each|2 – 6|

\\\\\\\*\\\\\\\*Cleaning:\\\\\\\*\\\\\\\* removed 19 duplicate intake rows, 4 duplicate intake events, 17 duplicate outcome rows, and 20 outcomes with no outcome type.

\\\\\\\*\\\\\\\*Key findings:\\\\\\\*\\\\\\\* 



• Intakes fell 51% from 2019 (19,726) to 2020 (9,583), the COVID-19 year.

• 47% of dog outcomes and 46% of cat outcomes are adoptions.

• The overall live release rate is 91.9%, above the 90% no-kill benchmark.

• Senior dogs stay 21 days on average, vs. 12 for puppies; senior cats 31 vs. 23 for kittens.

• 95% of animals arriving in Normal condition leave alive, vs. 55% for Sick and 65% for Injured.

• The busiest intake slot is Saturdays at 11:00.

• Most common dog breed: Pit Bull (10,382 intakes, 39% adopted).

• Most common cat breed: Domestic Shorthair (37,994 intakes, 45% adopted).

\\\\\\\* The Medallion architecture took \\\\\\\~124k raw intake and \\\\\\\~124k raw outcome records (Bronze), cleaned and joined them into one document per shelter stay (Silver), and summarized them into 12 Gold collections with MongoDB aggregation pipelines.

\\\\\\\* All analysis ran inside MongoDB (`$group`, `$facet`, `$switch`, `$push`/`$slice`, `$out`). Python only loads the data, applies cleaning rules, and draws the charts.

\\\\\\\* …

## Charts

!\\\\\\\\\\\\\\\[KPIs](charts/01\\\\\\\\\\\\\\\_kpis.png)
!\\\\\\\\\\\\\\\[Monthly flow](charts/02\\\\\\\\\\\\\\\_monthly\\\\\\\\\\\\\\\_flow.png)
!\\\\\\\\\\\\\\\[Outcome mix](charts/03\\\\\\\\\\\\\\\_outcome\\\\\\\\\\\\\\\_mix.png)
!\\\\\\\\\\\\\\\[Live release rate](charts/04\\\\\\\\\\\\\\\_live\\\\\\\\\\\\\\\_release\\\\\\\\\\\\\\\_rate.png)
!\\\\\\\\\\\\\\\[Length of stay by age](charts/05\\\\\\\\\\\\\\\_los\\\\\\\\\\\\\\\_by\\\\\\\\\\\\\\\_age.png)
!\\\\\\\\\\\\\\\[Length of stay distribution](charts/06\\\\\\\\\\\\\\\_los\\\\\\\\\\\\\\\_distribution.png)
!\\\\\\\\\\\\\\\[Condition vs outcome](charts/07\\\\\\\\\\\\\\\_condition\\\\\\\\\\\\\\\_outcome.png)
!\\\\\\\\\\\\\\\[Top breeds](charts/08\\\\\\\\\\\\\\\_top\\\\\\\\\\\\\\\_breeds.png)
!\\\\\\\\\\\\\\\[Intake heatmap](charts/09\\\\\\\\\\\\\\\_intake\\\\\\\\\\\\\\\_heatmap.png)
!\\\\\\\\\\\\\\\[Intake type by year](charts/10\\\\\\\\\\\\\\\_intake\\\\\\\\\\\\\\\_type\\\\\\\\\\\\\\\_by\\\\\\\\\\\\\\\_year.png)




