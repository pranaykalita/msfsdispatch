# FLTPLAN Dispatch

A single-file flight sim dispatcher. Open `dispatcher.html` in any browser — no install, no server.

## What it does

1. **Set your parameters** (left panel): max flight time, scenery category, time of day, aircraft (or Auto).
2. **Click "Dispatch Route"** → get a departure/arrival ICAO, distance, block time, aircraft to fly, possible liveries, and suggested departure time.
3. **Reroll** for another route with the same parameters.
4. Every successful dispatch is logged in the **Search History** table at the bottom (10/page, paginated, clearable).
5. **File to SimBrief tab** — auto-fills your last route's Origin/Destination, then lets you add the real SimBrief aircraft ICAO type, callsign, registration, etc., and opens SimBrief's dispatch page pre-filled.

## Where the data comes from

- **Airports**: fetched live, in your browser, from [OurAirports.com](https://ourairports.com/data/)'s open CSV (real ICAO, lat/lon, elevation, airport type). Requires internet access on first load.
- **Scenery category** (mountain/coastal/island/desert/arctic/urban/tropical): computed from geography — elevation, latitude bands, real desert bounding boxes, island-nation lookup, distance to a curated set of coastline reference points, airport size. It's a reasonable approximation, not ground-truth GIS — a few airports may be tagged slightly off.
- **Aircraft list**: 29 hand-built profiles (GA → wide-body) with approximate cruise speed, range, and example liveries, used only for flight-time math and the in-app dispatch experience.
- **SimBrief link**: built using SimBrief's documented [Dispatch Redirect](https://dispatch.simbrief.com/options/custom) URL format. You must be logged into SimBrief/Navigraph in that browser tab for it to open the dispatch page instead of a login screen.

## Known limitations

- No persistence — history clears on page refresh (in-memory only, no browser storage used).
- Scenery tagging is rule-based, not hand-verified per airport — cross-check [map.flightsim.to](https://map.flightsim.to/) before flying anything that matters to you.
- The "Aircraft to fly" in the Dispatcher tab is a generic profile for time/range math — it is **not** the same as the SimBrief aircraft type code, which you enter separately on the SimBrief tab.

## Requirements

- Modern browser with JavaScript enabled.
- Internet connection (to fetch the airport CSV and, if used, to reach SimBrief).
