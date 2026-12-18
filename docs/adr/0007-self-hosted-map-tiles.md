# 0007. Self-hosted map tiles

- **Status:** Accepted
- **Date:** 2026-12-15

## Context

The dispatch map shows where every courier is, in real time. Using Google Maps or Mapbox would send couriers' positions and customers' addresses to a third party with every tile request, add a recurring cost, and depend on a foreign API key.

## Decision

- Map data comes from **OpenStreetMap**, built by **Planetiler** into vector tiles (OpenMapTiles schema) for Cameroon only, served by **TileServer GL** behind the dashboard's nginx at `/tiles/`.
- The dashboard draws them with **MapLibre GL JS** and a style in the Ongola Express colours. Fonts are served locally too.

## Consequences

- No third party learns where couriers or customers are; no per-request cost.
- The tiles must be rebuilt to refresh the data (`sh maps/build-tiles.sh`, 10–30 minutes).
- Without the tiles file the map shows a plain background and everything else works.
- Routing (OSRM) will follow the same approach: self-hosted, built from the same extract.
