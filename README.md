# TOWER / CONSEQUENCE

A personal challenge companion for Roblox tower and obby players. It is not a Roblox modification and is not affiliated with Roblox.

## Features
Challenge setup, viewer list with import and export, random viewer selection, fixed or random amounts with a maximum, simulated payment flow, session statistics, searchable history with CSV export, compact mode, optional sound.

## Payments are simulated
No money moves, no gateway is contacted, and no card, bank, OTP or wallet details are collected. Payment options are made-up demo labels.

## Test locally
Open `index.html` in a browser, or run `python -m http.server 8000` in this folder and visit `http://localhost:8000`.

## Upload and deploy
1. Create a new GitHub repository.
2. Choose **Add file > Upload files**, upload `index.html`, `style.css`, `script.js` and `README.md` to the repository root, then commit.
3. Open **Settings > Pages**. Under **Build and deployment**, choose **Deploy from a branch**, then `main` and `/ (root)`, and save.
4. After a minute or two, open `https://USERNAME.github.io/REPOSITORY/`.

## Edit defaults
Change the `DEFAULTS` object at the top of `script.js`. Saved settings override it, so use **Settings > Reset all data** to see new defaults.

## Android limitations
A website cannot stay above Roblox or detect falls and laser hits. Use split-screen or your phone's pop-up view if your device and browser support it. Roblox may pause or reload, and Android may reload the browser tab, when you switch between apps. Availability varies by device.

## Data
Everything stays in this browser's LocalStorage. Clearing site data erases it, so export your viewer list and history to keep copies.
