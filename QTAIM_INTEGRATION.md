# Psi4 to QTAIM integration

## Status

This `qtaim` branch starts from official Psi4 `master` at `71005298313a5d0746d0cd2070121b36fe671e80` (2026-12-10).
This note scopes the first exact-state density probe; no Psi4 code or solver calculation has been run for it yet.

## First proof: exact H₂ state in a finite basis

Use H₂ at fixed `R=1.4 bohr`, with H atoms in order at `(0,0,−0.7)` and `(0,0,+0.7)` bohr, `STO-3G`, charge 0,
two electrons, singlet, and C1 symmetry. Run Psi4 DETCI full CI (`fci`), request `S=0`, and enable its OPDM through
the CI properties driver or the corresponding option. Preserve root index 0 (Psi4's root index is
zero-based; its printed state number may be one-based). FCI is exact for this finite orbital basis and provides a
small first correlated-state control. Record the Psi4 source commit, input and basis digests, geometry and atom order,
charge, electron number, spin, irrep, reference, FCI energy, `S²`, root index, and native state-vector/checkpoint
digest. Do not use root number alone as a state label.

Psi4 has a native state-specific density route in its DETCI wavefunction: `CIWavefunction::get_opdm(Iroot, Jroot,
spin, full_space)` returns the selected root's MO-basis alpha, beta, or spin-summed 1-RDM. With `Iroot=Jroot=0` and
`full_space=true`, it includes inactive orbitals. `CIWavefunction::opdm` also supports off-diagonal root pairs for a
later transition-density probe. Psi4's `molden(wfn, ..., density_a=..., density_b=...)` path diagonalizes the
provided root density and writes natural orbitals with fractional occupations; the writer documentation explicitly
shows it with `get_opdm` for CI/FCI roots. Use the spin-resolved matrices for the export and retain their original
values and hashes. The expected total occupation trace is 2 electrons; verify the overlap-metric trace and
orthonormality rather than relying on a formatted Molden occupation sum alone.

## WFX record and density checks

The WFX record must describe this exact FCI root, not the Hartree–Fock reference orbitals. Preserve the complete AO
basis and root natural-orbital coefficients/occupations. The first route is Psi4's root-specific Molden output
converted by the existing Molden2AIM WFX converter; verify that the converter preserves every coefficient and
occupation for this density. Use the `QTAIM-WFX-3.0` producer header and, where supported
by the reader, the state ensemble metadata and state-specific 1-RDM fields. Label the expectation 1-RDM
`CI_UNRELAXED`; do not label a response or relaxed density as the same object. Bind solver-specific root identity,
input, basis and native density digests to the WFX and `qtaim.result.v1` JSON/HDF5 record. Record producer/version,
units, density convention, orbital order, symmetry and any converter version.

Follow section 4.4 of the [QTAIM conventions](https://github.com/ecbrown/QTAIM/blob/qtaim/CONVENTIONS.md).
Use tags and observables supported by the tested reader. The WFX orbitals carry the scalar density and
a digest-bound result record carries richer solver provenance. The
[common integration roadmap](https://github.com/ecbrown/QTAIM/blob/qtaim/QC_INTEGRATION_ROADMAP.md)
also describes the direct C17 link. Pass the same selected state to the direct call and check both routes
against the native density probes.

Before critical-point search or basin integration, compare two independent point-density evaluations on identical
Cartesian grid points:

1. Evaluate the density from the Psi4 full-space root 1-RDM transformed to the AO basis and the native Psi4 AO
   basis functions.
2. Load the exported WFX through the C17 QTAIM library and evaluate it with `qtaim_eval_density_batch`.

Require occupation and AO overlap-metric trace equal to 2 within `1e-8` electron. On the full and near-nuclear grids,
record each raw density, maximum absolute error, and maximum relative error using
`|Δρ| / max(|ρ_native|, 1e-5)`. Use the existing control gate of `max |Δρ| ≤ 1e-3 e/bohr³` and maximum floored
relative error `≤ 1e-5`; investigate basis ordering, normalization, spin sum, coefficient precision, and units if it
fails. Do not tune the tolerance after seeing the Psi4 result. Only after this gate passes should the C17 library
search critical points and integrate basins; retain unforced electron-closure residuals and the full sampled search
report.

### Native-grid implementation check

Psi4 `OEProp` and its CI property driver already accept per-root MO density matrices, and the Molden helper accepts
the same CI root OPDM. The existing `CubeProperties` constructor, however, reads `Wavefunction::Da/Db`; the inspected
source does not expose an obvious Python route to inject a selected CI root OPDM into that grid writer. For the first
native grid, use an explicit Psi4 AO-density evaluation from the selected MO 1-RDM and AO basis values, or add a small
Psi4-native grid entry point that accepts the chosen AO density matrix. Verify its `D`/`S` convention against the
analytic trace and an independently contracted density before calling the WFX/AIM path qualified.

No runnable native Psi4 installation was found in this environment: there is no `psi4` executable, and importing the
checkout's Python package fails because the compiled `psi4.core` extension is absent. No build or solver job was
started. Consequently this note contains acceptance tests and source-level API evidence, not computed Psi4 probe
values or a qualified exporter result.

## Psi4 source references

- `psi4/src/psi4/detci/ciwave.h` and `ciwave.cc`: root-resolved `get_opdm` API and full-space inactive-orbital
  handling.
- `psi4/src/psi4/detci/opdm.cc`: diagonal and transition CI 1-RDM construction.
- `psi4/driver/p4util/writer.py` and `psi4/driver/driver.py`: Molden natural-orbital writer and root-specific
  `get_opdm` example.
- `psi4/driver/procrouting/proc.py`: CI properties install each root OPDM in `OEProp` before evaluating root
  properties.
- `psi4/src/psi4/libcubeprop/cubeprop.cc`: current density-grid constructor reads the wavefunction's stored
  alpha/beta densities.
