# ca48mh2

`ca48mh2` is a KSHELL-format interaction for calculations around a `48Ca` core. The file uses a `Z=20, N=28` core, with proton particles in the full `pf` shell and neutron particles in the upper-`pf` orbitals plus `0g9/2`.

This entry is the base `ca48mh2` member in the local `ca48mh*` group. Compared with the `ca48mh1` family, it changes the neutron SPE set and several two-body matrix elements.

## Orbital Space

```text
CA48MH2 orbital space (KSHELL file convention)
Core: Z=20, N=28

            proton orbitals                           neutron orbitals
    major  orbital             SPE             major  orbital             SPE
          active model space                         active model space

  pf   1p1/2   [ 2]   -5.133 MeV           sdg  0g9/2   [10]   -0.173 MeV
  pf   0f5/2   [ 6]   -5.554 MeV           pf   0f5/2   [ 6]   -0.366 MeV
  pf   1p3/2   [ 4]   -6.542 MeV           pf   1p1/2   [ 2]   -1.989 MeV
  pf   0f7/2   [ 8]   -9.626 MeV           pf   1p3/2   [ 4]   -4.282 MeV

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
../bin/nushell2snt.py ca48pn.sp ca48mh2.int  in proton-neutron formalism
```

No paper title, DOI, or author list is included in the header. The file is therefore documented here as a local KSHELL conversion of the NuShellX-style `ca48pn.sp` and `ca48mh2.int` inputs.

The model space is the `48Ca`-core `fpg9/2` space also used with the Sorlin et al. `fpg` interaction. The parent interaction [ca48mh1](../ca48mh1/README.md) is an unpublished Hamiltonian by M. Hjorth-Jensen (2012), as stated in the header of the NuShellX file `ca48mh1.int`. The NuShellX file `ca48mh2.int` was not available for checking, so the author and date of the `ca48mh2` modifications are not confirmed here.

Midtboe's dissertation describes `CA48MH2` as a variant of `CA48MH1` where the neutron-neutron TBMEs are replaced by `JJ44PNA`-type parameters and diagonal proton `0f7/2` matrix elements are modified using the `54Fe` spectrum.

## Notes

`ca48mh2` keeps the same active orbitals and proton SPEs as `ca48mh1`, but changes the neutron SPE set. In this copied file the neutron SPEs are `0f5/2 = -0.366 MeV`, `1p3/2 = -4.282 MeV`, `1p1/2 = -1.989 MeV`, and `0g9/2 = -0.173 MeV`.

The `70Ni` paper reprinted in the dissertation treats `CA48MH2` as complementary to `CA48MH1G`: it gives a different account of low-lying structure while producing a similar low-energy `M1` upbend slope.

Local source checksum:

```text
2485c3b3f08ae16e2adfa872afbd5c6d155629bd  ca48mh2.snt
```

## Relevant Literature

- O. Sorlin et al., "`^{68}_{28}Ni_{40}: Magicity versus Superfluidity`," Phys. Rev. Lett. 88, 092501 (2002). Background on the `48Ca`-core `fpg9/2` model space; a different interaction, not the source of this file. DOI: [10.1103/PhysRevLett.88.092501](https://doi.org/10.1103/PhysRevLett.88.092501)
- A. Poves, J. Sanchez-Solano, E. Caurier, and F. Nowacki, "Shell model study of the isobaric chains A=50, A=51 and A=52," Nucl. Phys. A 694, 157-198 (2001). Source for the KB3G/full-`pf` interaction ingredients cited in the `fpg` literature. DOI: [10.1016/S0375-9474(01)00967-8](https://doi.org/10.1016/S0375-9474(01)00967-8)
- S. Kahana, H. C. Lee, and C. K. Scott, "Effect of Woods-Saxon Wave Functions on the Calculation of A=18, 206, 210 Spectra with a Realistic Interaction," Phys. Rev. 180, 956-966 (1969). Cited in the `fpg` literature for cross-shell two-body matrix elements involving `g9/2`. DOI: [10.1103/PhysRev.180.956](https://doi.org/10.1103/PhysRev.180.956)
- M. Hjorth-Jensen, T. T. S. Kuo, and E. Osnes, "Realistic effective interactions for nuclear systems," Phys. Rep. 261, 125-270 (1995). General background for realistic shell-model effective interactions. DOI: [10.1016/0370-1573(95)00012-6](https://doi.org/10.1016/0370-1573(95)00012-6)
- P. C. Srivastava and V. K. B. Kota, "Shell-model results in fp and fpg9/2 spaces for 61,63,65Co isotopes," Physics of Atomic Nuclei 74, 971-978 (2011). Useful secondary description of the `48Ca`-core `fpg9/2` setup and its relation to Sorlin et al. DOI: [10.1134/S1063778811070143](https://doi.org/10.1134/S1063778811070143), arXiv: [1004.4443](https://arxiv.org/abs/1004.4443)
- A. F. Lisetskiy, B. A. Brown, M. Horoi, and H. Grawe, "New T = 1 effective interactions for the f5/2 p3/2 p1/2 g9/2 model space: Implications for valence-mirror symmetry and seniority isomers," Phys. Rev. C 70, 044314 (2004). Literature trail for the `JJ44PNA`-type neutron-neutron TBMEs discussed in the dissertation. DOI: [10.1103/PhysRevC.70.044314](https://doi.org/10.1103/PhysRevC.70.044314)
- A. C. Larsen, J. E. Midtboe, M. Guttormsen et al., "Enhanced low-energy gamma-decay strength of 70Ni and its robustness within the shell model," Phys. Rev. C 97, 054329 (2018). Uses and discusses `CA48MH2`. DOI: [10.1103/PhysRevC.97.054329](https://doi.org/10.1103/PhysRevC.97.054329)
- J. E. Midtboe, "The low-energy enhancement: An experimental and theoretical study of nuclear level densities and gamma-ray strength functions," PhD dissertation, University of Oslo (2019), Sec. 2.8.5.

## Files

- [files/kshell/ca48mh2.snt](files/kshell/ca48mh2.snt)

## Citation

No publication introducing this interaction is known. Cite a paper that used it under this name, for example Larsen et al., Phys. Rev. C 97, 054329 (2018), DOI: [10.1103/PhysRevC.97.054329](https://doi.org/10.1103/PhysRevC.97.054329), and note that it is a variant of the unpublished `ca48mh1` Hamiltonian of M. Hjorth-Jensen from the NuShellX@MSU interaction library. Sorlin et al., Phys. Rev. Lett. 88, 092501 (2002) describes a different interaction in the same model space and should not be cited as the source. For calculations using this exact file, also record the file name and checksum.
