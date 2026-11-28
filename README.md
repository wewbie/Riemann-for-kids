# The Dirichlet generalized Riemann hypothesis

The 331-page manuscript presents a complete, unconditional natural-language
proof of the Dirichlet generalized Riemann hypothesis. It compares two bounds
for the squared covolume of the same family of theta lifts. The prime number
theorem for a fixed modulus converts the resulting prime-power estimate to
the form needed for the zero criterion.

**Authors:** Levent Alpöge and Claude

**Lean-to-natural-language translation:** Kaiwen Jin ([yui.ui.siki@gmail.com](mailto:yui.ui.siki@gmail.com))

## Revision and errata

This revision uses separate determinants for the unequal-rank changes of
basis in §11.11 and corrects the column heights in the final branching step.
It includes the full product over embeddings in (119), specifies the
integral test forms and their orthogonality in (67), identifies the subspace
used in the first descent, and counts the row and character-block losses
separately in Appendix E.3. The equation numbers refer to the edition at
`163ad1f`. [Issue #4](https://github.com/yuiyuiui/Natural-Language-Proof-Generalized-Riemann-Hypothesis/issues/4)

The completed arguments in §§9 and 11 and Appendices B, D, and E were
independently recomputed in the manuscript audit. Their use in the
covolume bounds and the deduction of the main theorem was rechecked.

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
