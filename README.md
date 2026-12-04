# Wallwatch

A real-time crypto market monitor that watches live order books across multiple exchanges, spots large resting orders ("walls") and unusual activity, and explains what they mean in plain language.

**Live demo:** https://wdiaz89.github.io/wallwatch/

## What it does
- Streams live order-book data from several major exchanges over public WebSocket APIs
- Detects large orders, pulled walls and sudden shifts in liquidity
- Tracks open-interest changes on perpetual futures to flag positioning build-ups and flushes
- Explains each alert in plain English, so non-expert users can follow along, with a Pro view for more detail
- Optional Telegram alerts (you supply your own bot token, which is stored only in your browser)

## Tech
Single-file web app: HTML, CSS and vanilla JavaScript, using exchange REST and WebSocket APIs. No backend and no account needed, everything runs in the browser.

## Run it
Open the live demo, or download `index.html` and open it in any modern browser.
