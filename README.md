# World Happiness Analysis

What makes some countries happier than others? This project explores the 2020 World Happiness Report, using data visualization to show how wealth, social support, health and freedom relate to happiness across 153 countries.

![Scatter plot of GDP per capita against happiness score, colored by region](images/gdp-vs-happiness.png)

## Key findings

- **Wealth, social support and health go hand in hand with happiness.** Each has a strong correlation with the happiness score: GDP per capita (0.78), social support (0.77) and life expectancy (0.77).
- **Freedom matters too, but less strongly,** with a correlation of 0.59.
- **There is a clear regional gap.** North America and ANZ (7.17) and Western Europe (6.90) have the highest average scores, while South Asia (4.48) and Sub-Saharan Africa (4.38) have the lowest.

These are correlations, so they show which factors move together rather than what causes happiness.

![Heatmap of correlations between happiness, GDP, social support, life expectancy and freedom](images/correlation-heatmap.png)

## Visualizations

The notebook contains eight charts, each answering a different question:

| Chart | What it shows |
| --- | --- |
| Bar plot | Average happiness by region |
| Grouped bar plot | GDP and social support by region |
| Heatmap | Correlations between the key factors |
| Histogram | Spread of happiness scores worldwide |
| Pie chart | Share of countries from each region |
| Treemap | Social support by region |
| Scatter plot | GDP against happiness, sized by life expectancy |
| Density plot | Distribution of freedom scores by region |

## Built with

Python, pandas, Matplotlib, seaborn, squarify and Jupyter Notebook

## Run it locally

```bash
git clone https://github.com/ABarqawi9/World-Happiness-Analysis-Data-Visualization-.git
cd World-Happiness-Analysis-Data-Visualization-
python3 -m venv .venv
source .venv/bin/activate
pip install pandas numpy matplotlib seaborn squarify notebook
cp "2020 dataset.csv" 2020.csv
jupyter notebook main.ipynb
```

The copy step is needed because the notebook loads the data from a file named `2020.csv`. On Windows, use `python` instead of `python3` and activate the environment with `.venv\Scripts\activate`.

## Repository contents

- [`main.ipynb`](main.ipynb): the analysis and all charts
- [`2020 dataset.csv`](2020%20dataset.csv): the dataset
- [`DV report.pdf`](DV%20report.pdf): the written report
- [`World Happiness Analysis pptx.pdf`](World%20Happiness%20Analysis%20pptx.pdf): the presentation slides

## Data source

[World Happiness Report dataset](https://www.kaggle.com/datasets/mathurinache/world-happiness-report) on Kaggle

## Author

**Abdelrahman Barqawi** · [GitHub](https://github.com/ABarqawi9)
