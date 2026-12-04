# UNIKO TaskForge — GitHub Upload and Run Guide

**Innodata AI Hackathon · Track 1: Coding Task Factory**

This upload kit contains the TaskForge source archive and two GitHub Actions workflows:

- `main.yml` — validates Python, tests, builds the app image, and smoke-tests Docker Compose.
- `full-pipeline.yml` — when manually started, extracts the source ZIP if needed, runs the five-task Anthropic generation pipeline, builds all five task images, runs Harbor NOP/Oracle checks, and uploads task/report artifacts.

## Upload from Android

1. Extract `TaskForge_Final_Ready_Kit.zip` on your phone.
2. Open your repository `ununn658-bot/Taskforge-` on GitHub.
3. Choose **Add file → Upload files**.
4. Upload `UNIKO_TaskForge_Innodata_Project.zip` to the repository root, replacing the previous ZIP.
5. Upload this `README.md` to the repository root, replacing the previous README.
6. Upload `.github/workflows/main.yml` to the existing `.github/workflows/` folder, replacing `main.yml`.
7. Upload `.github/workflows/full-pipeline.yml` into the same folder as a new file.
8. Commit the changes to `main`.

## Required secure credential

Before running the full generation workflow, add an Anthropic API key as a GitHub Actions repository secret:

**Settings → Secrets and variables → Actions → New repository secret**

- Name: `ANTHROPIC_API_KEY`
- Secret: paste your key directly into GitHub's secret form.

Never paste the key into ChatGPT, source code, README, `.env` committed to GitHub, or screenshots. API generation may incur charges; confirm billing/credits first.

## Run the complete pipeline

1. Open **Actions** in the repository.
2. Select **UNIKO TaskForge Full Pipeline**.
3. Tap **Run workflow**.
4. Keep `run_harbor` enabled.
5. Wait for the workflow. It should clone Click, record its full commit SHA, run baseline tests, request exactly five tasks, validate patches/tests, build five Docker images, and execute Harbor NOP/Oracle checks.
6. Download the `taskforge-run-*` artifact from the workflow run. It contains generated task packages and reports.

A successful basic validation workflow is not proof that task generation or Harbor evaluation completed. Only mark those gates complete when the full-pipeline run has successful logs and the expected NOP/Oracle rewards.

## Current local verification

The project source was compiled and its five unit tests passed in the available inspection environment. Docker Engine is not installed in that environment, and no Anthropic API key was supplied, so live generation and Harbor execution have not been claimed here.
