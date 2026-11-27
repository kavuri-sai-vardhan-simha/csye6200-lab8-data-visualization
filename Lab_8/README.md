# Lab 8 – Data Visualization using Python (Matplotlib & Seaborn)

**Student:** Sai Vardhan Simha Kavuri · **Course:** CSYE 6200 / INFO 5100

This lab loads a real dataset into a pandas DataFrame, filters it, and visualizes it with **Matplotlib** and **Seaborn** in a Jupyter notebook running in a conda virtual environment (`info5100`).

## Dataset

**[Wine Quality – red wine](https://archive.ics.uci.edu/dataset/186/wine+quality)** from the UC Irvine Machine Learning Repository (P. Cortez et al., 2009, licensed CC BY 4.0). It has 1,599 red *Vinho Verde* wines, each with 11 physicochemical measurements and a quality score (0–10) given by wine experts. The file is in [`data/winequality-red.csv`](data/winequality-red.csv).

**Question explored:** which chemical properties go with a better-rated wine?

## Visualizations

| # | Chart | Library | Technique |
|---|---|---|---|
| 1 | [Quality score distribution](charts/01_quality_distribution.png) | Seaborn | Count plot |
| 2 | [Alcohol: low vs high quality](charts/02_alcohol_histogram.png) | Matplotlib | Histogram (filtered data) |
| 3 | [Correlation between features](charts/03_correlation_heatmap.png) | Seaborn | Heatmap |
| 4 | [Alcohol vs volatile acidity](charts/04_alcohol_vs_acidity_scatter.png) | Matplotlib | Scatter plot with colour scale |

### 1. How many wines received each quality score?
Most wines are rated 5 or 6. Only 18 are rated 8 and 10 are rated 3.

![Quality distribution](charts/01_quality_distribution.png)

### 2. Alcohol content: high-quality wines are stronger
About 65% of high-quality wines (7–8) have more than 11% alcohol, compared with 19% of low-quality wines (3–4). The averages are 11.5% and 10.2%.

![Alcohol histogram](charts/02_alcohol_histogram.png)

### 3. Correlation heatmap
Quality has the strongest link with **alcohol** (+0.48) and **volatile acidity** (−0.39, the vinegar taste), followed by sulphates (+0.25).

![Correlation heatmap](charts/03_correlation_heatmap.png)

### 4. Best wines: high alcohol and low volatile acidity
The highest-rated wines (green) gather where alcohol is high and volatile acidity is low.

![Alcohol vs volatile acidity](charts/04_alcohol_vs_acidity_scatter.png)

## Repository Structure

```
├── Lab8_DataVisualization.ipynb   Notebook: loading, filtering and the 4 visualizations (with outputs)
├── data/winequality-red.csv       Dataset (UCI Machine Learning Repository)
├── charts/                        The 4 charts exported as PNG images
├── screenshots/                   Environment setup (conda env, package install, Jupyter)
├── requirements.txt               Python packages used
└── README.md
```

## How to Run

Open **Anaconda Prompt**, then run:

```
python -V
conda -V
conda create --name info5100 python=3.12
conda activate info5100
pip install pandas matplotlib seaborn jupyter
jupyter notebook Lab8_DataVisualization.ipynb
```

In Jupyter, choose **Run All**. Each chart is shown in the notebook and saved again to `charts/`.

## Environment Setup

![Conda environment and package installation](screenshots/01_conda_environment.png)
