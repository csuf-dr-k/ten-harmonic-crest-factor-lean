# Ten-harmonic verification and replication

For the sum of the first ten equal-amplitude sine harmonics divided by $\sqrt{20}$, the minimum absolute peak is $m/\sqrt{20}$, approximately **0.6937127576**, and the minimum crest factor is $2m/\sqrt{20}$, approximately **1.3874255152**. The unscaled peak $m$, approximately **3.102377765621**, is the last coordinate of the unique real root of the contact system in the explicit open rational box in the [README](../../README.md). The minima are attained at the four minimizing relative phase vectors described there.

## What Lean checks

- The signal is periodic with period one. Its absolute peak on $[0,1]$ is attained and its RMS is $1/2$ (decimal $0.5$) for every real phase vector.
- `CFM.Ten.caseA` proves existence and uniqueness of the zero in the open box, membership in the tighter rational box, and feasibility of the candidate at all times. It identifies the optimum over all phases and characterizes all equality cases via the two signs in `Orbit`.
- `CFM.Ten.optimal_decimals` proves the strict intervals $(0.6937127575,0.6937127577)$ for the normalized peak and $(1.3874255150,1.3874255154)$ for the crest factor. The tight box in `caseA` certifies the approximation of $m$.

The proof checks a rational phase cover to bound the peak outside the local region. A contraction in angle coordinates supplies a unique nearby contact point. Bounds near the contacts and across a partition of time prove feasibility. Weighted contact inequalities give local optimality and the equality condition. The polynomial chart changes and the two symmetries transfer these conclusions to the original phases. Lean checks the embedded cover and rational tables using kernel reduction.

## Replay

Run `bash verify.sh` from the repository root. For a machine with a populated pinned dependency directory and Mathlib cache, `bash verify.sh --offline` uses those installed dependencies. The verifier checks all dependency revisions in `lake-manifest.json` and compares the two elaborated statements and transitive axiom lists to `verification/result.json`. Each declaration must use exactly `Classical.choice`, `Quot.sound`, and `propext`.

The complete proof and all embedded certificates are in [Main.lean](Main.lean). The submitted source is preserved byte for byte with SHA-256 `633acbc6e38716dafc4a6caa8106205a98d737a56dcc412d809d35f1c02afc1d`. The proof replay starts from these embedded certificates and requires no numerical search or certificate generators.
