# Exact Crest-Factor Minimization for Ten Equal-Amplitude Harmonics in Lean

For the normalized signal $u(t)=\frac{1}{\sqrt{20}}\sum_{j=1}^{10}\sin(2\pi jt+\phi_j)$, the minimum absolute peak over all real phases is exactly $m/\sqrt{20}$, approximately **0.6937127576**. The minimum crest factor is exactly $2m/\sqrt{20}$, approximately **1.3874255152**. The minima are attained, and the RMS is $1/2$ (decimal $0.5$) for every phase vector. Here $m$, approximately **3.102377765621**, is the unscaled peak and the last coordinate of the unique root defined below.

## Exact value and minimizing phases

Let $q=(c,s,z,m)$ be the unique solution of the following polynomial system in the specified open box, with $c,s,z\in\mathbb R^{10}$ and $m\in\mathbb R$. Each coordinate must differ from its center by less than $63/200000000$. The table gives the exact rational centers for $c,s,z$, and the center for $m$ is exactly $3.102377765621$. Row $j$ gives the center of the cosine and sine of relative phase $j$ and the center, chart, and sign of contact $j$.

| $j$ | Center of $c_j$ | Center of $s_j$ | Center of $z_j$ | Contact chart | Contact sign |
| ---: | ---: | ---: | ---: | --- | :---: |
| 1 | 1 | 0 | 0.03457177818108 | Primary | + |
| 2 | 0.97461581883881 | 0.22388391114405 | 0.20947425363982 | Primary | + |
| 3 | 0.31829869626574 | 0.94799047461223 | 0.72156653816246 | Primary | + |
| 4 | −0.01674429769742 | 0.99985980441991 | 0.30963813910497 | Reciprocal | + |
| 5 | 0.9856718723937 | 0.16867412359904 | 0.12516327689901 | Reciprocal | − |
| 6 | 0.78250843261997 | 0.62263998657221 | −0.05891534023087 | Reciprocal | + |
| 7 | −0.98315698209936 | −0.18276309405697 | −0.6257427838275 | Reciprocal | + |
| 8 | 0.85973356408051 | −0.51074279123002 | −0.97507261361736 | Primary | − |
| 9 | −0.94726154046698 | −0.32046150151324 | −0.40082258280729 | Primary | − |
| 10 | −0.01070770539163 | 0.99994267087931 | −0.28860553354076 | Primary | − |

The phase equations are $c_1=1$, $s_1=0$, and $c_j^2+s_j^2=1$ for $j=1,\ldots,10$. For the contact equations, take $h=z_k$ at contact $k$ and put $D=1+h^2$ and $V=2h$. Take $U=1-h^2$ in the primary chart $x=2\arctan h$ and $U=h^2-1$ in the reciprocal chart $x=\pi-2\arctan h$. Define $A_j+iB_j=(U+iV)^j$ and

$$
Q=\sum_{j=1}^{10}(c_jB_j+s_jA_j)D^{10-j},\qquad
R=\sum_{j=1}^{10}j(c_jA_j-s_jB_j)D^{10-j}.
$$

At contact $k$, impose $Q=\sigma_k m D^{10}$ and $R=0$, where $\sigma_k$ is the sign in row $k$. Lean certifies that each coordinate of the root differs from its center by at most $10^{-10}$. The displayed normalized peak has absolute error less than $10^{-10}$, and the displayed crest factor has absolute error less than $2\cdot 10^{-10}$.

For $j=1,\ldots,10$, let $\delta_j=\phi_j-j\phi_1$. A phase vector minimizes the peak and crest factor exactly when there are common signs $\varepsilon,\eta\in\{-1,1\}$ with

$$
(\cos\delta_j,\sin\delta_j)=(\varepsilon^{j-1}c_j,\varepsilon^{j-1}\eta s_j)
\qquad\text{for every }j.
$$

