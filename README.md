# Weather App

A responsive web app that fetches and displays real-time weather data for a searched location using a third-party weather REST API.

## Features

- Search weather by city/location name
- Displays current weather conditions, pulled live from a REST API
- Asynchronous data fetching — the page updates without a full reload
- Responsive layout that adapts to mobile and desktop screen sizes

## Tech Stack

- HTML5
- CSS3
- JavaScript (ES6) — `fetch()` API for async HTTP requests, JSON parsing

## Project Structure

```
index.html    # page markup and structure
style.css     # responsive styling
script.js     # fetch logic, DOM updates, event handling
```

## How It Works

`script.js` listens for a search action, builds a request to the weather API, and uses `fetch()` with `async/await` (or Promises) to retrieve the response. The JSON payload is parsed and the relevant fields (temperature, condition, location, etc.) are written into the DOM dynamically — no page reload needed.

## Setup & Run

This is a static front-end project with no build step.

1. Clone the repo:
   ```bash
   git clone https://github.com/Vinnu9989/Weather-app.git
   ```
2. Open `index.html` directly in a browser, or serve it locally:
   ```bash
   npx serve .
   ```

> If the app calls a weather API that requires a key (e.g. OpenWeatherMap), add your own API key in `script.js` before running — API keys should not be committed to the repository.

## Notes

This project focuses on front-end skills — async JavaScript, REST API consumption, and responsive design — rather than backend or database work. For server-side and database-backed projects, see [InventoryBillingSystem](https://github.com/Vinnu9989/InventoryBillingSystem) (Java + JDBC + MySQL).
