# Technical decisions

## 1. Start with one city

**Decision:** Scope the initial prototype to Austin rather than implying broad geographic coverage.

**Why:** Geospatial inputs vary by city in quality, format, recency, and completeness. A single-city scope makes it more manageable to explore the data pipeline and inspect route behavior.

**Trade-off:** Expansion requires validating data coverage and methodology for each new area.

## 2. Use geospatial persistence and spatial aggregation

**Decision:** Use PostGIS and spatially aligned contextual data to support route evaluation.

**Why:** Spatial queries are central to the problem. Preparing contextual layers supports comparison across routes without requiring the mobile application to process raw public datasets.

**Trade-off:** Aggregation simplifies the data but also loses local detail. The aggregation scale and source coverage affect interpretation.

## 3. Keep routing separate from contextual evaluation

**Decision:** Use a routing engine for candidate generation, then evaluate alternatives with additional route attributes.

**Why:** This modular design separates graph-based routing from the contextual scoring pipeline and makes it easier to compare trade-offs.

**Trade-off:** Candidate generation limits which routes can be evaluated, and additional spatial analysis introduces processing time.

## 4. Treat travel modes differently

**Decision:** Distinguish contextual factors for walking and driving rather than applying one universal score.

**Why:** Roadway-related conditions and pedestrian context are not equivalent. Mode-specific considerations make route comparisons more meaningful.

**Trade-off:** Different modes need their own data validation, definitions, and evaluation.

## 5. Communicate uncertainty and preserve user choice

**Decision:** Explain differences among available route alternatives and distinguish missing data from low modeled exposure.

**Why:** A numerical score can imply certainty that the data does not justify. The app should help inform a decision, not make an absolute assertion about safety.

**Trade-off:** Transparent explanations and coverage indicators require more interface and product-design work than a single ranking.
