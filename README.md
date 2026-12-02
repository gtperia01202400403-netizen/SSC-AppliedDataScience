# Student Stress Check

A Streamlit web application for university student stress reflection and campus-level survey exploration, built around a published dataset of **610 university students** (University of Anbar, Iraq; Mendeley Data DOI: `10.17632/428whwsk6c.2`).

## Features

- **Centered Landing Dashboard & Interactive Tree:** Starts on a calm botanical hero view with a pulsing aura, swaying tree illustration, clear click prompt, and hook line. Clicking the tree transitions directly into the 15-statement self-check.
- **15-Statement Self-Check & Results:** Covers all 15 questionnaire items across four stress areas (**Exams & sleep**, **Studying**, **Money**, and **Friends & campus life**, plus item Q14 in total score and the social/campus card), preset profile previews (**Lower**, **Moderate**, **Higher**), live progress bar, Euclidean centroid matching, dimension score vs. survey average bars with percentile rankings, non-clinical guidance, and **Back to Main Dashboard** navigation.
- **Campus Insights:** Displays survey summary metrics, three-group profile distribution, interactive group comparisons (Mann-Whitney U tests with `N >= 30` and `p < 0.01` threshold), and stress group breakdowns.
- **About:** Explains the data source, methodology, limitations, privacy-by-design (no user responses stored; precomputed `models/reference.json` and `models/insights.json`), and support resources.
- **Ambient Particles & Botanical Design:** Uses a frosted top navigation bar (`Self-Check`, `Campus Insights`, `About`) and continuous floating botanical particles with no particle toggle switch.

## Project Structure

- `app/app.py` — Streamlit entry point, navigation setup, CSS/particle/top-bar initialization.
- `app/ui.py` — Design tokens, SVG tree + data URI, always-on canvas particle script (with CSS spore fallback), and top navigation bar.
- `app/views/self_check.py` — Landing tree hero, 15-item questionnaire, scoring display, and results view.
- `app/views/insights.py` — Campus Insights charts, group comparisons, and methodology notes.
- `app/views/about.py` — Project overview, dataset citation, methodology, privacy, and support guidance.
- `src/data_loader.py` — Survey loading, encoding, and dimension/total score helpers.
- `src/scoring.py` — Centroid assignment, percentile ranking, and `models/reference.json` generator.
- `src/insights.py` — Group statistics and pairwise comparisons generator for `models/insights.json`.
- `models/` — Precomputed `reference.json` and `insights.json` summary artifacts.
- `data/raw/` — Reference survey files (`Raw_dataset.xlsx`, `Encoded_dataset.xlsx`, `Clustering_dataset.xlsx`, `Student_Stress_Questionnaire.docx`).
- `tests/` — Verification scripts (`test_scoring.py`, `test_insights.py`).
- `.streamlit/config.toml` — Theme and layout configuration.
- `requirements.txt` — Runtime dependencies for Streamlit Community Cloud.

## Deploying to Streamlit Community Cloud

1. Extract this ZIP archive and upload its contents to your GitHub repository.
2. Connect the repository to [Streamlit Community Cloud](https://share.streamlit.io/).
3. Set the **Main file path** to `app/app.py`.
4. Click **Deploy**.
