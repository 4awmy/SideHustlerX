# SideHustlerX

> **Status: Blueprint / Looking for Contributors** — Architecture is designed, implementation hasn't started. PRs, ideas, and collaborators welcome!

**SideHustlerX** is an AI-powered side hustle discovery and management platform. It automatically surfaces freelance opportunities, gigs, and micro-income streams that match your skillset — then helps you track, apply, and optimize your pipeline.

---

## Core Features (Planned)

### Opportunity Discovery Engine
- **AI-Powered Scraping**: Uses [ScrapeGraphAI](https://github.com/ScrapeGraphAI/scrapegraphai) to extract structured gig listings from Upwork, Fiverr, Freelancer, Toptal, and niche remote boards using natural language + Pydantic schemas.
- **Skill Matching**: Cross-references listings against your profile to surface the highest-fit opportunities.
- **Rate Intelligence**: Scrapes market rates per skill/category to help you price competitively.

### Pipeline Tracker
- Kanban board for tracking Discovered → Applied → Active → Completed gigs.
- Earnings analytics and time-to-close metrics.

### Smart Alerts
- Notifies you when high-match opportunities appear on monitored platforms.

---

## Technology Stack (Planned)

| Layer | Tools |
| :--- | :--- |
| **Backend** | Python, FastAPI |
| **Scraping / AI Extraction** | ScrapeGraphAI (`scrapegraphai`), ScrapeCraft (visual schema builder) |
| **AI / NLP** | Ollama (local LLM) |
| **Frontend** | Reflex / Streamlit |
| **Deployment** | Docker (Oracle Cloud ARM) |

---

## ScrapeCraft Integration Plan

[ScrapeCraft](https://github.com/ScrapeGraphAI/scrapecraft) will be used during development to visually design and test scraping pipelines before hardcoding them. The `scrapegraphai` Python library will power the production discovery engine.

**Key scrapers to build:**
- `scrapers/upwork.py` — Gig listings by skill tag
- `scrapers/fiverr.py` — Category/subcategory opportunity feed
- `scrapers/rate_intel.py` — Market rate aggregator across platforms

---

## Contributing

This repo is in the blueprint phase — no code exists yet. This is the best time to shape the architecture.

**Good first contributions:**
- Pick a platform scraper and prototype it with ScrapeGraphAI
- Design the Pydantic schemas for opportunity data models
- Propose the dashboard UI layout
- Write the FastAPI skeleton

Open an issue or reach out — all ideas welcome.
