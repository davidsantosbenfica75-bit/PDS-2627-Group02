# What makes a music artist successful?
Programming for Data Science 2026/2027 — Group 02

This project explores an all-time music streaming dataset using Python and Jupyter Notebook. It includes data cleaning and exploratory analysis (4.1), Wikipedia-based geographic enrichment and two interactive maps (4.2), and a rule-based interactive artist recommender (4.3).

## Files
- Group02_PDS_2627.ipynb — complete notebook.
- artist_streams.csv — original dataset provided for the assignment.
- artist_locations.csv — saved Wikipedia scraping results (500 records; 489 usable locations).

## How to run
1. Keep the notebook and both CSV files in the same folder.
2. Open the notebook using Jupyter Notebook or JupyterLab.
3. Use the Python environment with pandas, matplotlib, seaborn, requests, beautifulsoup4 and Plotly 5.24.1 or later. Package versions are printed in the notebook.
4. Keep RUN_SCRAPING = False and RETRY_UNMATCHED = False to use the saved geographic results.
5. Restart the kernel and run all cells.
6. In section 4.3, select an artist in the dropdown to view five recommendations and compare their total streams.

The artist recommendation score uses genre (5 points), country (2), language (1) and similarity of collaboration share (up to 2). The weights are rules chosen for the project, not a trained model.

The interactive charts should be explored in Jupyter; the GitHub preview may not run all interactive features.
