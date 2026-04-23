# Universal Reddit Scraper Suite - Project Overview

## Kya Hai Ye Project?

Ye ek **full-featured Reddit scraper** hai jo bina kisi API key ke Reddit se data scrape karta hai. Posts, comments, images, videos sab kuch download kar sakta hai. Saath mein analytics dashboard, REST API, scheduling, aur plugin system bhi hai.

---

## Technologies Used

| Category | Technology |
|----------|-----------|
| Language | Python 3.8+ |
| Core Data | pandas, requests |
| Async Scraping | aiohttp, aiofiles |
| Web Dashboard | Streamlit |
| REST API | FastAPI, uvicorn |
| Database | SQLite |
| Export | pyarrow (Parquet), openpyxl (Excel) |
| Media | ffmpeg (optional, video+audio) |
| Deployment | Docker, Docker Compose |

---

## Project Structure

```
reddit-scraper/
├── main.py              → CLI entry point, sab commands yahan se chalte hain
├── config.py            → Settings (paths, rate limits, mirrors, env vars)
├── requirements.txt     → Python dependencies
│
├── scraper/
│   └── async_scraper.py → Async scraper (aiohttp) - 10x faster
│
├── analytics/
│   ├── sentiment.py     → Sentiment analysis, keywords, engagement metrics
│   └── subreddit_stats.py → Subreddit metadata (subscribers, rules, mods)
│
├── alerts/
│   └── notifications.py → Discord & Telegram notifications
│
├── api/
│   └── server.py        → FastAPI REST server (port 8000)
│
├── dashboard/
│   └── app.py           → Streamlit web UI (port 8501)
│
├── export/
│   ├── database.py      → SQLite storage, job history, search
│   ├── parquet.py       → Parquet export for DuckDB/warehouses
│   └── cloud.py         → Cloud export utilities
│
├── plugins/
│   ├── __init__.py      → Plugin base class & loader
│   ├── sentiment_tagger.py  → Sentiment score add karta hai
│   ├── deduplicator.py      → Duplicate posts remove karta hai
│   └── keyword_extractor.py → Top keywords extract karta hai
│
├── scheduler/
│   └── cron.py          → Cron-style job scheduling
│
├── search/
│   └── query.py         → Search & filter scraped data
│
├── Dockerfile           → Container image
└── docker-compose.yml   → Full stack (API + Dashboard)
```

---

## Kaise Kaam Karta Hai?

```
User Command
     ↓
  main.py (CLI)
     ↓
  Scraper (sync/async)
  → Reddit mirrors se data fetch karta hai (no API key needed)
  → Posts, comments, media download karta hai
     ↓
  Plugins (optional)
  → Sentiment tagging, deduplication, keyword extraction
     ↓
  Export
  → CSV files (data/r_subreddit/posts.csv, comments.csv)
  → SQLite database (data/reddit_scraper.db)
  → Parquet files (data/parquet/)
     ↓
  Dashboard / API / Alerts
  → Streamlit UI (port 8501)
  → FastAPI REST (port 8000)
  → Discord / Telegram notifications
```

---

## Kaise Use Karte Hain?

### Installation

```bash
pip install -r requirements.txt

# Optional: video+audio ke liye
# Windows: choco install ffmpeg
# macOS:   brew install ffmpeg
# Ubuntu:  sudo apt install ffmpeg
```

### Scraping

```bash
# Full scrape (posts + media + comments)
python main.py python --mode full --limit 100

# Sirf history (fast, no media)
python main.py delhi --mode history --limit 500

# Live monitor (har 5 min check karta hai)
python main.py delhi --mode monitor

# Kisi user ke posts scrape karo
python main.py spez --user --mode full --limit 50

# Dry run (test karo, data save nahi hoga)
python main.py python --mode full --limit 50 --dry-run

# Plugins ke saath
python main.py python --mode full --plugins
```

### Dashboard

