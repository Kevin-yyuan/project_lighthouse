# Project Lighthouse

**End-to-end analytics for a fictional real estate investor: 200 simulated capital projects, validated and loaded into a normalized database, scored for risk, cost and duration, and served to a React dashboard with an AI assistant.**

[![License: MIT](https://img.shields.io/badge/license-MIT-teal.svg)](LICENSE) · [Live app](https://project-lighthouse-ruby.vercel.app/) (free hosting: the API can take 30–60 seconds to wake, and the dashboard shows zeros until it does) · [On kevinyy.com](https://www.kevinyy.com/#p-project-lighthouse)

<p align="center"><img src="docs/dashboard.png" alt="Lighthouse dashboard: 200 projects, 131 high risk, $494.01M total budget, cost by contractor and projects by city" width="760"></p>

## What it shows
- **The problem:** an investor with hundreds of capital projects needs to see which ones are drifting late or over budget before they finish.
- **The approach:** a four-step pipeline (generate, validate and load, predict, serve) behind a Flask API, with a Gemini chat assistant in the React front end.
- **The result:** the live dashboard tracks 200 projects and $494.01M of budget, and flags 131 ongoing projects as at risk (as served on 2026-11-27).

## Run it
```bash
uv venv && uv pip install -r requirements.txt
uv run python 1_generate_data.py && uv run python 2_build_database.py && uv run python 3_enhanced_prediction_model.py
uv run flask --app 4_app run -p 5001     # then: cd frontend && npm install && npm start
```

## How it works
1. `1_generate_data.py` simulates 200 projects with types, budgets, timelines and vendors.
2. `2_build_database.py` validates the CSV against a `pandera` schema, adds schedule and budget variance, and loads `properties`, `vendors` and `projects` into SQLite.
3. `3_enhanced_prediction_model.py` trains three random forests on completed projects: at-risk (late by more than 15 days or over budget), final cost and final duration, then writes predictions for ongoing projects.
4. `4_app.py` serves projects and dashboard analytics; `chatbot_service.py` answers questions over the data with Gemini.

## Data
Synthetic, from `1_generate_data.py`. Cities, contractors and projects are fictional.

## Limits and next steps
- **The printed MAE and R² are in-sample.** The cost and duration scripts score the rows they trained on, which overstates accuracy. A holdout split is the next step.
- **Completed projects show as "N/A"** in the risk chart, because risk is only predicted for ongoing ones.
- **Free hosting sleeps.** The first visit waits for the API.

MIT licensed. By [Kevin Y](https://www.kevinyy.com/).
