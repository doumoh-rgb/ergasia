# Sidequest 

**Find your next thing.**

Sidequest is a lightweight, mobile-first web app for discovering local activities and places nearby based on your group size, mood, and budget.

### Features
* **Personalized Onboarding:** Select your group size (solo, pair, or group) and pick from interests like *Outdoors*, *Food & drink*, *Music & nightlife*, *Arts & crafts*, *Film*, and *Meet people*.
* **Swipeable Discovery Deck:** Browse nearby recommendations via touch swipe gestures or quick-action buttons to pass, save to a shortlist, view details, or open directions directly in your device's maps app.
* **Smart Filtering:** Filter ideas by activity category, price (*Any* or *Free*), and custom search distance (3 km to 40 km).
* **Interactive Neighborhood Map:** Explore matching local places around your current or searched location using MapLibre GL and OpenStreetMap data.
* **Local Shortlist & Profile:** Save favorite places for later and store preferences locally in the browser with no backend setup required.

### Built With
* **HTML5, CSS3 & Vanilla JavaScript** (single-file architecture)
* **MapLibre GL JS** & **OpenFreeMap** for interactive vector maps
* **OpenStreetMap (Nominatim API)** for geocoding and nearby place discovery

### Getting Started
Since Sidequest is built as a standalone HTML file with zero build dependencies, you can run it immediately:
1. Clone or download the repository.
2. Open `sidequest.html` directly in any modern web browser (or serve it via a local development server for geolocation permissions).

> **Note:** This is a demonstration app. Account details, preferences, and saved lists are stored locally in your browser's `localStorage`.
