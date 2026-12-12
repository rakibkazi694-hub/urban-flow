# CCH implementation notes

1. **Preprocessing:** create an undirected fill topology from the directed road graph's underlying connectivity. A greedy minimum-degree order is selected. When a vertex is contracted, its remaining neighbors are connected by fill edges. This phase does not depend on travel-time or distance weights.
2. **Customization:** initialize each directed original arc with its selected cost; absent directions remain infinite. Process contracted middle vertices in increasing rank and relax each directed shortcut `u -> v` using `u -> middle -> v`. The reverse direction is computed independently. Store the middle vertex for shortcut unpacking.
3. **Query:** run a forward upward search from the source and a reverse upward search from the destination. Choose the best meeting vertex, reconstruct the hierarchy path, then recursively unpack shortcuts into original road vertices.

Travel-time weight: `60 * length_km / effective_speed_kmh`. Distance weight: `length_km`. Congestion slider simulates reduced speeds. One-way roads are represented by one directed arc; two-way roads have two arcs.

Validation: the interface compares CCH path costs against an independently implemented Dijkstra baseline for every ordered source-destination pair in the sample graph under the selected metric and traffic level.

Limitations: small synthetic graph; simple ordering; no turn costs/restrictions, live traffic provider, full OSM import, or production-scale performance claims.
