# Investigating Netflix Movies

Exploratory data analysis of Netflix titles, focused on movies released in the 1990s.

![Netflix popcorn](redpopcorn.jpg)

## Overview

This project analyzes a dataset of Netflix shows and movies to uncover trends in 1990s cinema. It was completed as part of the DataCamp "Investigating Netflix Movies" guided project.

The goal is to help a production company specializing in nostalgic styles understand the 1990s movie landscape on Netflix—specifically, the most common movie duration and how many short action movies exist from that decade.

## Repository Structure

```
Investigating Netflix Movies/
├── notebook.ipynb    # Jupyter notebook with the full analysis
├── netflix_data.csv   # Dataset of Netflix titles
├── redpopcorn.jpg    # Header image used in the notebook
└── README.md         # Project documentation
```

## Dataset

`netflix_data.csv` contains 4,812 Netflix titles with the following columns:

| Column | Description |
|--------|-------------|
| `show_id` | The ID of the show |
| `type` | Type of show (`Movie` or `TV Show`) |
| `title` | Title of the show |
| `director` | Director of the show |
| `cast` | Cast of the show |
| `country` | Country of origin |
| `date_added` | Date added to Netflix |
| `release_year` | Year of release |
| `duration` | Duration of the show in minutes |
| `description` | Brief description of the show |
| `genre` | Show genre |

## Analysis

The notebook performs the following steps:

1. **Load the data** into a pandas DataFrame.
2. **Filter** to `Movie` entries released between 1990 and 1999 (inclusive), yielding 183 movies.
3. **Find the most frequent movie duration** in the 1990s using the mode of the `duration` column.
4. **Count short action movies** — 1990s action movies with a duration of less than 90 minutes.

## Results

| Question | Answer |
|----------|--------|
| Most frequent movie duration in the 1990s | **94 minutes** |
| Number of short action movies (< 90 min) in the 1990s | **7** |

The 1990s movie selection is dominated by Action (48), Dramas (44), and Comedies (40).

## Getting Started

### Prerequisites

- Python 3.8+
- Jupyter Notebook or JupyterLab
- pandas

Install dependencies:

```bash
pip install pandas jupyter
```

### Run the notebook

```bash
jupyter notebook notebook.ipynb
```

Then run all cells to reproduce the analysis.

## License

This project is for educational purposes. The dataset is used for learning and is not intended for redistribution.
