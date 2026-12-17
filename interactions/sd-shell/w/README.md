# w

`w` is the KSHELL copy of Wildenthal's USD interaction for the `sd` shell. The file uses a `Z=8, N=8` core, so nuclei are represented with proton and neutron particles above a `16O` inert core.

This is the older USD-family interaction that USDA and USDB were later refitted from.

## Orbital Space

```text
W orbital space (KSHELL file convention)
Core: Z=8, N=8

            proton orbitals                           neutron orbitals
    major  orbital             SPE             major  orbital             SPE
          active model space                         active model space

  sd   0d3/2   [ 4]    1.647 MeV           sd   0d3/2   [ 4]    1.647 MeV
  sd   1s1/2   [ 2]   -3.164 MeV           sd   1s1/2   [ 2]   -3.164 MeV
  sd   0d5/2   [ 6]   -3.948 MeV           sd   0d5/2   [ 6]   -3.948 MeV

  ------------------------- closed-shell boundary -------------------------

  p    0p1/2   [ 2]  inert core            p    0p1/2   [ 2]  inert core
  p    0p3/2   [ 4]  inert core            p    0p3/2   [ 4]  inert core
  s    0s1/2   [ 2]  inert core            s    0s1/2   [ 2]  inert core
```

## Provenance

The local KSHELL file header identifies this as Wildenthal's USD interaction for the `sd` shell and cites Brown and Wildenthal, Annu. Rev. Nucl. Part. Sci. 38, 29 (1988).

## Notes

`w.snt` is the older Wildenthal/USD `sd`-shell interaction. USDA and USDB use the same `16O` core and `sd`-shell model space, but are later Brown-Richter refits of the USD-family Hamiltonian.

Midtboe's dissertation summarizes the original USD/Wildenthal interaction as a fit to 380 distinct energy states in `sd`-shell nuclei. In the same summary, the USD-family interactions are described as having three single-particle energies and 63 two-body matrix elements under the assumption of isospin symmetry.

The local file header says:

```text
Wildenthal's USD interaction for sd-shell
B. A. Brown and B. H. Wildenthal, Annu. Rev. Nucl. Part. Sci. 38, 29 (1988)
```

It also records default effective charges:

```text
eff_charge = 1.3, 0.5
```

The short name `w` appears to be a local interaction-library shorthand for the Wildenthal/USD interaction. The physical interaction should be cited through the USD/Wildenthal literature rather than through the short file name.

## Relevant Literature

- B. H. Wildenthal, "Empirical strengths of spin operators in nuclei," Prog. Part. Nucl. Phys. 11, 5-51 (1984). Early USD/Wildenthal `sd`-shell interaction context. DOI: [10.1016/0146-6410(84)90011-5](https://doi.org/10.1016/0146-6410(84)90011-5)
- B. A. Brown and B. H. Wildenthal, "Status of the Nuclear Shell Model," Annu. Rev. Nucl. Part. Sci. 38, 29-66 (1988). Literature reference cited by the local KSHELL `w.snt` header. DOI: [10.1146/annurev.ns.38.120188.000333](https://doi.org/10.1146/annurev.ns.38.120188.000333)
- B. Alex Brown and W. A. Richter, "New \"USD\" Hamiltonians for the sd shell," Phys. Rev. C 74, 034315 (2006). Introduces the later USDA and USDB refits from the USD-family interaction. DOI: [10.1103/PhysRevC.74.034315](https://doi.org/10.1103/PhysRevC.74.034315)
- J. E. Midtboe, "The low-energy enhancement: An experimental and theoretical study of nuclear level densities and gamma-ray strength functions," PhD dissertation, University of Oslo (2019), Sec. 2.8.1.

## Files

- [files/kshell/w.snt](files/kshell/w.snt)

NuShellX format (from a NuShellX@MSU `sps` folder):

- [files/nushellx/w.int](files/nushellx/w.int): Isospin format, 63 TBMEs, SPE 1.6466/-3.9478/-3.1635 (d3/2,d5/2,s1/2). Header: 18/A^0.3 scaling, OXBASH SHSP.FOR note, 'ERROR CHANGED AUG 1988' for <d5/2 d3/2|d5/2 d3/2> J=2 T=1 = -0.2878, SPEs relative to 40Ca also quoted. T=1 TBMEs agree with the repo's KSHELL w.snt to 1e-7 (up to phase convention on swapped-orbit elements).
- [files/nushellx/wpn.int](files/nushellx/wpn.int): Proton-neutron expansion of w.int (218 entries, CRLF line endings). The pp/nn blocks equal the w.int T=1 elements to within 0.005. The header notes two pn elements that were 'added' on May 6th 2008 (an earlier version was missing them).
- [files/nushellx/sdpfw.int](files/nushellx/sdpfw.int): Same 63 USD TBMEs multiplied by (40/18)^0.3 = 1.2703 (measured ratio 1.2703 +- 0.003), so scaled to A=40. Orbit order d5/2,d3/2,s1/2 plus four fp orbits with SPE 0. Header says 'USD ... for A=40'.
- [files/nushellx/sdpfwpn.int](files/nushellx/sdpfwpn.int): pn expansion of sdpfw.int on a 14-orbit sd-pf pn space. 218 entries, sd-only. pp block identical to sdpfw.int.
- [files/nushellx/sd.sp](files/nushellx/sd.sp) (model space)
- [files/nushellx/sdpn.sp](files/nushellx/sdpn.sp) (model space)

## Citation

B. A. Brown and B. H. Wildenthal, "Status of the Nuclear Shell Model," Annu. Rev. Nucl. Part. Sci. 38, 29-66 (1988). DOI: [10.1146/annurev.ns.38.120188.000333](https://doi.org/10.1146/annurev.ns.38.120188.000333)
