# jj44pna

`jj44pna` is a KSHELL-format interaction for the `f5/2 p3/2 p1/2 g9/2` model space. The file header specifies a `56Ni` core.

**Like-particle interaction only:** all 204 proton-neutron two-body matrix elements (TBMEs) in the file are zero. The interaction is intended for `Z = 28` isotopes (valence neutrons) and `N = 50` isotones (valence protons). It should not be used as is for nuclei in which both the proton and neutron spaces are partially filled.

## Orbital Space

```text
JJ44PNA orbital space (KSHELL file convention)
Core: Z=28, N=28

            proton orbitals                           neutron orbitals
    major  orbital             SPE             major  orbital             SPE
          active model space                         active model space

  sdg  0g9/2   [10]   -8.905 MeV           sdg  0g9/2   [10]   -5.255 MeV
  pf   1p1/2   [ 2]  -12.044 MeV           pf   1p1/2   [ 2]   -8.361 MeV
  pf   1p3/2   [ 4]  -13.437 MeV           pf   0f5/2   [ 6]   -9.153 MeV
  pf   0f5/2   [ 6]  -14.938 MeV           pf   1p3/2   [ 4]   -9.988 MeV

  ------------------------- closed-shell boundary -------------------------

  pf   0f7/2   [ 8]  inert core            pf   0f7/2   [ 8]  inert core
  sd   0d3/2   [ 4]  inert core            sd   0d3/2   [ 4]  inert core
  sd   1s1/2   [ 2]  inert core            sd   1s1/2   [ 2]  inert core
  sd   0d5/2   [ 6]  inert core            sd   0d5/2   [ 6]  inert core
  p    0p1/2   [ 2]  inert core            p    0p1/2   [ 2]  inert core
  p    0p3/2   [ 4]  inert core            p    0p3/2   [ 4]  inert core
  s    0s1/2   [ 2]  inert core            s    0s1/2   [ 2]  inert core
```

## Provenance

The local KSHELL header says:

```text
../bin/nushell2snt.py jj44pn.sp jj44pna.int  in proton-neutron formalism
```

The header does not name a paper. A comparison with Table I of Lisetskiy et al., Phys. Rev. C 70, 044314 (2004) identifies that paper as the source: all 65 proton-proton and 65 neutron-neutron TBMEs agree, after accounting for the phase from the ordering of the orbitals, and seven of the eight single-particle energies (SPEs) agree. The exception is described under [Neutron 0f5/2 SPE](#neutron-0f52-spe).

The paper derives only the `T = 1` part of the interaction, with separate fits for `57Ni`-`78Ni` (neutrons) and `79Cu`-`100Sn` `N = 50` isotones (protons). The starting point is a Bonn-C `G` matrix with core-polarization corrections based on a `56Ni` core. The reported average deviations are 241 keV for neutrons and 124 keV for protons. The paper gives no proton-neutron interaction and describes combining the two Hamiltonians with one as the next step.

Midtboe's dissertation also links the `JJ44PNA` parameters to this paper. The dissertation also notes that `CA48MH2` is obtained from `CA48MH1` by replacing the neutron-neutron TBMEs with `JJ44PNA`-type parameters and modifying diagonal proton `0f7/2` matrix elements.

## Notes

The file has proton and neutron spaces with the same orbital labels, but different proton and neutron SPEs and TBMEs, since the two sets were fitted separately.

### Proton and neutron SPE references

According to the caption of Fig. 3 in Lisetskiy et al., the neutron SPEs are relative to a `56Ni` core and the proton SPEs are relative to a `78Ni` core. The proton SPEs therefore already include the effect of a filled neutron `f5/2 p3/2 p1/2 g9/2` space (22 neutrons). Adding a proton-neutron interaction on top of a `56Ni` core without readjusting the proton SPEs would count this effect twice.

### Neutron 0f5/2 SPE

| Source | Neutron `0f5/2` SPE | Relative to `1p3/2` |
| --- | ---: | ---: |
| `jj44pna.snt` | -9.1534 MeV | 0.835 MeV |
| Lisetskiy et al., Table I | -9.5134 MeV | 0.475 MeV |
| Lisetskiy et al., Fig. 3 (`57Ni`) | - | 0.836 MeV |

The value in the file is consistent with Fig. 3, which suggests that two digits are transposed in the value printed in Table I.

### Checksum

Local source checksum:

```text
33d6a6a64703451a593c8261190c8187ff79935b  jj44pna.snt
```

## Relevant Literature

- A. F. Lisetskiy, B. A. Brown, M. Horoi, and H. Grawe, "New T = 1 effective interactions for the f5/2 p3/2 p1/2 g9/2 model space: Implications for valence-mirror symmetry and seniority isomers," Phys. Rev. C 70, 044314 (2004). DOI: [10.1103/PhysRevC.70.044314](https://doi.org/10.1103/PhysRevC.70.044314)
- J. E. Midtboe, "The low-energy enhancement: An experimental and theoretical study of nuclear level densities and gamma-ray strength functions," PhD dissertation, University of Oslo (2019), Secs. 2.8.5 and Paper I.

## Files

- [files/kshell/jj44pna.snt](files/kshell/jj44pna.snt)

NuShellX format (from a NuShellX@MSU `sps` folder):

- [files/nushellx/jj44pna.int](files/nushellx/jj44pna.int): pn format, 130 TBMEs (65 pp + 65 nn, no pn), proton SPEs -14.9381 -13.4374 -12.0436 -8.9047 (78Ni-core values), neutron SPEs -9.1534 -9.9883 -8.3608 -5.2546. Header: 'T=1 (pp and nn) interactions only', 'for the li.sps model space'. This is the NuShellX source of the repo's existing jj44pna.snt (same SPEs, incl. the -9.1534 neutron f5/2 value discussed in the repo README).
- [files/nushellx/n50li.int](files/nushellx/n50li.int): Isospin-format file with only the proton (N = 50 isotone) set: 65 TBMEs, SPEs equal to the jj44pna proton SPEs. For use with jj44.sp for N = 50 isotones.
- [files/nushellx/z28li.int](files/nushellx/z28li.int): Isospin-format file with only the neutron (Ni isotope) set: 65 TBMEs, SPEs equal to the jj44pna neutron SPEs (neutron f5/2 -9.1534).
- [files/nushellx/jj44pn.sp](files/nushellx/jj44pn.sp) (model space)

## Citation

For calculations using this exact file, cite the local file name and checksum. For the interaction family, cite Lisetskiy et al., Phys. Rev. C 70, 044314 (2004).
