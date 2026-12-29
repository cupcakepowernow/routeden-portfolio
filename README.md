# RouteDen

**Navigation that considers more than travel time.**

RouteDen is an iOS navigation prototype that explores how routing systems can account for travel preferences and contextual information alongside traditional travel time. The initial geographic focus is Austin, Texas.

## The problem

Conventional navigation typically optimizes for the shortest or fastest trip. But people may also want to avoid stressful maneuvers or compare routes based on available contextual information. RouteDen explores how to make those trade-offs more visible while preserving the user's ability to decide which route to take.

## What the prototype explores

- Comparing alternative walking and driving routes.
- Presenting travel-time differences alongside route preferences.
- Using public geospatial data to model contextual exposure.
- Explaining route comparisons and the limits of available information.
- Keeping the user in control of the selected route.

**Important:** Modeled scores reflect available data and assumptions. They do not measure an individual's actual risk, predict an incident, or guarantee that a route is safe.

## Technical stack

| Layer | Technology |
| --- | --- |
| iOS application | Swift, SwiftUI, MapKit |
| Backend API | Python, FastAPI |
| Routing | GraphHopper |
| Geospatial persistence | PostgreSQL, PostGIS, Supabase |
| Data processing | Python, spatial data pipelines |
| Development & infrastructure | Docker, GitHub Actions, Fly.io |

## Engineering highlights

- Designed an end-to-end architecture connecting native iOS navigation, an API, routing, and spatial data.
- Built geospatial processing around a spatial grid and public contextual datasets.
- Explored route scoring and re-ranking using multiple route attributes.
- Separated walking and driving considerations because different travel modes require different contextual signals.
- Treated data coverage and uncertainty as part of the interpretation of route comparisons.

## Technical documentation

| Document | Focus |
| --- | --- |
| [Architecture](docs/architecture.md) | Mobile, routing, API, and geospatial data flow |
| [Technical decisions](docs/technical-decisions.md) | Spatial modeling, routing preferences, and uncertainty |
| [Security & privacy](docs/security-and-privacy.md) | Location information, data limitations, and secure development |

## Project status

RouteDen is an Austin-focused prototype. This repository is a **public technical case study**, while the original application source and private configuration remain private. It does not represent a verified public release. App-preview screenshots may be added after a privacy review.

Built by [Audrey Kirwin](https://github.com/cupcakepowernow).
