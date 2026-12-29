# System architecture

RouteDen separates the iOS interface, API orchestration, routing engine, and geospatial data processing. This allows routing and scoring logic to evolve without embedding all of the processing in the mobile client.

## High-level system design

```mermaid
flowchart TD
    U["iOS user"] --> UI["SwiftUI + MapKit"]
    UI --> API["FastAPI backend"]
    API --> R["GraphHopper routing engine"]
    R --> API
    API --> G[("PostgreSQL + PostGIS")]
    S["Public contextual datasets"] --> ETL["Python geospatial processing"]
    ETL --> G
    API --> V["Compare route alternatives"]
    V --> UI
```

## Route comparison flow

1. The mobile application submits the selected trip and mode to the backend.
2. The routing engine supplies candidate routes.
3. Geospatial queries retrieve contextual information relevant to those candidates.
4. The backend evaluates available route attributes, including travel time and mode-appropriate contextual signals.
5. The application presents alternatives and trade-offs so the user can choose.

The scoring process is not a prediction of personal safety. Missing coverage is distinct from an observed low value, and comparisons should retain appropriate uncertainty.

## Data pipeline

Public contextual datasets can include incident records, nighttime light observations, and points of interest. A Python pipeline prepares and aligns these inputs into queryable geospatial layers stored in PostGIS. The backend uses those layers to evaluate route context.

Walking and driving use distinct considerations: for example, neighborhood context is not interchangeable with roadway-related data. The prototype intentionally limits its initial geographic coverage to Austin.

## Development workflow

The project uses containerized backend development and GitHub Actions for its development workflow. The architecture supports independent iteration on mobile UI, API logic, routing integration, and spatial processing.

This diagram illustrates system responsibilities at a high level; it omits private infrastructure, credentials, and deployment configuration.