These are four distinct relative phase vectors modulo $2\pi$. Changing $\varepsilon$ reverses the signal's sign. Changing $\eta$ reverses both time and the signal's sign. The first phase is arbitrary, corresponding to a shift of time.

The submitted verification records date the completed audit of this source to 2026-12-24T20:26:24+00:00 (UTC). A local Lean audit of the 109 modules of the byte-identical reconstruction confirmed both declarations at 2026-12-26T14:14:35+00:00 (UTC).

## Lean results

`CFM.Ten.caseA` proves the exact minimum, attainment, RMS, feasibility, and classification of all minimizing phases. `CFM.Ten.optimal_decimals` proves strict intervals for the normalized peak and crest factor. The full elaborated statements and transitive axiom lists are recorded in the [verification result](verification/result.json). Both use `Classical.choice`, `Quot.sound`, and `propext`.

```lean
CFM.Ten.caseA : ∃ q,
  CFM.Ten.InBox q ∧
    CFM.Ten.TightBox q ∧
      CFM.Ten.IsZero q ∧
        (∀ (r : CFM.Ten.Point), CFM.Ten.InBox r ∧ CFM.Ten.IsZero r → r = q) ∧
          (∀ (x : ℝ), |CFM.Ten.waveOf q.c q.s x| ≤ q.m) ∧
            CFM.Ten.optimalPeak = q.m / √20 ∧
              CFM.Ten.optimalCrestFactor = 2 * (q.m / √20) ∧
                (∃ φ, CFM.Ten.peak φ = q.m / √20) ∧
                  ∀ (φ : Fin 10 → ℝ),
                    (∃ t ∈ Set.Icc 0 1, |CFM.Ten.unitWave φ t| = CFM.Ten.peak φ) ∧
                      q.m / √20 ≤ CFM.Ten.peak φ ∧
                        (CFM.Ten.peak φ = q.m / √20 ↔ CFM.Ten.Orbit q (CFM.Ten.rel φ)) ∧
                          CFM.Ten.rms φ = 1 / 2 ∧ CFM.Ten.crestFactor φ = 2 * CFM.Ten.peak φ
```

```lean
CFM.Ten.optimal_decimals : (0.6937127575 < CFM.Ten.optimalPeak ∧ CFM.Ten.optimalPeak < 0.6937127577) ∧
  1.3874255150 < CFM.Ten.optimalCrestFactor ∧ CFM.Ten.optimalCrestFactor < 1.3874255154
```

## Reproduce

On Linux, install Git, Bash, Python 3.11 or later, and [Elan](https://lean-lang.org/install/manual/). Clone this repository, check out `proof-v1`, and run `bash verify.sh` from the repository root. Allow about 15 GB of disk and about 100 GB of memory. Allow about an hour for the single-file replay on the first check. The first run requires internet access to obtain the pinned Lean 4.37.1 toolchain, the Mathlib v4.37.1 dependencies, and the official Mathlib build cache.

The verifier checks the source checksums and dependency revisions, elaborates the proof with zero warnings, and compares both statements and transitive axiom lists with the recorded results. It writes logs and a commit-bound receipt under `verification-run/`. The [Lean source](Research/Claim/Main.lean) contains the exact rational certificates and checks them during elaboration. See the [replication notes](Research/Claim/REPLICATION.md) for the proof structure and offline replay.

## Citation and license

Use [CITATION.cff](CITATION.cff) for attribution and see [LICENSE](LICENSE) for Apache-2.0 terms. The Lean source credits Keaton Coletti and Pawel Kalczynski for the six-harmonic lemmas adapted through the seven-harmonic proof. [Six-harmonic proof](https://github.com/csuf-dr-k/six-harmonic-crest-factor-lean/blob/a382e7170585f480e7d329bc18110cb73b0b74bb/MathResearch/CFM6/Proof.lean) · [Seven-harmonic proof](https://github.com/csuf-dr-k/seven-harmonic-crest-factor-lean/blob/18d3c00b6d04c873f8555e358ef1bb30960c0dd0/Research/Claim/Main.lean)