```bash
python main.py --dashboard
# Browser mein khulega: http://localhost:8501
```

Dashboard mein 7 tabs hain:
- Overview - Stats & charts
- Analytics - Sentiment & keywords
- Search - Scraped data search karo
- Comments - Comment analysis
- Scraper - Naya scrape shuru karo
- Job History - Purane jobs dekho
- Integrations - API, export, plugins

### REST API

```bash
python main.py --api
# API: http://localhost:8000
# Docs: http://localhost:8000/docs
```

Key endpoints:
- `GET /posts` - Posts list with filters
- `GET /comments` - Comments list
- `GET /subreddits` - Scraped subreddits
- `GET /jobs` - Job history
- `GET /query?sql=...` - Raw SQL queries
- `GET /grafana/query` - Grafana time-series

### Scheduling (Auto Scraping)

```bash
# Har 60 minute mein scrape karo
python main.py --schedule delhi --every 60

# Options ke saath
python main.py --schedule delhi --every 30 --mode full --limit 50
```

### Search & Analytics

```bash
# Data search karo
python main.py --search "credit card" --min-score 100

# Sentiment analysis
python main.py --analyze delhi --sentiment

# Keywords extract karo
python main.py --analyze delhi --keywords
```

### Maintenance

```bash
python main.py --job-history    # Job history dekho
python main.py --backup         # Database backup
python main.py --vacuum         # Database optimize karo
python main.py --export-parquet python  # Parquet export
python main.py --list-plugins   # Available plugins
```

### Docker

```bash
# Build
docker build -t reddit-scraper .

# Single scrape
docker run -v ./data:/app/data reddit-scraper python --limit 100

# Full stack (API + Dashboard dono)
docker-compose up -d
# Dashboard: http://localhost:8501
# API:       http://localhost:8000/docs
```

---

## Data Output Format

### posts.csv
| Column | Description |
|--------|-------------|
| id | Reddit post ID |
| title | Post title |
| author | Username |
| score | Net upvotes |
| num_comments | Comment count |
| post_type | text/image/video/gallery |
| selftext | Post body text |
| sentiment_score | -1.0 to 1.0 (plugins ke saath) |

### comments.csv
| Column | Description |
|--------|-------------|
| comment_id | Comment ID |
| post_permalink | Parent post link |
| author | Username |
| body | Comment text |
| score | Upvotes |
| depth | Nesting level |

### Media
```
data/r_subreddit/
├── posts.csv
├── comments.csv
└── media/
    ├── images/
    └── videos/
```

---

## Environment Variables (Notifications ke liye)

```bash
export DISCORD_WEBHOOK_URL="https://discord.com/api/webhooks/..."
export TELEGRAM_BOT_TOKEN="123456:ABC..."
export TELEGRAM_CHAT_ID="987654321"
```

---

## External Integrations

- **Metabase** - HTTP datasource `http://localhost:8000`
- **Grafana** - JSON API plugin, `/grafana/query` endpoint
- **DuckDB** - Parquet files directly query karo

```python
import duckdb
# Pehle export karo: python main.py --export-parquet python
duckdb.query("SELECT * FROM 'data/parquet/*.parquet'").df()
```

---

## Plugin System

Custom plugin banana:

```python
# plugins/my_plugin.py
from plugins import Plugin

class MyPlugin(Plugin):
    name = "my_plugin"
    description = "Kuch cool karta hai"

    def process_posts(self, posts):
        for post in posts:
            post['my_field'] = "processed"
        return posts
```

Plugin automatically load ho jaata hai `plugins/` folder se.

---

## Key Highlights

- No API keys required - public Reddit mirrors use karta hai
- 10x speed - async scraper with concurrent requests
- Full media support - images, videos, galleries
- Job tracking - complete history with status & errors
- Dry run mode - test without saving
- Plugin system - easily extensible
- Discord/Telegram notifications
- REST API for external tools
- Beautiful Streamlit dashboard
- Docker ready for deployment
