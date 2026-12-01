# 💍 Wedding Seat Finder

A lightweight, mobile-first web app that helps wedding guests find their table. Guests scan a **QR code** at the entrance, type their name, and instantly see where they're seated.

![Search, pick your name, see your table](docs/screenshot.png)

<sub>Screenshots and `invitati.json` use sample names.</sub>

## How it works

1. A **QR code**, generated with Python, points guests to the app
2. Guests start typing their name and get **live suggestions** from the guest list
3. Tapping a name opens their **table number** and details

## Features

- 🔎 Instant, accent-insensitive name search
- 📱 Designed for phones, with no install or login
- ⚡ Fully static: plain HTML + Vue 3 + Tailwind, data from a single JSON file
- 🖨️ QR code generator script (`codQR/codqr.py`)
- 🌐 Hosted for free on GitHub Pages

## Tech stack

`HTML` · `Vue 3` · `Tailwind CSS` · `JavaScript` · `Python (qrcode)` · `GitHub Pages`

## Project structure

```
├── index.html      # search page
├── seat.html       # table result page
├── invitati.json   # guest list: name, table, details
└── codQR/codqr.py  # generates the QR code for the app URL
```

## Run locally

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

To generate the QR code:

```bash
pip install qrcode[pil]
python3 codQR/codqr.py
```

## Related

[Find My Seat](https://github.com/NatyNI/find-my-seat-app) is the full-stack version, with a Flask API, a React frontend and an interactive floor plan.
