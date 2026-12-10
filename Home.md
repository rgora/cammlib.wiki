# camm-pyscf

Cumulative atomic multipole moments (CAMM), transition CAMM (TrCAMM) and related distributed multipole models
for densities computed with [PySCF](https://pyscf.org): ground and excited states (TDDFT/TDA), spin-free X2C
and two-component (spin–orbit) relativistic densities. Distributed moments are handled as objects that can be
moved rigidly and made to interact, which gives multipole interaction energies, Coulombic excitonic couplings
and rigid scans of both without new quantum-chemical calculations.

- [Theory](Theory): CAMM (moments about the nuclei and the equivalent additive-moment recursion), multipole
  interaction energies and couplings, CABMM, LMTP, ESP/TrESP charges, rigid transformations, traceless moments
  and relativistic densities.
- [References](References): citation of the software and of the method papers.

Installation, examples and tests are described in the
[repository README](https://github.com/rgora/camm-pyscf#readme).

## Citing

R. W. Góra, B. Błasiak, *camm-pyscf: cumulative atomic multipole moments for PySCF densities*, Zenodo (2026),
doi:[10.5281/zenodo.25016582](https://doi.org/10.5281/zenodo.25016582), together with the papers defining the
models used (see [References](References)).
