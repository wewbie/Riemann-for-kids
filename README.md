# The Dirichlet generalized Riemann hypothesis

The 331-page manuscript presents a complete, unconditional natural-language
proof of the Dirichlet generalized Riemann hypothesis. It compares two bounds
for the squared covolume of the same family of theta lifts. The prime number
theorem for a fixed modulus converts the resulting prime-power estimate to
the form needed for the zero criterion.

**Authors:** Levent Alpöge and Claude

**Lean-to-natural-language translation:** Kaiwen Jin ([yui.ui.siki@gmail.com](mailto:yui.ui.siki@gmail.com))


## Sources

- [Levent Alpöge's website](https://alpo.ge/) and [original announcement](https://alpo.ge/remark.pdf).
- [Lean formalization (`grh-compact` in `lsernau/grh-lean`)](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/README.md), pinned to commit [`72fead102f663d5c7a407964a13dc0cf9d977207`](https://github.com/lsernau/grh-lean/commit/72fead102f663d5c7a407964a13dc0cf9d977207).
  The fixed-modulus step follows [the prime number theorem argument in the `grh` edition](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Reduction/Zeros/PrimeNumberTheorem.lean) at the same commit.
- [Andrew Sutherland's independent verification of this Lean commit](https://math.mit.edu/~drew/shortgrh/).

## Files and build

- [proof-of-GRH.pdf](proof-of-GRH.pdf) is the typeset manuscript.
- `main.tex` is the entry point. The manuscript sections are in `sections/`,
  and `references.bib` is in the repository root.

Build with XeLaTeX and BibTeX from the repository root. The commands keep
auxiliary files in a temporary directory and use the timestamp and PDF
conversion of the checked build.

```sh
(
  set -e
  export SOURCE_DATE_EPOCH=1795708800 FORCE_SOURCE_DATE=1 TZ=UTC
  paper_dir=$PWD
  build_dir=$(mktemp -d)
  trap 'rm -rf -- "$build_dir"' EXIT

  run_xelatex() {
    xelatex -no-pdf -interaction=nonstopmode -halt-on-error -no-shell-escape \
      -output-directory="$build_dir" main.tex
  }

  run_xelatex
  (cd "$build_dir" && BIBINPUTS="$paper_dir:" bibtex main)
  run_xelatex
  run_xelatex
  (cd "$build_dir" && xdvipdfmx -q -E -o main.pdf main.xdv)
  mv "$build_dir/main.pdf" proof-of-GRH.pdf
)
```

If XeLaTeX requests another pass, repeat `run_xelatex` before PDF conversion.

## Revision and errata

Equation numbers (67) and (119) refer to the 322-page edition at `163ad1f`.

- The **determinant multiplier in §11.11** applied $\det$ to a product
  of matrices of unequal sizes. The revision writes both block actions
  on the square stacked matrix, giving
  $\det(\delta_h^{-1})\det(\delta_L)$ at each embedding.
  [Issue #4](https://github.com/yuiyuiui/Natural-Language-Proof-Generalized-Riemann-Hypothesis/issues/4)
- The **final branching count** used the source height cutoff for the
  target. The revision counts columns below $\dim Y_m=n_m-1$ and shows
  that the full-height multiplicity on $Y_m$ is zero.
- In **equation (119)** the factor $(bB_0^2)^3$ appeared outside the
  product over embeddings. It now appears once per embedding, giving a
  total factor of $(bB_0^2)^{3f}$.
- The proof of **equation (67)** left the integral test forms and their
  split-place orthogonality unjustified. The revision constructs the forms
  on the original receiver lattice, proves orthogonality for descent, and
  obtains the test for the required line by an unnormalized sum of central
  translates.
- The **first-descent argument** identified the descended form by its
  pairing on the good subspace before proving it belonged there. The
  revision proves principal-level invariance and commutation with the
  marked projector before applying the Gram identity on that subspace.
- **Appendix E.3** gave a combined local loss bound without deriving the
  losses at the two coefficient moduli. The revision bounds the row and
  character blocks at their respective moduli and sums the local degrees
  in the resulting valuation bound.
- The **Selmer and auxiliary-prime arguments** in §9 and Appendix E.2 left
  several local conditions and small-prime cases implicit. The revision
  specifies the local Selmer conditions, gives a uniform odd-cocycle
  bound, and spells out reciprocity at the ordered auxiliary primes.
- The **theta exchange** in §11 omitted steps in the finite Fourier
  matching and passage to the global identity. The revision makes the
  local support and absolute convergence explicit and extends descent
  from the highest Weyl vector to arbitrary Schwartz tests.
- The **single-link second moment** in Appendix B lacked details in the
  finite counting and real integration. The revision gives the finite
  support and measure factors, the real Bessel bounds, and the shell sum.
- **Appendix D.2** left the integral retraction and the four finite-modulus
  cup estimates incomplete. The revision proves the filtration-preserving
  retraction, distinguishes the absolute and one-sided Hodge-jump bounds,
  and checks all four estimates at a common modulus.

The revised steps were independently recomputed. Their use in the
covolume bounds and the deduction of the main theorem was rechecked.

We thank @RayzorYv for pointing out the dimension mismatch and
@cyjin-yl for proposing the correction and providing reproducible Lean checks.
