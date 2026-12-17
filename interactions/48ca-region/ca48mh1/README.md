# ca48mh1

`ca48mh1` is a KSHELL-format interaction for calculations around a `48Ca` core. The file uses a `Z=20, N=28` core, with proton particles in the full `pf` shell and neutron particles in the upper-`pf` orbitals plus `0g9/2`.

In this file convention the neutron `0f7/2` orbital is part of the inert `N=28` core. That is a useful thing to keep visible, because the active neutron and proton spaces are not identical even though both are written in proton-neutron formalism.

## Orbital Space

```text
CA48MH1 orbital space (KSHELL file convention)
Core: Z=20, N=28

            proton orbitals                           neutron orbitals
    major  orbital             SPE             major  orbital             SPE
          active model space                         active model space

  pf   1p1/2   [ 2]   -5.133 MeV           sdg  0g9/2   [10]   -1.795 MeV
  pf   0f5/2   [ 6]   -5.554 MeV           pf   0f5/2   [ 6]   -1.561 MeV
  pf   1p3/2   [ 4]   -6.542 MeV           pf   1p1/2   [ 2]   -3.123 MeV
  pf   0f7/2   [ 8]   -9.626 MeV           pf   1p3/2   [ 4]   -5.146 MeV

  ------------------------- closed-shell boundary -------------------------

  sd   0d3/2   [ 4]  inert core            pf   0f7/2   [ 8]  inert core
  sd   1s1/2   [ 2]  inert core            sd   0d3/2   [ 4]  inert core
  sd   0d5/2   [ 6]  inert core            sd   1s1/2   [ 2]  inert core
  p    0p1/2   [ 2]  inert core            sd   0d5/2   [ 6]  inert core
  p    0p3/2   [ 4]  inert core            p    0p1/2   [ 2]  inert core
  s    0s1/2   [ 2]  inert core            p    0p3/2   [ 4]  inert core
                                           s    0s1/2   [ 2]  inert core
```

## Provenance

The local KSHELL header says:

```text
./nushell2snt.py ca48pn.sp ca48mh1.int  in proton-neutron formalism
```

No paper title, DOI, or author list is included in the header. The file is therefore documented here as a local KSHELL conversion of the NuShellX-style `ca48pn.sp` and `ca48mh1.int` inputs.

The NuShellX@MSU source file `ca48mh1.int` names its origin in its first comment line:

```text
jj34 hamiltonian from Morten Hjorth-Jensen  Jan 2012
```

The NuShellX reference list `label.dat` gives the same attribution ("From Morten Hjorth-Jensen Jan 2012"). Neither names a publication, so the interaction is treated here as an unpublished Hamiltonian by M. Hjorth-Jensen, distributed with the NuShellX@MSU interaction library. `ca48mh1.snt` was checked against `ca48mh1.int`: all 8 single-particle energies and all 369 two-body matrix elements agree once the proton-neutron normalisation factors of the format conversion are taken into account.

The model space is the `48Ca`-core `fpg9/2` space also used with the Sorlin et al. `fpg` interaction, but that interaction is not the source of this file.

Midtboe's dissertation gives useful secondary provenance: it describes `CA48MH1` as a `48Ca`-core interaction calculated by Morten Hjorth-Jensen, included in the NuShellX@MSU interaction library, and based on many-body perturbation theory rather than direct tuning to experimental data.

## Notes

Two versions of the NuShellX file `ca48mh1.int` exist. The earlier one, included here, has the neutron `0g9/2` single-particle energy at `-1.795 MeV`. The copy in the current official NuShellX@MSU distribution has the same two-body matrix elements but sets that energy to `2.952 MeV`, with the header comment "adjusted g9/2 spe to do better around ni68"; it keeps the `-1.795 MeV` line commented out and adds "based on CD-Bonn 3rd order". The current official `ca48mh1` is therefore what this repository calls [ca48mh11](../ca48mh11/README.md), not this entry.

This is the base `ca48mh1` member in the local `ca48mh*` group. Compared with `ca48mh11` and `ca48mh1g`, it keeps the neutron `0g9/2` SPE at `-1.795 MeV`. The proton SPEs are shared across the local `ca48mh*` files.

In the `70Ni` calculations discussed in Midtboe's dissertation, `CA48MH1` was modified by raising the neutron `0g9/2` SPE to `+1.7 MeV`; that local variant is documented separately as `ca48mh1g`.

Local source checksum:

