# Exact interval certificates for Theorem 3

This repository accompanies Sec. S4.4 of *Sharp Bounds on Pairwise Entanglement of Formation Across Multiqubit Bipartitions*. The files reproduce the exact interval checks used in the proof of the four-qubit bound at the exponent 2 ln 2.

- `cells.json` records the rational interval endpoints and, for the two spectral estimates, the rational split points.
- `independent_check.py` checks interval coverage and the endpoint inequalities using exact rational arithmetic. It encloses square roots by integer square roots and logarithms by a series with an explicit tail bound.

Run the checker from this directory with standard Python 3. It uses only the standard library. Run it with assertions enabled, as in the following command.

```sh
python3 independent_check.py
```

The checker should report `PASS` for each of the four checks, covering 8 slope cells, 224 deficit cells, 76 low-spectrum cells, and 68 high-spectrum cells. The supplement gives the analytic argument near the origin and explains how the four estimates enter the proof.
