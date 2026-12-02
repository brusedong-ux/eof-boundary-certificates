# Exact checks for the EOF monogamy and cross-pair bounds

These scripts accompany *Sharp Bounds on Pairwise Entanglement of Formation Across Multiqubit Bipartitions*. They reproduce the computer-assisted steps in the supplementary proofs at the optimal exponent α_W.

## Verify the current proofs

Run these commands from the repository root with Python 3. The scripts use only the standard library and require assertions to be enabled.

    python -B alpha-w/optimal_focal_exponent.py
    python -B alpha-w/verify_compact.py

- **Section S1.1, optimal focal exponent.** The first script verifies the exponent bracket, the curvature comparison, and the endpoint bounds on 199 closed intervals for scalar superadditivity.
- **Section S4.4, unrestricted four-qubit boundary.** The second script checks 10 scalar points, 66 and 95 cells for the two spectral estimates, and 4 cells and a fixed comparison for the disjoint-pair estimates.

The checkers use outward enclosures for roots and logarithms and accept inequalities only by exact integer or rational comparison. In the four-qubit checker, floating-point evaluations propose rational enclosures or split points.

For a more direct interval replay of the four-qubit estimates, run `python -B alpha-w/verify.py`. It verifies the focal certificate and 4,719 four-qubit interval cells.

## Earlier version

The root files `cells.json` and `independent_check.py` reproduce the earlier four-qubit proof at the sufficient exponent 2 ln 2. Run `python -B independent_check.py` for that version.
