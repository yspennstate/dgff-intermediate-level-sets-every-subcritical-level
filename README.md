# Intermediate level sets of the planar discrete Gaussian free field at every subcritical level

[Paper (PDF)](paper/main.pdf)

Zenodo: [doi:10.5281/zenodo.25627142](https://doi.org/10.5281/zenodo.25627142) (all versions).

Yitzchak Shmalo

Take the discrete Gaussian free field on a square of side N with zero boundary values, and count the sites where it exceeds a fixed fraction λ of its typical maximum, 0 < λ < 1. Biskup and Louidor proved that the normalized count converges in law to the mass of a Liouville quantum gravity measure. The paper studies how fast.

- The normalized count has an expansion to every order in 1/log N, for every 0 < λ < 1. The coefficients are derivatives of the limiting mass in the level.
- The expansion holds in L^p for every p < 1/λ², in a coupling of all the fields with one continuum free field. In this coupling the limit is almost surely the mass of that field.
- The Wasserstein-1 distance to the limit law is of exact order 1/log N.
- The upper tail is found at thresholds up to any power of log N.

An earlier paper, [dgff-intermediate-level-sets-log-rate](https://github.com/yspennstate/dgff-intermediate-level-sets-log-rate), treats λ < 1/√2 by second moments. The lower tail is in [dgff-small-level-sets-and-small-masses](https://github.com/yspennstate/dgff-small-level-sets-and-small-masses).

Open: domains with a curved boundary, expansions that see the local shape of the field, and the constant in the Wasserstein distance. The last section of the paper lists five questions.

The proofs were found by AI agents and read by other AI agents. No mathematician has checked them yet.

The paper is `paper/main.pdf`, with source `paper/main.tex`.
