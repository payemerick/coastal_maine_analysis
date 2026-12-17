# Warming Ocean Temperatures in the Gulf of Maine and Impacts on Cold-Water Fish and Migratory Sea Birds
*Capstone project for the YSE Environmental Data Science Certificate.*
*Author: Payton Emerick · Last updated: Dec 2026*
## Project description
The Gulf of Maine is located in the Atlantic Ocean in the Northeast United States, from Massachusetts to Nova Scotia. The Gulf of Maine is warming at a rate 99% faster than the global oceans due to shifting ocean currents, unique underwater geography, and climate change. Various marine species call this ecosystem home, including cold-water fish such as the Atlantic Herring, White Hake, and American Sand Lance. Many seabird species rely on these cold-water fish for food sources during migratory and breeding seasons. This project explores ocean temperature trends in this region and the impact it has on cold-water fish species capture during seasonal trawl surveys and citizen science sitings of seabirds. 
## Research question
**How has ocean warming in the Gulf of Maine since 2000 altered the distribution and abundance of cold-water forage fish, and how have those changes affected the population size, body condition, and nesting success of migratory seabirds?**
## Data
| File | Description | Source |
|------|-------------|--------|
| `MaineDMR_Trawl_Survey_Tow_Data_2026-11-18.csv` | Seasonal Trawl Survey Tow Data with water temperature and coordinate data in latitude and longitude, one row per trawl. | Maine Department of Marine Resources, https://www.maine.gov/dmr/science/ecology-environment/inshore-trawl-survey
downloaded 11.18.2026 |
| `MaineDMR_Trawl_Survey_Catch_at_Length_Data_2026-11-18.csv` | Seasonal Trawl Survey data with the frequency and length of fish species observed during each trawl event, one row per observation | Maine Department of Marine Resources, https://www.maine.gov/dmr/science/ecology-environment/inshore-trawl-survey
downloaded 11.18.2026 |
| `MaineDMR_Trawl_Survey_Catch_Data_2026-11-18.csv` | Seasonal Trawl Survey data with the number of fish caught, weight, and subsample weight of fish species observed during each trawl event, one row per observation | Maine Department of Marine Resources, https://www.maine.gov/dmr/science/ecology-environment/inshore-trawl-survey
downloaded 11.18.2026 |
| `MaineDMR_Trawl_Survey_Maturity_Data_2026-11-18.csv` | Seasonal Trawl Survey data with the maturity of fish species observed during each trawl event, one row per observation | Maine Department of Marine Resources, https://www.maine.gov/dmr/science/ecology-environment/inshore-trawl-survey
downloaded 11.18.2026 |
## Repository structure
```
stream_temp_project/
├── README.md ← you are here
└── scripts/ ← notebooks, numbered in the order they run
  ├── 0_project_setup.ipynb
  ├── 1_data_cleaning.ipynb
  └── 2_exploratory_data_analysis.ipynb
```
## How to run the code
### All scripts are Google Colab notebooks written in R. Run them in number order:
Install the following packages in R:
- `reader`
- `dplyr`
- `tidyr`
- `ggplot2`
- `janitor`
- `naniar`
- `skimr`
1. `scripts/0_project_setup.ipynb` creates the project folder and subfolders in
Google Drive.
2. `scripts/1_data_cleaning.ipynb` reads all four raw files, reshapes and summarizes, and
joins the data into one file `clean_data/joined_tow_catch.csv` in Google Drive.
3. `scripts/2_exploratory_data_analysis` creates plots to explore the cleaned and joined trawl data to begin to determine relationships between trawl variables.
## Data cleaning steps (`1_data_clean.ipynb`)
1. **Snake Case and Data Type Standardization** using `clean_names()` in the `janitor` package to implement snake case across all 4 datasets and `substr()` to format all dates in YYYY-MM-DD format.
3. **Filtered data to only include fish of interest** with `filter()`. The Catch, Maturity, and Catch at Length data had every fish species observed in the Gulf during each trawl from 2000. Since this project is only interested in the Atlantic Herring, White Hake, and American Sand Lance, I filtered out everything but the 3 species.
4. **Summarized Catch at Length data** by average length, average frequency, and total frequency per species to ensure there was data for each species.
5. **Removed Columns in Catch data** that contained only NA. Within the Catch data, `male_wt_kg` and `female_wt_kg` only contained NA, so these columns were removed using `subset()` and `select()`.
6. **Joined `tow_data_cleaned`, `catch_filtered_clean`, and `catch_length_filtered`** using `left_join()` and selecting on tow data keys. The `catch_filtered` data had 8 observations that were split into two rows, so this data was combined using `group_by()`, `arrange()`, and `fill()` so the datasets could be joined without error of duplicate key values.
7. **Investigated `joined_tow_catch` data** using the `skimr()` package and removed columns that were not needed and had a high missing rate.
8. **Summarized Fish Species Data** by creating a summary table using `summarise()` to compare mean and standard deviation of the fish variables length, frequency, number caught, and weight.
## Exploratory Data Analysis (`2_exploratory_data_analysis.ipynb`)
1. **Created Scatter Plots** for all three fish species number caught vs weight demonstrating positive relationships between the two variables for each species.
2. **Plotted Bar Graphs** of number of fish caught per year for each species.
3. **Created Histograms** of the length of each species.
## Status and next steps
- [x] Set up the project folder and GitHub repository
- [x] Clean and combine the raw data <- in this stage currently.
- [x] Exploratory plots: temperature by year, fish length size by year, bird sitings by year, mapping the data. <- Currently in this step
- [ ] Compare temperature, fish, and bird trends.
