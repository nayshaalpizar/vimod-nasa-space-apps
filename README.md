# Vimod: Wildfire Prevention Web App

NASA Space Apps Challenge 2026, San José, Costa Rica (November 14–15).
Team "Hackermonkeys", 6 members.

[Web app](https://vimod-hackermonkeys.streamlit.app/) · [Video](https://youtu.be/A4GT6ndg1G8)

## Challenge
**Harmonization of MODIS and VIIRS Hot Spots.** The two satellite sensors detect fire activity differently, so their records cannot be compared directly.

## Solution
Vimod is a web app to support wildfire prevention for farmers, park rangers and civilians in Costa Rica, with a focus on Guanacaste.

## My role
I cleaned, analyzed and harmonized the data with Python in Google Colab.

## Process
1. **Cleaning** (`01_data_cleaning.ipynb`): combined 54 files (154,514 rows), unified the confidence scale and kept vegetation fires (152,186 rows).
2. **Harmonization** (`02_harmonization.ipynb`): kept nominal and high confidence detections (137,527), grouped them by week and conservation area, and compared three methods (training 2012–2018, test 2019–2025).

## Results
- VIIRS S-NPP recorded 4.47 times more detections than MODIS in the overlap period (log-scale correlation: 0.85).
- A fixed conversion factor had the lowest weighted annual error (22.7%). The mean national annual error was 12.3%.
- Activity is concentrated between February and April.

## Limitations
Satellite detections are not the same as confirmed fires. The years 2000 and 2026 are incomplete.

## Data
[NASA FIRMS](https://firms.modaps.eosdis.nasa.gov/download/): MODIS, VIIRS S-NPP and VIIRS NOAA-20 data for Costa Rica, 2000–2026. Data files are not included.

## How to run
1. Put the FIRMS CSV files in Google Drive, in `NASA SPACE APPS 2026/DATOS_CSV`.
2. Run `01_data_cleaning.ipynb`, then `02_harmonization.ipynb` in Google Colab.
