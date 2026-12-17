# usdb

`usdb` is one of the Brown-Richter updated USD Hamiltonians for the `sd` shell. The file uses a `Z=8, N=8` core, so nuclei are represented with proton and neutron particles above a `16O` inert core.

USDB uses the same model space as USDA and the older Wildenthal/USD interaction, but with its own refitted single-particle energies and two-body matrix elements.

## Orbital Space

```text
USDB orbital space (KSHELL file convention)
Core: Z=8, N=8

            proton orbitals                           neutron orbitals
    major  orbital             SPE             major  orbital             SPE
          active model space                         active model space

  sd   0d3/2   [ 4]    2.112 MeV           sd   0d3/2   [ 4]    2.112 MeV
  sd   1s1/2   [ 2]   -3.208 MeV           sd   1s1/2   [ 2]   -3.208 MeV
  sd   0d5/2   [ 6]   -3.926 MeV           sd   0d5/2   [ 6]   -3.926 MeV

  ------------------------- closed-shell boundary -------------------------

  p    0p1/2   [ 2]  inert core            p    0p1/2   [ 2]  inert core
  p    0p3/2   [ 4]  inert core            p    0p3/2   [ 4]  inert core
  s    0s1/2   [ 2]  inert core            s    0s1/2   [ 2]  inert core
```

## Provenance

The KSHELL file `usdb.snt` has the USDB single-particle energies and matrix elements. Its first comment line has been corrected in this repository (see Notes), so the file is no longer byte-identical to the `usdb.snt` shipped with KSHELL. The USDA/USDB Hamiltonians were introduced in Brown and Richter, Phys. Rev. C 74, 034315 (2006), and the local header cites Richter, Mkhize, and Brown, Phys. Rev. C 78, 064302 (2008).

## Notes

USDB is a later Brown-Richter refit of the USD-family `sd`-shell Hamiltonian. It uses the same `16O` core and `sd` model space as `w.snt` and `usda.snt`, but has different single-particle energies and two-body matrix elements.

USDA and USDB are companion fits from the same Brown-Richter work. They should not be treated as two names for the same interaction.

Midtboe's dissertation summarizes the Brown-Richter fit as using 608 `sd`-shell states. It describes USDB as the higher-parameter fit using 56 linear combinations of the interaction parameters, with an rms deviation of about `130 keV` between calculated and experimental energies. The dissertation notes this as a different bias-variance tradeoff compared with USDA.

The `usdb.snt` shipped with KSHELL carries a stale first comment line copied from USDA:

```text
! USDA sd shell from  sd.sp usda.int
```

In this repository that line has been corrected to:

```text
! USDB sd shell from  sd.sp usdb.int
```

Only this comment line was changed, so the file differs from the KSHELL copy in that one line and has a different checksum; all numerical content is untouched. The content is USDB: for example the `0d3/2` SPE is `2.1117 MeV`, compared with `1.9798 MeV` in `usda.snt`, and the single-particle energies and T=1 two-body matrix elements agree with the NuShellX file `usdb.int`.

The local file header cites:

```text
W. A. Richter, S. Mkhize, and B. Alex Brown
Phys. Rev. C 78, 064302 (2008)
```

The 2008 paper discusses observables for USDA and USDB. The Hamiltonians were introduced earlier in Brown and Richter, Phys. Rev. C 74, 034315 (2006).

## Relevant Literature

- B. Alex Brown and W. A. Richter, "New \"USD\" Hamiltonians for the sd shell," Phys. Rev. C 74, 034315 (2006). Origin paper for the USDA and USDB Hamiltonians. DOI: [10.1103/PhysRevC.74.034315](https://doi.org/10.1103/PhysRevC.74.034315)
- W. A. Richter, S. Mkhize, and B. Alex Brown, "sd-shell observables for the USDA and USDB Hamiltonians," Phys. Rev. C 78, 064302 (2008). Literature reference cited by the local KSHELL `usdb.snt` header. DOI: [10.1103/PhysRevC.78.064302](https://doi.org/10.1103/PhysRevC.78.064302)
- B. A. Brown and B. H. Wildenthal, "Status of the Nuclear Shell Model," Annu. Rev. Nucl. Part. Sci. 38, 29-66 (1988). Background for the earlier USD/Wildenthal interaction. DOI: [10.1146/annurev.ns.38.120188.000333](https://doi.org/10.1146/annurev.ns.38.120188.000333)
- J. E. Midtboe, "The low-energy enhancement: An experimental and theoretical study of nuclear level densities and gamma-ray strength functions," PhD dissertation, University of Oslo (2019), Sec. 2.8.1.

## Files

- [files/kshell/usdb.snt](files/kshell/usdb.snt)

NuShellX format (from a NuShellX@MSU `sps` folder):

- [files/nushellx/usdb.int](files/nushellx/usdb.int): Isospin format, 63 TBMEs, SPE 2.1117/-3.9257/-3.2079. The negative count (-63) tells OXBASH/NuShellX to apply the [18/(16+n)]^0.3 mass scaling. Header cites Brown and Richter (2006) and gives 'depmas=0.30 lincom=56', rms = 0.1306. This is the copy from the current official NuShellX@MSU distribution; its matrix elements and single-particle energies are identical to older copies, which only lack some header comments.
- [files/nushellx/usdbpn.int](files/nushellx/usdbpn.int): pn expansion of usdb.int (-218 entries, same scaling parameters). pp block identical to usdb.int.
- [files/nushellx/sd.sp](files/nushellx/sd.sp) (model space)
- [files/nushellx/sdpn.sp](files/nushellx/sdpn.sp) (model space)

## Citation

B. Alex Brown and W. A. Richter, "New \"USD\" Hamiltonians for the sd shell," Phys. Rev. C 74, 034315 (2006). DOI: [10.1103/PhysRevC.74.034315](https://doi.org/10.1103/PhysRevC.74.034315)
