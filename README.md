# BitSLP and exact digit access

Verification materials for *Arbitrary bits of straight-line programs and digits of five constants*, by Larry Panozzo, Independent Researcher, December 1, 2026. The decision problem takes a division-free integer circuit and a bit address written in binary. The application takes a digit address and radix, both written in binary, for π, e, log 2, exp(π), or 2 raised to √2.

## Reproduce the checks

Use Python 3.10 or newer on 64-bit Linux with GNU MPFR 4 installed as a shared library. For Debian/Ubuntu the system package is `libmpfr6`. From the project root run

~~~sh
python -m pip install -r anc/requirements.txt
python anc/run_checks.py
~~~

If you downloaded the ancillary directory on its own, run the same commands inside it with the `anc/` prefix removed. The runner uses its own directory to locate the scripts and compares all eight outputs with the files in `expected/`. The computations use fixed seeds where random tests occur.

| Program | What it verifies |
|---|---|
| `check_polynomial.py` | Polynomial integration, both bit values through complete small modular reconstructions, and 3,549 theorem-parameter signed bit decisions |
| `check_finite_rings.py` | Finite-ring coefficient sums against 272 known binomial coefficients |
| `check_carry_ranges.py` | Exact and modular range identities on 21,000 intervals and 2,800 target blocks |
| `check_structured_carries.py` | Window kernels, end-band derivatives, adjacent-pair moments, and seven periodic rational-row families |
| `check_agm.py --accuracy 160 --check` | Generates unrounded rational circuits for the five constants and checks their outputs numerically with guard precision |
| `check_readout.py` | 16,254 exact quotient-parity comparisons and 1,650 digit readouts |
| `check_carries.py` | 394 binary series truncations, 7,500 random block sums, and 15 long carry cases |
| `verify_digits.py --positions 1000009 --workers 2` | Directed-rounding enclosures, digit hashes and distinguishable automaton states for five decimal expansions |

Each filename in the table is relative to `anc/`. The proofs cover arbitrary input lengths. The tests check individual formulas on finite instances. The automaton table concerns the first 1,000,009 fractional decimal digits and is independent of the asymptotic upper bound.

## Manuscript files

The full release includes `main.tex`, `references.bib`, `main.bbl`, and the compiled `main.pdf`. The arXiv source archive contains the source, compiled bibliography, and `anc/`. On a standard TeX Live installation, rebuild from the root with

~~~sh
pdflatex main.tex
bibtex main
pdflatex main.tex
pdflatex main.tex
~~~

The manuscript uses standard LaTeX packages and no external figures. The verification code is distributed under the MIT License in `anc/LICENSE`. The manuscript is distributed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). AI contributed to the derivations, computations, and writing. The paper is a research preprint and makes no claim of independently confirmed publication priority.
