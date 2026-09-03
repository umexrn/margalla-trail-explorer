# Margalla Trail Explorer

A standalone web app for browsing Margalla Hills hiking trails, planning group hikes, and generating shareable "hike plan" receipts — styled for Instagram Stories — with live weather-based hazard checks. No accounts, no backend, no database.

**Live demo:** https://umexrn.github.io/margalla-trail-explorer/

## Features

- **Browse 6 official Margalla Hills trails** with length, elevation, difficulty, description, and wildlife you might encounter along the way
- **Plan a hike** — pick a date, time, number of people, and names, all without creating an account
- **Live weather hazard check** — pulls a real 16-day forecast (via Open-Meteo) for the selected date and flags trail conditions as Clear, Caution, or Hazardous based on expected rainfall
- **Shareable receipt image** — generates a 9:16 image (Instagram Stories-ready) with the trail name, date, time, hazard status, and group names, rendered entirely client-side
- **Custom photo option** — swap the receipt background for your own photo instead of the trail's default image
- **Native share / download** — share directly to WhatsApp, Instagram, or any app via the Web Share API, or just download the PNG
- **Fully responsive** — works on desktop, tablet, and mobile

## Tech Stack

- HTML5
- CSS3 (custom, no frameworks)
- Vanilla JavaScript (no build tools)
- [html2canvas](https://html2canvas.hertzen.com/) for client-side receipt image generation
- [Open-Meteo](https://open-meteo.com/) for free, no-key-required weather forecasts
- Google Fonts (League Spartan) + a custom display font (Horizon) for branding

## How It Works

Trail data lives in a static `trails.json` file — no database, no server. When a user plans a hike, the app fetches a live weather forecast for the selected date and buckets expected rainfall into three hazard tiers. On submission, a hidden off-screen template is populated with the hike details and rendered into a downloadable/shareable PNG using html2canvas, entirely in the browser.

## Data Model

Each trail entry includes:

| Field | Description |
|---|---|
| Name | Trail name/number |
| Length | Distance in km |
| Elevation gain | In meters |
| Difficulty | Easy through Hard, including in-between tiers |
| Description | Route overview |
| Wildlife | Animals/birds commonly seen on that trail |
| Image | Card thumbnail |
| Receipt image | Portrait-oriented photo used as the receipt background |

## Weather & Hazard Disclaimer

Hazard levels are estimated from forecasted rainfall using general regional guidance, not an official trail safety advisory. Always check current conditions and use your own judgment before hiking, especially during monsoon season.

## Running Locally

```bash
git clone https://github.com/umexrn/margalla-trail-explorer.git
cd margalla-trail-explorer
open index.html
```

No build step or install required.

## Roadmap / Future Ideas

- Expand into a full social hiking app with profiles, hike history, and group features
- Multiple receipt design themes for different occasions
- Trail condition reports contributed by the community

## Author

Built by [Umer Nauman](https://github.com/umexrn) as a portfolio project.
