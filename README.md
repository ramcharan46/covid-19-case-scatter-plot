# COVID-19 Case Scatter Plot — PRO-C103

Uses Pandas and Plotly Express to plot cases by date and color the points by country.

## Setup and usage

Use Python 3 and run commands from the repository root. A virtual environment keeps the project dependencies isolated.

Supply a CSV named `data1.csv.csv` with `date`, `cases` and `country` columns or point the script to your own CSV. The expected dataset is absent.

```sh
python -m pip install pandas plotly
python coronagraph.py
```

## Repository contents

- [coronagraph.py](coronagraph.py)