```text
79b4b012cc1bdecc1d523ac2dd3a14e585cfac5b  ca48mh1.snt
```

## Relevant Literature

- O. Sorlin et al., "`^{68}_{28}Ni_{40}: Magicity versus Superfluidity`," Phys. Rev. Lett. 88, 092501 (2002). Background on the `48Ca`-core `fpg9/2` model space; a different interaction, not the source of this file. DOI: [10.1103/PhysRevLett.88.092501](https://doi.org/10.1103/PhysRevLett.88.092501)
- A. Poves, J. Sanchez-Solano, E. Caurier, and F. Nowacki, "Shell model study of the isobaric chains A=50, A=51 and A=52," Nucl. Phys. A 694, 157-198 (2001). Source for the KB3G/full-`pf` interaction ingredients cited in the `fpg` literature. DOI: [10.1016/S0375-9474(01)00967-8](https://doi.org/10.1016/S0375-9474(01)00967-8)
- S. Kahana, H. C. Lee, and C. K. Scott, "Effect of Woods-Saxon Wave Functions on the Calculation of A=18, 206, 210 Spectra with a Realistic Interaction," Phys. Rev. 180, 956-966 (1969). Cited in the `fpg` literature for cross-shell two-body matrix elements involving `g9/2`. DOI: [10.1103/PhysRev.180.956](https://doi.org/10.1103/PhysRev.180.956)
- M. Hjorth-Jensen, T. T. S. Kuo, and E. Osnes, "Realistic effective interactions for nuclear systems," Phys. Rep. 261, 125-270 (1995). General background for realistic shell-model effective interactions. DOI: [10.1016/0370-1573(95)00012-6](https://doi.org/10.1016/0370-1573(95)00012-6)
- P. C. Srivastava and V. K. B. Kota, "Shell-model results in fp and fpg9/2 spaces for 61,63,65Co isotopes," Physics of Atomic Nuclei 74, 971-978 (2011). Useful secondary description of the `48Ca`-core `fpg9/2` setup and its relation to Sorlin et al. DOI: [10.1134/S1063778811070143](https://doi.org/10.1134/S1063778811070143), arXiv: [1004.4443](https://arxiv.org/abs/1004.4443)
- A. C. Larsen, J. E. Midtboe, M. Guttormsen et al., "Enhanced low-energy gamma-decay strength of 70Ni and its robustness within the shell model," Phys. Rev. C 97, 054329 (2018). Uses and discusses `CA48MH1`, `CA48MH2`, and `CA48MH1G`. DOI: [10.1103/PhysRevC.97.054329](https://doi.org/10.1103/PhysRevC.97.054329)
- J. E. Midtboe, "The low-energy enhancement: An experimental and theoretical study of nuclear level densities and gamma-ray strength functions," PhD dissertation, University of Oslo (2019), Sec. 2.8.5.

## Files

- [files/kshell/ca48mh1.snt](files/kshell/ca48mh1.snt)

NuShellX format (from a NuShellX@MSU `sps` folder):

- [files/nushellx/ca48mh1.int](files/nushellx/ca48mh1.int): Proton-neutron format, 369 TBMEs, header "jj34 hamiltonian from Morten Hjorth-Jensen  Jan 2012". This is the source of `ca48mh1.snt` (same SPEs; TBMEs agree after the format normalisation factors). This is the earlier version of the file; the current official NuShellX copy has a different neutron `0g9/2` energy (see Notes).
- [files/nushellx/ca48pn.sp](files/nushellx/ca48pn.sp) (model space)

## Citation

There is no publication introducing this interaction. Cite it as the unpublished `ca48mh1` Hamiltonian of M. Hjorth-Jensen (2012) from the NuShellX@MSU interaction library, together with B. A. Brown and W. D. M. Rae, Nucl. Data Sheets 120, 115 (2014), DOI: [10.1016/j.nds.2014.07.022](https://doi.org/10.1016/j.nds.2014.07.022), and a paper that used it under this name, for example Larsen et al., Phys. Rev. C 97, 054329 (2018), DOI: [10.1103/PhysRevC.97.054329](https://doi.org/10.1103/PhysRevC.97.054329). For the method, cite Hjorth-Jensen, Kuo, and Osnes, Phys. Rep. 261, 125 (1995), DOI: [10.1016/0370-1573(95)00012-6](https://doi.org/10.1016/0370-1573(95)00012-6). For calculations using this exact file, also record the file name and checksum.
