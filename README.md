# Household Power Consumption Analysis

A data analysis project that explores and analyzes household electricity consumption using real-world power usage data.

This project calculates key energy metrics, performs exploratory data analysis (EDA), and extracts insights from time-series electricity consumption data.

Repository:
[https://github.com/harisawan115](https://github.com/harisawan115)

Notebook File:
`project.ipynb`

---

## Project Objective

The goal of this project is to:

* Analyze household electricity consumption patterns
* Calculate average power usage
* Perform exploratory data analysis
* Extract meaningful insights from energy data

---

## Dataset Description

The dataset contains household power consumption measurements including:

* Date
* Time
* Global_active_power (kW)
* Global_reactive_power
* Voltage
* Global_intensity
* Sub_metering_1
* Sub_metering_2
* Sub_metering_3

The key feature analyzed in this project is:

**Global_active_power (kilowatts)**

## Key Result

The average household electricity consumption was calculated using:

```python
average_consumption_kw = df['Global_active_power'].mean()
average_consumption_wh = average_consumption_kw * 1000

print(f"\nOn average, each household consumes {average_consumption_kw:.4f} kW or {average_consumption_wh:.2f} Watts of power.")
```

### Final Output

On average, each household consumes:

**1.1381 kW**
or
**1138.12 Watts**

This represents the average active power usage per household based on the dataset.

---

## Project Workflow

### 1. Data Loading

* Load dataset using Pandas
* Inspect structure and missing values

### 2. Data Cleaning

* Handle missing values
* Convert data types
* Combine Date and Time into datetime format (if applicable)

### 3. Exploratory Data Analysis (EDA)

* Descriptive statistics
* Power consumption distribution
* Time-based consumption patterns
* Visualization using Matplotlib and Seaborn

### 4. Statistical Analysis

* Mean consumption
* Aggregated insights
* Consumption comparison

---

## Installation

Clone the repository:

```bash
git clone https://github.com/harisawan115/household-power-analysis.git
cd household-power-analysis
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run the notebook:

```bash
jupyter notebook
```

Open:

```
project.ipynb
```

---

## Technologies Used

* Python 3.x
* NumPy
* Pandas
* Matplotlib
* Seaborn
* Jupyter Notebook

---

## Insights

* Average household power usage ≈ 1.1381 kW
* Consumption trends vary over time
* Energy distribution patterns can be visualized using histograms and line plots

This project demonstrates practical data analysis skills using real-world energy consumption data.

---

## Future Improvements

* Time-series forecasting using ARIMA or LSTM
* Monthly and yearly aggregation analysis
* Peak usage detection
* Energy consumption prediction model

---

## Author

Haris Awan
GitHub: [https://github.com/harisawan115](https://github.com/harisawan115)
