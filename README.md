# Movie Data Analysis

Exploratory data analysis of movie records using Python, Pandas, NumPy, and Matplotlib.

## Dataset
`movie_data.csv` contains 500 synthetic sample movie records with release year, genre, runtime, budget, revenue, rating, vote count, and popularity.

**Important:** The dataset is synthetic. Movie titles are placeholders and do not represent real movies or actual box-office data.

## Project workflow
1. Load and inspect the dataset
2. Check data types, missing values, and duplicates
3. Analyze genre counts and average ratings
4. Explore release-year trends
5. Visualize rating and runtime distributions
6. Examine budget versus revenue
7. Explore popularity versus vote count
8. Answer the questions in `questions.txt`

## Files
- `movie_data.csv` — dataset
- `Movie_Data_Analysis.ipynb` — complete analysis notebook
- `questions.txt` — assignment questions
- `README.md` — project documentation
- `requirements.txt` — required packages

## Run
```bash
pip install -r requirements.txt
jupyter notebook Movie_Data_Analysis.ipynb
```

Run the notebook from the same folder as `movie_data.csv`.
