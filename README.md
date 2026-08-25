# Karnataka Agriculture Data Analysis 🌾

Exploratory Data Analysis (EDA) of agricultural data across Karnataka, India.
The project focuses on data cleaning, outlier detection, and extracting insights
about crops, soil types, and weather patterns using Python.

## 📊 About the Data

- **Dataset:** `data_season.csv`
- **Records:** 3,158 rows × 12 columns
- **Columns:** `Year`, `Location`, `Area`, `Rainfall`, `Temperature`,
  `Soil type`, `Irrigation`, `yeilds`, `Humidity`, `Crops`, `price`, `Season`

| Column       | Description                          |
|--------------|--------------------------------------|
| `Year`       | Year of cultivation (2004–2017)      |
| `Location`   | City/district (30 unique locations)  |
| `Area`       | Cultivated area                      |
| `Rainfall`   | Rainfall amount (mm)                 |
| `Temperature`| Temperature                          |
| `Soil type`  | Soil category (25 types)             |
| `Irrigation` | Irrigation method (6 types)          |
| `yeilds`     | Crop yield                           |
| `Humidity`   | Humidity level                       |
| `Crops`      | Crop name (18 crops)                 |
| `price`      | Crop price                           |
| `Season`     | Kharif / Rabi / Zaid                 |

## 🧰 Tech Stack

- Python 3
- pandas, numpy
- matplotlib, seaborn

## 🔍 What This Project Does

1. **Data loading & exploration** — `df.info()`, handling missing values
   (the `Soil type` column contains 309 missing values), and duplicate checks.
2. **Outlier detection & cleaning**
   - **Rainfall:** replaced sub-500 mm values with the city/season mean.
   - **Temperature:** identified unrealistic values (125–225 °F) and converted
     them to Celsius; replaced values over 50 °C with reasonable means and
     dropped remaining anomalies.
3. **Distribution analysis** — scatter plots, bar charts, and pie charts for
   rainfall, temperature, area, crops, soil types, and locations.
4. **Location-focused insights** — deep-dive into Hassan, Mangalore, and
   Madikeri for crop/soil distribution and environmental factors.

## 💡 Key Findings

- **Hassan** leads in cultivating 9 of 13 crops; its most common crop is
  **Coconut** and its most common soil type is **Alluvial**.
- Average rainfall: **Mangalore > Hassan > Madikeri**.
- Average temperature: **Mangalore > Hassan > Madikeri**.
- Average area: **Madikeri > Hassan > Mangalore**.
- Coffee area: Mangalore > Hassan > Madikeri; Pepper area: Madikeri > Hassan > Mangalore.
  Differences in cultivated area explain the higher coffee/pepper production.

## 🚀 Getting Started

1. Clone the repository:
```bash
   git clone https://github.com/YOUR_USERNAME/YOUR_REPO.git
