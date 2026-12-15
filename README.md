# Growing Economies, Falling Emissions? — Energy Transition Explorer

An interactive Streamlit app and an analysis notebook that show **which countries grew their economy while clearly
cutting CO₂ emissions, and what changed in their electricity mix.**

- **Repository:** [CMSE830_Final-project](https://github.com/mehady007/CMSE830_Final-project.git)

Mehady Hassan · CMSE 830 Final Project · Michigan State University · Fall 2026

![Tab 1 (One country) of the app: United Kingdom, base year 2005](docs/app_tab1.png)

## Goal

People often hear two opposite claims: *"rich countries are cutting emissions while still growing"* and
*"economic growth always needs more fossil fuel."* This project lets a **non-expert user** (a student, a journalist,
or anyone curious about climate policy) check these claims country by country with real data.

It asks three questions:

1. **Decoupling:** which countries grew GDP while their territorial CO₂ fell by more than 5% (2005→2022), and what
   changed in their electricity mix?
2. **Energy profiles:** how is CO₂ per person related to income and the electricity mix, and which groups of similar
   electricity mixes do countries fall into?
3. **Prediction:** how well do GDP per person and the electricity mix predict a country's CO₂ per person in later
   years (2019–2022), and its decoupling label?

## What the app shows

| Tab | What you can do |
|---|---|
| Start here | How to use the app and the key terms |
| 1 · One country | Pick a country and see its GDP and CO₂ since 2005 and how its electricity mix changed |
| 2 · Compare countries | Choose two years and see every country's GDP change against its CO₂ change |
| 3 · Made here or consumed here? | Compare territorial and consumption-based CO₂ |
| 4 · Energy profiles | Regression of CO₂ per person on income and electricity mix; PCA and k-means groups of electricity mixes, in a 2-D or 3-D view with a year slider |
| 5 · Predict | Compare a country's actual CO₂ per person in 2019–2022 with three models' predictions, and the decoupling labels |
| Data & preparation | Data sources, missing data and preparation decisions |
| Limitations & about | What the numbers cannot tell you |

Hover over a chart for exact values; click a legend entry to hide or show a group.

## The analysis notebook

`energy_transition_analysis.ipynb` holds the whole analysis in one file:

- **Part A · Decoupling:** data collection, initial data analysis, the decoupling label and exploratory analysis.
- **Part B · Energy profiles:** multiple regression, PCA and k-means.
- **Part C · Prediction:** a GDP-only line, multiple linear regression and RBF regression, trained on 2005–2012,
  validated on 2013–2018 and tested once on 2019–2022.

## Data

| Dataset | Provider (original sources) | URL | Licence |
|---|---|---|---|
| CO₂ and Greenhouse Gas Emissions (`owid-co2-data.csv`) | Our World in Data (Global Carbon Project, Maddison Project Database, UN World Population Prospects) | https://github.com/owid/co2-data | CC BY 4.0 |
| Energy (`owid-energy-data.csv`) | Our World in Data (Energy Institute Statistical Review, Ember) | https://github.com/owid/energy-data | CC BY 4.0 |
| Continents (`owid-continents.csv`) | Our World in Data | https://ourworldindata.org/grapher/continents-according-to-our-world-in-data | CC BY 4.0 |

One observation is one country in one year. The files were downloaded on 16 October 2026 and are kept in `data/`.
The app and the notebook each store their own copy of the data they use, so both run offline without `data/`.

## How to use

You need Python 3.11 or newer (tested with Python 3.13). From the project folder, install the packages:

```bash
pip install -r requirements.txt
```

**Run the app.** It opens in your browser at http://localhost:8501.

```bash
streamlit run app.py
```

**Run the notebook.** Install the notebook packages, open it and choose *Run All*. It writes no files unless you set
`SAVE_OUTPUTS = True` in its first code cell (figures and results then go to `outputs/`).

```bash
pip install -r requirements-dev.txt
```

```bash
jupyter notebook energy_transition_analysis.ipynb
```

## Files

```
├── app.py                            # Streamlit app (runs on its own)
├── energy_transition_analysis.ipynb  # full analysis in one notebook (runs on its own)
├── data/                             # the three OWID CSV files
├── docs/                             # app screenshots, and figures and results files from the analysis
├── .streamlit/config.toml            # light theme
├── requirements.txt                  # app packages
├── requirements-dev.txt              # adds Jupyter and the notebook packages
├── AI_DISCLOSURE.md                  # generative-AI use
└── LICENSE                           # MIT (code); data are CC BY 4.0 (Our World in Data)
```

## References

- **Data:** Our World in Data and the original sources listed in the table above (CC BY 4.0).
- **Libraries:** [Streamlit](https://streamlit.io), [pandas](https://pandas.pydata.org), [NumPy](https://numpy.org)
  and [Plotly](https://plotly.com/python/) (app); [Matplotlib](https://matplotlib.org),
  [seaborn](https://seaborn.pydata.org), [SciPy](https://scipy.org), [scikit-learn](https://scikit-learn.org) and
  [Jupyter](https://jupyter.org) (notebook).
- **Course:** CMSE 830 lecture materials, Michigan State University, Fall 2026.

## AI use

Claude Code (Anthropic) was used as a tool for writing and debugging code, building the Streamlit app, formatting
the notebook, figures and slides, and preparing the repository files. How it was used, how
outputs were checked and my own contribution are in [AI_DISCLOSURE.md](AI_DISCLOSURE.md).
