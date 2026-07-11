# MovieFrame

[![Python](https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Docker](https://img.shields.io/badge/Docker-ready-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)
[![Selenium](https://img.shields.io/badge/Selenium-Automation-43B02A?logo=selenium&logoColor=white)](https://www.selenium.dev/)
[![MongoDB](https://img.shields.io/badge/MongoDB-supported-47A248?logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![Platform](https://img.shields.io/badge/Platform-Railway-0B0D0E?logo=railway&logoColor=white)](https://railway.app/)
[![Issues](https://img.shields.io/github/issues/ADiBariya/MovieFrame)](https://github.com/ADiBariya/MovieFrame/issues)
[![Last Commit](https://img.shields.io/github/last-commit/ADiBariya/MovieFrame)](https://github.com/ADiBariya/MovieFrame/commits/main)

MovieFrame is a Python automation project that scrapes cinematic frames from [film-grab.com](https://film-grab.com), prepares images for posting, and publishes them to X (Twitter) using Selenium browser automation.

It includes duplicate detection, persistent post tracking, and deployment-ready configuration for container platforms such as Railway.

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Architecture](#architecture)
- [Repository Structure](#repository-structure)
- [Tech Stack](#tech-stack)
- [Prerequisites](#prerequisites)
- [Environment Variables](#environment-variables)
- [Installation](#installation)
- [Running Locally](#running-locally)
- [Running with Docker](#running-with-docker)
- [Deployment (Railway)](#deployment-railway)
- [How Duplicate Prevention Works](#how-duplicate-prevention-works)
- [Troubleshooting](#troubleshooting)
- [Security Notes](#security-notes)
- [Contributing](#contributing)

## Overview

The bot workflow is:

1. Crawl movie posts from FilmGrab.
2. Extract frame image URLs.
3. Skip already-used frames using hash-based tracking.
4. Download and optimize one frame image.
5. Open X compose flow with Selenium.
6. Upload image and post tweet text.
7. Store post hash in MongoDB/local tracking to avoid reposting.

## Features

- FilmGrab scraping for movie frames
- Automatic random frame selection from scraped posts
- Image normalization and compression before upload
- X posting automation using Chromium + Selenium
- Cookie-based login flow for automated posting
- Duplicate post prevention using deterministic hashes
- Persistent storage support with MongoDB
- Container-ready runtime with Docker
- Railway deployment config included

## Architecture

- `main.py` orchestrates crawling, selection, image download, and the main execution loop.
- `movie.py` provides structured scraping helpers (`FilmFrame` dataclass + extraction logic).
- `twitter_poster.py` handles Selenium browser automation and posting to X.
- `posted.json` / MongoDB collection keeps track of posted content hashes.

## Repository Structure

```text
.
├── .env.example
├── .gitignore
├── Dockerfile
├── main.py
├── movie.py
├── twitter_poster.py
├── dupli.py
├── posted.json
├── railway.toml
├── requirements.txt
├── twitter_cookies.txt
└── README.md
```

## Tech Stack

- Python 3.11+
- Selenium (Chromium WebDriver automation)
- BeautifulSoup4 (HTML parsing)
- Requests (HTTP client)
- Pillow (image processing)
- python-dotenv (environment loading)
- PyMongo (post tracking backend)
- Docker (container packaging)

## Prerequisites

- Python 3.11 or newer
- Chromium and ChromeDriver (if running outside Docker)
- Valid X session cookies for automated login
- Optional: MongoDB database for post deduplication storage

## Environment Variables

Create a `.env` file from `.env.example`:

```bash
cp .env.example .env
```

Example configuration:

```dotenv
NVIDIA_API_KEY=your-nvidia-api-key-here
TWITTER_API_KEY=your-api-key
TWITTER_API_SECRET=your-api-secret
TWITTER_ACCESS_TOKEN=your-access-token
TWITTER_ACCESS_SECRET=your-access-token-secret
TWITTER_BEARER_TOKEN=your-bearer-token
REDDIT_CLIENT_ID=your-reddit-client-id
REDDIT_CLIENT_SECRET=your-reddit-client-secret
TRENDS_GEO=IN
POST_INTERVAL_HOURS=1
MONGO_URI=your-mongodb-uri
PROXY=
```

Note: not all variables are required for every code path. The active posting flow relies primarily on Selenium cookies and optional MongoDB persistence.

## Installation

```bash
git clone https://github.com/ADiBariya/MovieFrame.git
cd MovieFrame
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

## Running Locally

```bash
python main.py
```

The runtime loop executes a posting cycle and then waits three hours before retrying.

## Running with Docker

Build image:

```bash
docker build -t movieframe:latest .
```

Run container:

```bash
docker run --env-file .env -v $(pwd)/logs:/app/logs movieframe:latest
```

If you use cookie files or local state files, mount them into the container as needed.

## Deployment (Railway)

This repository includes `railway.toml` configured to:

- Build from `Dockerfile`
- Start with `python main.py`
- Restart on failure

Typical Railway flow:

1. Create a Railway project.
2. Connect this GitHub repository.
3. Add required environment variables.
4. Deploy.

## How Duplicate Prevention Works

MovieFrame avoids reposting with hash-based checks:

- A hash is generated from image path + tweet text (and/or source URL flow).
- Existing hashes are checked in storage (`posted` collection or local JSON).
- If hash exists, the post is skipped.
- On successful post, hash is persisted.

## Troubleshooting

- Selenium cannot locate browser or driver
  - Ensure Chromium and ChromeDriver are installed and paths are valid.
  - Docker is recommended for consistent runtime setup.

- Redirected to login on X
  - Refresh and export valid cookies again.
  - Ensure cookie domain and flags are compatible.

- Image upload fails
  - Confirm downloaded file exists and is valid.
  - Check network restrictions or proxy settings.

- No frames found during scraping
  - FilmGrab markup may have changed.
  - Update selectors in scraping functions.

## Security Notes

- Do not commit `.env` or private credentials.
- Do not commit active session cookies.
- Rotate credentials regularly.
- Use least-privilege database/API access.

## Contributing

Contributions are welcome:

1. Fork the repository
2. Create a feature branch
3. Make focused changes
4. Open a pull request with clear context

---

For future improvements, consider adding tests, consolidating duplicate logic between modules, and extracting constants/config into a shared configuration module.
