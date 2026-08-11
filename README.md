# Türkanime Watchlist Scraper

**Personal web scraping and data migration project built with Python and Selenium to extract anime watchlist data from Türkanime, track episode progress, and structure the results for backup and migration.**

---

## Project Overview

This project was created to automate the extraction of personal anime watchlist data from Türkanime.

Instead of manually copying hundreds of titles and watch statuses, the scraper connects to an authenticated Microsoft Edge session, navigates through profile watchlists, extracts anime and episode-level information, and converts the results into structured datasets.

The workflow supports multiple watchlist categories:

- Plan to Watch
- Completed
- Dropped

The scraped data can then be exported into structured CSV and Excel formats and transformed into a format suitable for migration to another tracking platform.

**Tech Stack:**  
Python · Selenium · Pandas · OpenPyXL · Web Scraping · Data Extraction · Data Transformation

---

## Why I Built It

The project started from a simple personal problem:

> **How can I preserve and migrate my anime watch history without manually recreating hundreds of records?**

The solution was to automate the process.

The scraper:

1. connects to an already authenticated browser session,
2. opens the Türkanime profile watchlist,
3. loads paginated watchlist data,
4. identifies anime entries,
5. visits individual anime pages,
6. extracts episode information,
7. determines watch progress,
8. structures the results with Pandas,
9. exports the data for backup or migration.

---

## Scraping Workflow

```text
Authenticated Edge Session
        ↓
Türkanime Profile
        ↓
AJAX Watchlist Pages
        ↓
Anime Entries
        ↓
Individual Anime Pages
        ↓
Episode Progress Extraction
        ↓
Pandas DataFrames
        ↓
CSV / Excel / Migration Format
```

---

## Watchlist Categories

### Plan to Watch

For titles in the planned watchlist, the scraper:

- extracts the anime title and URL,
- visits the anime page,
- determines the total number of available episodes,
- assigns watched progress as zero,
- stores the title in a structured migration dataset.

---

### Completed

For completed anime, the scraper:

- extracts the title and anime URL,
- counts available episodes,
- records the entire episode count as watched,
- prepares the result for structured export.

---

### Dropped

Dropped titles require more detailed progress tracking.

The scraper inspects individual episode rows and distinguishes between watched and unwatched episodes using the page structure.

This allows partial viewing progress to be preserved rather than simply marking the anime as dropped.

---

## Browser Automation

The scraper uses Selenium with Microsoft Edge.

Instead of automating the login process or storing account credentials in the notebook, it connects to an existing authenticated Edge session through remote debugging.

Example setup:

```text
msedge.exe --remote-debugging-port=9222 --user-data-dir="C:\edge-debug-profile"
```

The Selenium driver then connects to:

```text
127.0.0.1:9222
```

This allows the scraper to access authenticated profile data without embedding login credentials in the source code.

---

## Dynamic Content Handling

The Türkanime profile uses dynamically loaded watchlist content.

The scraper interacts with the site's pagination mechanism and waits for the required HTML elements before processing the results.

Selenium is used to handle:

- dynamic AJAX-loaded lists,
- pagination,
- anime detail pages,
- episode lists,
- DOM element detection,
- page-loading delays,
- missing elements and scraping errors.

---

## Episode Progress Extraction

For anime pages containing episode lists, the scraper examines the episode rows and calculates:

- total episodes
- watched episodes
- unwatched episodes
- unknown episode states
- watched episode titles
- unwatched episode titles

For partially watched titles, this allows the original viewing progress to be retained during export.

---

## Data Processing

Pandas is used to transform scraped data into consistent tabular structures.

The detailed scraper output can include fields such as:

```text
list_page
data_id
title_from_list
anime_url
watchlist
anime_title_detail
watched_episodes
total_episodes
unwatched_episodes
unknown_episodes
watched_episode_titles
unwatched_episode_titles
unknown_episode_titles
error
```

The notebook also normalizes outputs from different watchlist categories into the same structure.

---

## Migration Export

A second dataset is generated specifically for watchlist migration.

The scraper transforms the original Türkanime information into fields such as:

```text
Type
Title
Watchlist
Progress
Memo
```

This separates the detailed scraping output from the simpler migration-oriented dataset.

---

## Example Export Dataset

The repository includes:

[`turkanime_plan_export.csv`](data/turkanime_plan_export.csv)

The exported dataset contains **598 records** and fields including:

```text
Type
Title
Year
LastEpWatched
Watchlist
WatchedDate
Rating
Memo
```

This provides a structured representation of the watchlist that can be stored independently from the original website.

---

## Error Handling

Because web scraping depends on page structure and network behavior, the scraper includes basic safeguards for cases such as:

- profile pages failing to load,
- missing watchlist containers,
- anime detail pages without episode lists,
- missing episode links,
- individual anime scraping failures.

Errors can be stored alongside the affected record so that one failed page does not necessarily stop the entire extraction process.

---

## Notebook

The complete implementation is available here:

[`turkanime_scraper.ipynb`](notebook/turkanime_scraper.ipynb)

The notebook contains separate scraping flows for:

- dropped anime
- plan-to-watch anime
- completed anime

---

## Repository Structure

```text
turkanime-watchlist-scraper/
│
├── notebook/
│   └── turkanime_scraper.ipynb
│
├── data/
│   └── turkanime_plan_export.csv
│
└── README.md
```

---

## What This Project Demonstrates

This project demonstrates how web automation can solve a practical personal data problem.

It combines:

**Browser Automation → Dynamic Web Scraping → Episode-Level Data Extraction → Data Transformation → Structured Export**

Beyond the anime use case, the same approach can be applied to other situations where data must be extracted from authenticated, dynamically rendered websites and converted into a reusable structured format.
