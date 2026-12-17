# sn100pn

`sn100pn` is a shell-model interaction for the 132Sn region on the `N <= 82` side. The KSHELL file uses a `Z=50, N=50` core convention, so nuclei are represented with proton and neutron particles in the 50-82 shell.

For example, `133Xe` can be represented as 4 valence protons and 29 valence neutrons outside a `100Sn`-like core. This avoids explicit hole bookkeeping, although the source paper often discusses the same physics using a 132Sn closed-shell reference and neutron holes.

## Orbital Space

```text
SN100PN orbital space (KSHELL file convention)
Core: Z=50, N=50

            proton orbitals                           neutron orbitals
    major  orbital             SPE             major  orbital             SPE
          active model space                         active model space

  pfh  0h11/2  [12]    3.605 MeV           pfh  0h11/2  [12]   -8.815 MeV
  sdg  1d3/2   [ 4]    3.316 MeV           sdg  2s1/2   [ 2]   -8.694 MeV
  sdg  2s1/2   [ 2]    3.224 MeV           sdg  1d3/2   [ 4]   -8.717 MeV
  sdg  1d5/2   [ 6]    1.562 MeV           sdg  1d5/2   [ 6]  -10.289 MeV
  sdg  0g7/2   [ 8]    0.807 MeV           sdg  0g7/2   [ 8]  -10.609 MeV

  ------------------------- closed-shell boundary -------------------------

  sdg  0g9/2   [10]  inert core            sdg  0g9/2   [10]  inert core
  pf   1p1/2   [ 2]  inert core            pf   1p1/2   [ 2]  inert core
  pf   1p3/2   [ 4]  inert core            pf   1p3/2   [ 4]  inert core
  pf   0f5/2   [ 6]  inert core            pf   0f5/2   [ 6]  inert core
  pf   0f7/2   [ 8]  inert core            pf   0f7/2   [ 8]  inert core
  sd   0d3/2   [ 4]  inert core            sd   0d3/2   [ 4]  inert core
  sd   1s1/2   [ 2]  inert core            sd   1s1/2   [ 2]  inert core
  sd   0d5/2   [ 6]  inert core            sd   0d5/2   [ 6]  inert core
  p    0p1/2   [ 2]  inert core            p    0p1/2   [ 2]  inert core
  p    0p3/2   [ 4]  inert core            p    0p3/2   [ 4]  inert core
  s    0s1/2   [ 2]  inert core            s    0s1/2   [ 2]  inert core
```

## Provenance

The local KSHELL file header says that `SN100PN` comes from `nushell@msu`, is based on `sn132g.int`, and is the interaction used in Brown et al., Phys. Rev. C 71, 044317 (2005).

The literal name `sn100pn` appears to be a NuShell/OXBASH/NuShellX interaction-library identifier rather than a name introduced in the paper itself.

## Notes

Brown et al. discuss `N <= 82` systems using a 132Sn closed-shell reference with neutron holes. The KSHELL file instead uses a `Z=50, N=50` core and places both proton and neutron particles in the 50-82 shell.

For `133Xe`, this means:

```text
Z = 54 -> 4 valence protons
N = 79 -> 29 valence neutrons
```

This is equivalent to the paper's `4 proton particles + 3 neutron holes` description, but the file itself uses particle-on-top bookkeeping.

The interaction physics is attributed to Brown et al. (2005). The exact `sn100pn` name appears to come from the NuShell@MSU interaction library, but a public source identifying who coined the file name has not yet been found.

## Relevant Literature

- B. A. Brown, N. J. Stone, J. R. Stone, I. S. Towner, and M. Hjorth-Jensen, "Magnetic moments of the 2+1 states around 132Sn," Phys. Rev. C 71, 044317 (2005). Source paper for the CD-Bonn-based 132Sn-region interaction. DOI: [10.1103/PhysRevC.71.044317](https://doi.org/10.1103/PhysRevC.71.044317)
- S. Das and M. Saha Sarkar, "Cross-shell excitations in doubly magic 132Sn and its nearest neighbours," Nucl. Phys. A 1014, 122262 (2021). Constructs a cross-shell interaction from the widely used `sn100pn` and `CWG` interactions. DOI: [10.1016/j.nuclphysa.2021.122262](https://doi.org/10.1016/j.nuclphysa.2021.122262); arXiv: [2005.09411](https://arxiv.org/abs/2005.09411)
- B. Bhoy and P. C. Srivastava, "Systematic shell model study for N=82 and N=126 isotones and nuclear isomers," J. Phys. G: Nucl. Part. Phys. (2022). Uses `SN100PN` for systematic N=82 isotone calculations and summarizes the interaction components and SPEs. DOI: [10.1088/1361-6471/ac76da](https://doi.org/10.1088/1361-6471/ac76da); arXiv: [2205.11451](https://arxiv.org/abs/2205.11451)

## Files

- [files/kshell/sn100pn.snt](files/kshell/sn100pn.snt)

NuShellX format (from a NuShellX@MSU `sps` folder):

- [files/nushellx/sn100pp.int](files/nushellx/sn100pp.int): pp T=1 part, 160 TBME, proton SPEs 0.8072 1.5623 3.3160 3.2238 3.6051 (g7 d5 d3 s1 h11). Identical to the pp block of sn132g. Older than the official-zip copy (only header comment differs: official adds '!pn').
- [files/nushellx/sn100nn.int](files/nushellx/sn100nn.int): nn part, 160 TBME, 'based on sn132g6', 0.9 G + monopole; neutron SPEs -10.6089 -10.2893 -8.7167 -8.6944 -8.8152 (fit to 100Sn-132Sn BEs). Official zip version has different neutron SPEs ('n spe from jj45pnb.int'); the archive keeps the original 2005 SPEs, which are the ones in the repo's sn100pn.snt. TBMEs identical to jj45ann.int/ni78nn.int (orbit labels shifted).
- [files/nushellx/sn100pn.int](files/nushellx/sn100pn.int): pn part, 862 lines (542 distinct TBME), no SPEs; identical to the pn block of sn132g. Official copy differs only by a '!pn' comment.
- [files/nushellx/sn100co.int](files/nushellx/sn100co.int): Coulomb pp part 'based on sn132c.int', 160 TBME, no SPEs. Official copy differs only in header comment.
- [files/nushellx/jj55pna.int](files/nushellx/jj55pna.int): Summed file (header lists spe_norm/tbme_norm: sn100nn scaled 0.9): pp = sn100pp+sn100co, nn = 0.9*sn100nn, pn = sn100pn (verified numerically, 0 mismatches). Three value columns per line; pn written with both T labels. Identical to the official-zip copy. The repo's sn100pn.snt is this file converted to KSHELL format (712 TBME equal, 150 pn TBME scaled by 1/sqrt(2), a format-convention factor).
- [files/nushellx/jj55.sp](files/nushellx/jj55.sp) (model space)
- [files/nushellx/jj55pn.sp](files/nushellx/jj55pn.sp) (model space)

## Citation

B. A. Brown, N. J. Stone, J. R. Stone, I. S. Towner, and M. Hjorth-Jensen, "Magnetic moments of the 2+1 states around 132Sn," Phys. Rev. C 71, 044317 (2005). DOI: [10.1103/PhysRevC.71.044317](https://doi.org/10.1103/PhysRevC.71.044317)
