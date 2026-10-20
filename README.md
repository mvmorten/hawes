# Hawes

A free, community trail map for the Hawes mountain bike trail system in Mesa, Arizona.

**Live:** [hawes.mvmorten.com](https://hawes.mvmorten.com)

## Why
Trail apps like Trailforks put the useful stuff behind a subscription. Hawes is an experiment in a free, lightweight alternative: open it on your phone at the trailhead and see where you are.

## What it does
- Draws every trail in the system on an interactive map from simplified GPX data.
- Tracks your live location with high-accuracy GPS.
- Highlights the trail you're closest to and shows its name, so you always know which trail you're on.
- Only does trail detection within 5 miles of the system, so it stays quiet when you're not there.

## How it works
- **Leaflet** for the map, with Mapbox street tiles.
- **Leaflet.GeometryUtil** finds the closest trail polyline to your position on every location update.
- Trails are stored as small JSON coordinate files (one per trail) converted from GPX.
- Static site hosted on **GitHub Pages**: no backend, no accounts, nothing to install.

## Ideas
- Trail difficulty and direction
- Offline support as a PWA
- Other trail systems
