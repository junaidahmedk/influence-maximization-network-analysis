# Experimental methodology

## Dataset
NetworkX's Zachary Karate Club graph: 34 nodes and 78 undirected edges. Original edge weights are ignored.

## Model
Independent Cascade with uniform activation probability p. Newly active nodes independently attempt to activate each inactive neighbor once. Activity is permanent. Spread includes seeds; coverage = spread / 34 × 100.

## Seed selection
- Random: one fixed seed set per budget using Python `random.Random(42)`.
- Degree: decreasing NetworkX degree centrality; ties resolved by node ID.
- Betweenness: decreasing NetworkX betweenness centrality; ties resolved by node ID.
- Approximate greedy: at each step compare the expected spread of each candidate added to the selected set using 200 Monte Carlo simulations and random seed 123; choose the highest estimate.

## Evaluation
Three seed budgets (1, 3, 5), three activation probabilities (0.1, 0.3, 0.5), four methods. Final performance is evaluated with 1,000 IC trials per configuration using random seed 2026, distinct from greedy selection. Single-node comparisons use seed 42. Total final trials = 36,000. Timing covers seed selection only.

## Interpretation and limitations
Greedy reached highest or tied-highest estimated influence spread in 9/9 test conditions (6 strict). At p=.5,k=5 its estimate was 30.167/34 (88.7265%). At p=.3,k=5, its estimate was 22.782 versus degree's 21.118 (+7.88%). No statistical confidence intervals or repeated runtime measurements were calculated. The one small static network does not imply universal superiority. An explanation based on overlapping neighborhoods was not separately tested.

## Provenance
Figures are extracted directly from the original executed notebook output. CSV files in this repository reproduce the notebook's **displayed, rounded** table values; executing the notebook regenerates full-precision CSVs and saved PNGs. No GNN or reinforcement-learning implementation is included.
