# Spidernet — Web Scraper Dashboard

> A visual dashboard for configuring, running, and exporting web scraping jobs. Built entirely in the browser with a clean terminal-inspired UI.

![HTML](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)

---

## Overview

Spidernet is a professional frontend for managing web scraping jobs. Configure target URLs, CSS selectors, and rate limiting settings — then watch the data extract in real time with per-page progress and a live console log. Export results to CSV or JSON instantly.

The current build runs in **demo mode** using simulated data, ready to be wired to any real scraping backend.

## Features

- **Scraper configuration** — Target URL, max pages, and request delay
- **CSS selector panel** — Toggle extraction fields (title, author, tags, rating, image) via checkboxes
- **Real-time progress** — Progress bar with per-page record count
- **Live console log** — Timestamped event stream with `info`, `ok`, `warn`, and `error` levels
- **Results data table** — Extracted records with overflow truncation
- **Export to CSV** — One-click download of all scraped records
- **Export to JSON** — Pretty-printed JSON download
- **Status indicator** — Idle / Running badge with animated dot

## Getting Started

```bash
git clone https://github.com/YOUR_USERNAME/spidernet.git
cd spidernet
open index.html
```

## Connecting to a Real Backend

Replace the simulated `mockData` in `startScrape()` with a `fetch()` call to your scraping server:

```javascript
const response = await fetch('/api/scrape', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ url, maxPages, delay, selectors })
});
const { records } = await response.json();
results.push(...records);
```

### Recommended Backend Stack

| Tool | Purpose |
|------|---------|
| Node.js + Express | HTTP server |
| Playwright / Puppeteer | Headless browser scraping |
| Cheerio | HTML parsing |
| p-limit | Request concurrency control |

## File Structure

```
spidernet/
├── index.html   # Full dashboard UI + demo logic
└── README.md
```

## Roadmap

- [ ] Real Node.js + Playwright backend
- [ ] Scheduled and recurring scrape jobs
- [ ] Proxy rotation and user-agent spoofing
- [ ] SQLite / PostgreSQL export
- [ ] Pagination and infinite scroll support
- [ ] Dark / Light theme

## License

MIT
