# Hamiltonicity and Spanning Trees in Cayley Graphs

**Author:** Tom Corley  
**Module:** MA4K9 R-Project — University of Warwick, Mathematics Institute  
**Submitted:** April 2025

## Abstract

This dissertation investigates Hamiltonicity in Cayley graphs — the question of whether connected Cayley graphs always contain Hamiltonian paths or cycles that visit every vertex. The work surveys classical results (including abelian groups and groups of prime-power order), explores the relationship between Cayley graphs and vertex-transitive graphs, and develops original results on **spanning trees of maximum degree 3** (3-spannability) — a relaxation of the Lovász conjecture motivated by a problem posed by Itai Benjamini.

The original contribution proves 3-spannability for a range of groups and generating sets from first principles, extending existing literature on Hamiltonian Cayley graphs.

## Structure

| File | Contents |
|---|---|
| `Report.tex` | Main document (entry point) |
| `preamble.tex` | Document setup and macros |
| `titlepage.tex` | Title page |
| `contents.tex` | Table of contents |
| `Introduction.tex` | Background and overview |
| `Preliminaries.tex` | Graph theory and group theory foundations |
| `Cayley.tex` | Cayley graphs — definitions, properties, examples |
| `Hamiltonicity.tex` | Survey of Hamiltonicity results in the literature |
| `Computation.tex` | Computational results |
| `Trees.tex` | Spanning trees and 3-spannability (original work) |
| `Results on Cayley Graphs.tex` | Additional results |
| `Conclusion.tex` | Summary and further directions |
| `Appendix*.tex` | Appendices (AE, FT, GA, GD, PG, PR) |
| `Report.pdf` | Compiled dissertation |
| `pres.tex` / `pres.pdf` | Presentation slides |

## Building

Requires a standard LaTeX distribution (pdflatex + standard packages).

```bash
pdflatex Report.tex
pdflatex Report.tex   # twice for table of contents
```
