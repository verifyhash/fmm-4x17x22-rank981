# Matrix multiplication scheme for 4x17x22 with 981 multiplications

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25150324.svg)](https://doi.org/10.5281/zenodo.25150324)

One explicit bilinear (non-commutative) scheme, valid over any field of characteristic zero:

| format `<n,m,p>` | multiplications here | best listed value found | difference |
|---|---|---|---|
| `<4,17,22>` | **981** | 983 | -2 |

`<n,m,p>` denotes the product of an n x m matrix by an m x p matrix. By the usual symmetries the same
count holds for every permutation of the three dimensions.

## Prior art compared against

All three sources were retrieved on 2026-12-13 between 09:35:13Z and 09:39Z.

* https://github.com/avivorly/matmul-explicit-schemes, file `matmulcatalog-index.json`:
  `<4,17,22>` listed with 983 multiplications (file `r13/4x17x22-r983.json`, rational
  coefficients). This is the best listed value found.
* Catalogue of fast matrix multiplication algorithms, https://fmm.univ-lille.fr, retrieved
  2026-12-13T09:35:13Z: `<4,17,22>` listed with 998 multiplications (given there as
  2 x `<2,5,7:55>` + 2 x `<2,5,8:63>` + 4 x `<2,6,8:75>` + 7 x `<2,6,7:66>`).
* https://github.com/solven-eu/matmulcatalog, file `docs/catalog.json`: `<4,17,22>` listed with
  998 (its recorded external best is also 998); file `docs/cited-bounds.json`: one entry for this
  format, 824, for a commutative-only algorithm from a 2009 thesis. Commutative algorithms are not
  bilinear schemes (they only work when the entries commute and do not give a tensor
  decomposition), so that value is not comparable with the one here; the file lists no
  non-commutative value for this format.

In addition, the best value obtainable for `<4,17,22>` from the union of these three tables by
splitting one dimension in two (sum of two listed values) or by a product of two listed formats
is still 983.

Limits of this comparison: only the sources above were consulted. A lower value published elsewhere
would supersede the comparison; the scheme itself and its check would remain valid.

## What the scheme is

The classical 7-product scheme for `<2,2,2>` applied to block matrices whose blocks do *not* all
have the same size: 4 = 2+2, 17 = 9+8, 22 = 11+11. A block product only needs the size of the
blocks that actually occur in its two factors and in the outputs it contributes to, so only 4 of the
7 block products involve the block of size 9:

    4 x <2,9,11:147> + 3 x <2,8,11:131> = 588 + 393 = 981.

The inner schemes are the ones published in the first source above (files `r12/2x9x11-r147.json`
and `r12/2x8x11-r131.json`); they are not new and all credit for them belongs to their authors as
listed there. The contribution here is only the combination, expanded into a fully explicit
scheme, and its exact check. The improvement is small (2 multiplications out of 983). The value is
an upper bound on the tensor rank; nothing is claimed about optimality.

## Data

`tensors/mm_4x17x22_rank981.txt`. First line: `n m p r`. Then r lines `U | V | W`, each part a list
of `row,col,coefficient` (0-based indices, exact rationals). For A (n x m), B (m x p) and
C = A.B (n x p):

    M_t = (sum_ij U_t[i][j] A[i][j]) * (sum_jk V_t[j][k] B[j][k]),     C[i][k] = sum_t W_t[i][k] M_t.

## Verification

    python3 verify_fmm_4x17x22.py

Zero dependencies (Python 3 standard library). It expands sum_t U_t (x) V_t (x) W_t exactly and
compares all (n m)(m p)(n p) = 2,238,016 coefficients with the matrix multiplication tensor, then
runs a fail-closed mutation test (a changed coefficient, a removed coefficient or a removed product
must be rejected), and prints `[VERIFY PASS]`.

## License

MIT, see `LICENSE`.

<!-- VERIFYHASH_PRIOR_ART_START -->
## Live Prior-Art Verification

- **Verified (UTC):** `2026-12-13T09:53:13Z`
- **Strongest Prior Published Record Checked:** README cites the avivorly/matmul-explicit-schemes catalogue entry <4,17,22> = 983 (r13/4x17x22-r983.json) and the Sedoglavic catalogue at fmm.univ-lille.fr, which lists 998. My searches (Lille catalogue, Perminov 2026 arXiv:2603.02398 and 2606.02480, Kauers et al. flip-graph papers, general web) found no published bilinear value ≤ 981 for <4,17,22>.
- **Live External Sources Checked:**
  - https://fmm.univ-lille.fr/2x9x11.html (lists <2,9,11:154>, Hopcroft-Kerr)
  - https://fmm.univ-lille.fr/2x8x11.html (lists <2,8,11:138>)
  - https://fmm.univ-lille.fr/4x18x22.html (neighbouring format, 1059)
  - https://arxiv.org/abs/2603.02398 (Perminov 2026, open-source flip-graph framework, 79 improved formats)
  - https://arxiv.org/html/2606.02480 (Perminov 2026, meta flip graph + serendipitous product, 207 improved formats)
  - https://arxiv.org/abs/2510.19787 (Kauers-Wood meta flip graph)
  - https://arxiv.org/pdf/2212.01175 (Kauers-Moosbauer flip graphs)
  - https://www.alphaxiv.org/abs/2606.13408 (explicit-scheme catalogue paper)
<!-- VERIFYHASH_PRIOR_ART_END -->
