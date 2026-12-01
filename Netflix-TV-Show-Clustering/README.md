# Group the TV Shows for a Streaming Catalogue

## Project overview
This project uses unsupervised machine learning to group TV shows using five numerical features: seasons, release year, maturity, number of genres and number of countries.

## Files
- `Netflix_TV_Show_Clustering.ipynb` – Completed project notebook with code, charts, result dictionaries and written answers.
- `netflix_titles.csv` – Supporting catalogue dataset used by the notebook.

## Technologies
Python, Pandas, NumPy, scikit-learn, SciPy, Matplotlib and Google Colab.

## How to run
1. Open the notebook in Google Colab.
2. Upload `netflix_titles.csv` if Colab asks for it.
3. Select **Runtime → Run all**.
4. Wait for all code cells, charts and result dictionaries to finish.

## Important submission note
The assignment asks for exactly one submitted file: the completed `.ipynb` notebook with all outputs visible. The CSV is included in this GitHub project as the supporting dataset, not as an additional assignment submission.

The notebook uses K-Means and Ward hierarchical clustering. Genre tags are not used to build clusters; the `Kids' TV` tag is checked only after clustering to help describe the groups.
