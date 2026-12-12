# UrbanFlow — CCH City Traffic Route Optimizer

## Run
Extract the ZIP and open `index.html` in Chrome or Edge. Internet access is needed for Leaflet and OpenStreetMap tiles. No local server or Python installation is required.

## Included
- Interactive map with a small illustrative Dhaka-like directed road graph
- Origin/destination selectors
- Simulated congestion slider
- Fastest-time and shortest-distance routing objectives
- CCH topology preprocessing, directed metric customization, bidirectional upward query, and shortcut unpacking
- Independent Dijkstra baseline and all-pairs correctness checks

## Academic scope and limitations
This is an educational prototype. The included road graph is synthetic and small, traffic is simulated (not live), and the contraction order is a simple minimum-degree order rather than a production-grade nested-dissection ordering. It does not model turn restrictions, vehicle classes, time-dependent traffic, or the complete Dhaka road network. Do not present the demo's timings as a benchmark of production-scale CCH.

CCH is a three-stage technique: preprocessing builds a metric-independent hierarchy; customization adapts shortcut weights to a selected metric; queries use the customized hierarchy. See the algorithm notes in `docs/algorithm_notes.md`.
