# Mini-Courier Planner — DAA Capstone

A Python command-line prototype based on the supplied Design & Analysis of Algorithms capstone brief.

## Algorithms implemented
1. **Merge Sort** — sorts parcels by descending priority and then earliest deadline.
2. **0/1 Knapsack (Dynamic Programming)** — selects the maximum-value parcel set within vehicle capacity.
3. **Dijkstra's Algorithm** — computes shortest distances from each graph location.
4. **Nearest Neighbor TSP approximation** — constructs an approximate delivery tour using those shortest-path distances.
5. **Performance testing** — measures Merge Sort on multiple input sizes and saves CSV data and a chart.

## Project structure
```text
Mini-Courier-Planner/
├── main.py
├── courier_planner.py
├── algorithms.py
├── performance.py
├── requirements.txt
├── data/
│   ├── parcels.csv
│   └── graph.json
└── outputs/
```

## Requirements
- Python 3.10 or newer
- Optional: matplotlib for the runtime chart

## Run the application
Open a terminal in this folder and run:

```bash
python main.py
```

Enter the vehicle capacity in kg, or press Enter to use the default 15 kg.

## Run performance testing
```bash
pip install -r requirements.txt
python performance.py
```

The benchmark writes `outputs/runtime_results.csv` and, when matplotlib is installed, `outputs/runtime_chart.png`.

## Input data
- `data/parcels.csv`: parcel ID, destination, priority, deadline, weight, and value.
- `data/graph.json`: locations, undirected road edges, distances, and depot.

Distances are illustrative units for the sample campus network, not real-world measurements.

## Complexity analysis
Let `n` be the number of parcels, `W` the vehicle capacity, `V` the number of graph vertices, and `E` the number of graph edges.

| Component | Time complexity | Auxiliary space |
|---|---:|---:|
| Merge Sort | O(n log n) | O(n) |
| 0/1 Knapsack DP | O(nW) | O(nW) for the full table |
| Dijkstra (simple array/scan implementation) | O(V² + E) | O(V) |
| Nearest Neighbor selection | O(k²) after distances are available | O(k) |
| All-source Dijkstra | O(V(V² + E)) with this implementation | O(V) per run |

`k` is the number of distinct selected delivery destinations. The route is an approximation; Nearest Neighbor does not guarantee the globally shortest TSP tour.

## Important design note
The knapsack objective maximizes parcel `value` under the weight limit. Sorting is used to show priority order and make parcel triage transparent; the DP optimization itself chooses the maximum-value feasible combination. Priority and deadline are not silently treated as additional knapsack constraints.

## Suggested viva topics
- Why Merge Sort is O(n log n).
- Meaning of a DP state in 0/1 Knapsack.
- Why a parcel cannot be selected more than once.
- Why Dijkstra requires non-negative edge weights.
- Why Nearest Neighbor is an approximation for TSP.
- Difference between shortest paths between two nodes and a shortest overall delivery tour.
- Why runtime changes between runs and why multiple trials are averaged.

## Before submission
1. Run the program and test more than one capacity.
2. Run the performance script and retain your own output chart.
3. Add screenshots of your actual execution.
4. Read and understand each function; be prepared to trace it in viva.
5. Replace the illustrative dataset with a dataset you have tested, if required by your faculty.
