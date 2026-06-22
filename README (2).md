# ERP Task Tracker

A lightweight daily task tracker for ERP consultants and end-user support teams. Built as a single HTML page with Google Sheets as the live database.

## Features

- Log daily tasks with employee name, ERP module, status, priority, hours, and screenshots
- Data saves directly to Google Sheets in real time
- Filter and search tasks by status, employee, module, and date range
- Summary stats — total tasks, done count, hours logged
- Export to Excel (.xlsx) anytime
- Works on desktop and mobile

## Tech stack

- Pure HTML + CSS + JavaScript (no framework)
- Google Apps Script as the backend API
- Google Sheets as the database
- SheetJS for Excel export

## Setup

See [SETUP_GUIDE.md](./SETUP_GUIDE.md) for full step-by-step instructions.

**Quick summary:**
1. Create a Google Sheet
2. Paste `google-apps-script.js` into Apps Script and deploy as a web app
3. Copy the web app URL into `config.js`
4. Add your employee and module names to `config.js`
5. Open `index.html` in a browser

## Files

| File | Purpose |
|---|---|
| `index.html` | The entire frontend app |
| `config.js` | Your settings — script URL, employees, modules |
| `google-apps-script.js` | Backend code to paste into Google Apps Script |
| `SETUP_GUIDE.md` | Full setup walkthrough |
