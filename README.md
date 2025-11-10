# Geofencing and Trajectory Tracking

## Overview
This repository contains an end-to-end exploration of geospatial analytics techniques focused on:
- Geofencing (detecting when moving objects enter or exit defined geographic zones)
- GPS trajectory processing, cleaning, and feature extraction
- Interactive visualization of routes and geofences

The work is organized into two main notebooks:
- `Geofencing.ipynb`: Core geofencing logic, spatial operations, and event detection.
- `Tracking.ipynb`: Vehicle GPS trajectory analysis (Leesburg → Indianapolis), including visualization and trajectory features.

The goal is to provide a practical, reproducible workflow to go from raw GPS points to meaningful movement insights (stops, speeds, entries/exits of zones, and route summaries).

---

## Notebooks

### 1) Geofencing (`Geofencing.ipynb`)
Focuses on building geofences and detecting events against moving GPS points.
- Define geofences (polygons, circles, or buffered shapes)
- Normalize and validate GPS points (lat/lon, timestamps, CRS handling)
- Efficient spatial joins and point-in-polygon checks
- Entry/exit event detection with dwell-time logic
- Summaries per device/geofence (time inside, counts, first/last seen)
- Optional visualization of fences and event markers

Typical outputs:
- A table of events like: device_id, geofence_id, event_type (enter/exit), timestamp
- Aggregations: dwell time per fence, visit counts, first/last visit

### 2) Vehicle Trajectory Tracking (`Tracking.ipynb`)
Processes and analyzes GPS trajectories for vehicle trips.
- Load and clean raw GPS points (outlier filtering, time ordering)
- Compute segment features (distance, duration, speed, bearing)
- Cumulative metrics (total distance, avg speed, moving vs stopped time)
- Route visualization with interactive maps
- Optional map matching or smoothing for nicer visualizations

Typical outputs:
- Per-segment features and per-trip summaries
- Interactive route maps with speed-based coloring or markers

---

## Data
- Input format: CSV/GeoJSON with at least `latitude`, `longitude`, and `timestamp` columns; optional `device_id` for multi-device scenarios.
- Example datasets:
  - Vehicle trajectory (Leesburg → Indianapolis) for `Tracking.ipynb`
  - Custom geofence definitions (GeoJSON or WKT) for `Geofencing.ipynb`

---

## Features
- Geofencing event detection (enter/exit) with dwell thresholds
- Trajectory feature engineering (distance, speed, duration)
- Outlier handling and optional smoothing
- Interactive mapping for routes and fences

---

## Results
- Event tables summarizing geofence entries/exits and dwell times
- Route metrics (total distance, avg speed, moving/stopped durations)
- Interactive maps to explore trips and geofence interactions
