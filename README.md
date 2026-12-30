# Rain prediction

Will it rain tomorrow? This project trains a model that answers that question with the weather measured today, and serves it as a web service.

It is my first capstone project for [ML Zoomcamp](https://github.com/DataTalksClub/machine-learning-zoomcamp).

## Problem

An automatic irrigation system waters a garden every morning. When it rains, that water is wasted.

To avoid it, the system can ask one question every night: **by 9 am tomorrow, will the last 24 hours have brought more than 1 mm of rain?**

- If the answer is yes, it skips the morning watering.
- If the answer is no, it waters as usual.

This is a binary classification problem. The model receives the measurements of the day (temperature, humidity, pressure, wind, rain and sunshine) and returns the probability of rain. The irrigation system gets that probability from a web service and decides.

The model can be wrong in two ways:

- It misses the rain, and the system wastes water.
- It announces rain that never comes, and the garden spends one day without water.

## Data

The dataset is [Rain in Australia](https://www.kaggle.com/jsphyg/weather-dataset-rattle-package): daily weather observations from 49 Australian stations between 2007 and 2017. I use the eight capital cities: 25,014 rows.

The file is already in this repository: [`data/weatherAUS.csv`](data/weatherAUS.csv).

Each row is one day in one city. These are the 19 variables that the model uses, and the target:

| Variable | Meaning |
|---|---|
| `location` | City |
| `month` | Month, taken from the date |
| `mintemp`, `maxtemp` | Minimum and maximum temperature of the day (°C) |
| `temp9am`, `temp3pm` | Temperature at 9 am and at 3 pm (°C) |
| `rainfall` | Rain in the 24 hours up to 9 am (mm) |
| `raintoday` | "yes" if `rainfall` is more than 1 mm |
| `sunshine` | Hours of bright sunshine in the day |
| `windgustdir`, `windgustspeed` | Direction and speed (km/h) of the strongest gust of the day |
| `winddir9am`, `winddir3pm` | Wind direction at 9 am and at 3 pm |
| `windspeed9am`, `windspeed3pm` | Wind speed at 9 am and at 3 pm (km/h) |
| `humidity9am`, `humidity3pm` | Relative humidity at 9 am and at 3 pm (%) |
| `pressure9am`, `pressure3pm` | Atmospheric pressure at 9 am and at 3 pm (hPa) |
| `raintomorrow` | **Target:** the `raintoday` of the next day |

Source of the observations: Australian Bureau of Meteorology. Copyright Commonwealth of Australia 2010, Bureau of Meteorology.

## Exploratory data analysis

The full analysis is in [`notebook.ipynb`](notebook.ipynb). The main findings:

- It rains after 23% of the days, so the classes are not balanced.
- Sunshine and humidity at 3 pm are the strongest variables. With more than 80% of humidity at 3 pm, it rains 9 out of 10 times.
- After a rainy day, it rains again 47% of the time. After a dry day, 16%.
- Each city has its own rainy season: Darwin from December to March, Perth from June to September.

## Files

| File | Content |
|---|---|
| `data/weatherAUS.csv` | Dataset |
| `notebook.ipynb` | Data preparation and exploratory data analysis |
| `pyproject.toml`, `uv.lock` | Dependencies |

## Environment

The project uses [uv](https://docs.astral.sh/uv/) to manage the dependencies.

```bash
git clone https://github.com/afzo1/rain-prediction.git
cd rain-prediction
pip install uv
uv sync
```

`uv sync` creates a virtual environment in `.venv` and installs the versions saved in `uv.lock`. To activate it:

```bash
source .venv/bin/activate
```

On Windows, use `.venv\Scripts\activate`.

Then open the notebook:

```bash
jupyter notebook notebook.ipynb
```
