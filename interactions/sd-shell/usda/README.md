# usda

`usda` is one of the Brown-Richter updated USD Hamiltonians for the `sd` shell. The file uses a `Z=8, N=8` core, so nuclei are represented with proton and neutron particles above a `16O` inert core.

USDA uses the same model space as the older Wildenthal/USD interaction, but with refitted single-particle energies and two-body matrix elements.

## Orbital Space

```text
USDA orbital space (KSHELL file convention)
Core: Z=8, N=8

            proton orbitals                           neutron orbitals
    major  orbital             SPE             major  orbital             SPE
          active model space                         active model space

  sd   0d3/2   [ 4]    1.980 MeV           sd   0d3/2   [ 4]    1.980 MeV
  sd   1s1/2   [ 2]   -3.061 MeV           sd   1s1/2   [ 2]   -3.061 MeV
  sd   0d5/2   [ 6]   -3.944 MeV           sd   0d5/2   [ 6]   -3.944 MeV

  ------------------------- closed-shell boundary -------------------------

  p    0p1/2   [ 2]  inert core            p    0p1/2   [ 2]  inert core
  p    0p3/2   [ 4]  inert core            p    0p3/2   [ 4]  inert core
  s    0s1/2   [ 2]  inert core            s    0s1/2   [ 2]  inert core
```

## Provenance

The local KSHELL file header identifies this as `USDA sd shell from sd.sp usda.int` and cites Richter, Mkhize, and Brown, Phys. Rev. C 78, 064302 (2008). The USDA Hamiltonian itself was introduced in Brown and Richter, Phys. Rev. C 74, 034315 (2006).

## Notes

USDA is a later Brown-Richter refit of the USD-family `sd`-shell Hamiltonian. It uses the same `16O` core and `sd` model space as `w.snt`, but has different single-particle energies and two-body matrix elements.

USDA and USDB are companion fits from the same Brown-Richter work. They should not be treated as two names for the same interaction.

Midtboe's dissertation summarizes the Brown-Richter fit as using 608 `sd`-shell states. It describes USDA as a lower-variance fit using 30 linear combinations of the interaction parameters, with an rms deviation of about `170 keV` between calculated and experimental energies.

The local file header says:

```text
USDA sd shell from  sd.sp usda.int
W. A. Richter, S. Mkhize, and B. Alex Brown
Phys. Rev. C 78, 064302 (2008)
```

The 2008 paper discusses observables for USDA and USDB. The Hamiltonians were introduced earlier in Brown and Richter, Phys. Rev. C 74, 034315 (2006).

## Relevant Literature

- B. Alex Brown and W. A. Richter, "New \"USD\" Hamiltonians for the sd shell," Phys. Rev. C 74, 034315 (2006). Origin paper for the USDA and USDB Hamiltonians. DOI: [10.1103/PhysRevC.74.034315](https://doi.org/10.1103/PhysRevC.74.034315)
- W. A. Richter, S. Mkhize, and B. Alex Brown, "sd-shell observables for the USDA and USDB Hamiltonians," Phys. Rev. C 78, 064302 (2008). Literature reference cited by the local KSHELL `usda.snt` header. DOI: [10.1103/PhysRevC.78.064302](https://doi.org/10.1103/PhysRevC.78.064302)
- B. A. Brown and B. H. Wildenthal, "Status of the Nuclear Shell Model," Annu. Rev. Nucl. Part. Sci. 38, 29-66 (1988). Background for the earlier USD/Wildenthal interaction. DOI: [10.1146/annurev.ns.38.120188.000333](https://doi.org/10.1146/annurev.ns.38.120188.000333)
- J. E. Midtboe, "The low-energy enhancement: An experimental and theoretical study of nuclear level densities and gamma-ray strength functions," PhD dissertation, University of Oslo (2019), Sec. 2.8.1.

## Files

- [files/kshell/usda.snt](files/kshell/usda.snt)

NuShellX format (from a NuShellX@MSU `sps` folder):

- [files/nushellx/usda.int](files/nushellx/usda.int): Isospin format, 63 TBMEs, SPE 1.9798/-3.9436/-3.0612. The negative count (-63) tells OXBASH/NuShellX to apply the [18/(16+n)]^0.3 mass scaling. Header cites Brown and Richter (2006) and gives 'depmas=0.30 lincom=30'. This is the copy from the current official NuShellX@MSU distribution; its matrix elements and single-particle energies are identical to older copies, which only lack some header comments.
- [files/nushellx/usdapn.int](files/nushellx/usdapn.int): pn expansion of usda.int (-218 entries, same scaling parameters). pp block identical to usda.int.
- [files/nushellx/sd.sp](files/nushellx/sd.sp) (model space)
- [files/nushellx/sdpn.sp](files/nushellx/sdpn.sp) (model space)

## Citation

B. Alex Brown and W. A. Richter, "New \"USD\" Hamiltonians for the sd shell," Phys. Rev. C 74, 034315 (2006). DOI: [10.1103/PhysRevC.74.034315](https://doi.org/10.1103/PhysRevC.74.034315)
