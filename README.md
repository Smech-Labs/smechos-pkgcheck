# smechos-pkgcheck

> **Status: DRAFT.** This repository is a placeholder. Nothing here runs yet. It stays a draft until
> SmechOS Rolling's package pipeline grows past the first recipes.

`smechos-pkgcheck` will be the CI job that automatically tests every package submission to SmechOS Rolling
(a merge request or patch to a recipe repository) before it can enter `rolling-testing`.

## Planned checks (per submission)

1. The spec parses and `rpmlint` passes.
2. Branding scan (`tools/scan-branding.py` and its allowlist).
3. `PROVENANCE` and `FEDORA-COMMIT` are present and consistent.
4. The release is `.smech1` and the NVR sorts above Fedora's.
5. Every removed package or subpackage has an `Obsoletes:`.
6. Test build (mock first, Koji scratch build later), then `rpm -qp` checks: names, provides and sonames
   unchanged against Fedora's build.
7. License and copyright, as strict as for Debian packages: `License:` is a valid SPDX expression that matches the
   sources (`licensecheck` over the unpacked sources, compared with the tag), license texts ship with `%license`,
   upstream and Fedora copyright notices are kept, `rpmlint` is clean or each warning is justified; plus `%files` sanity.
8. Commit trailer rules (`Assisted-by`, `Signed-off-by`).

Results go to the per-NVR status tracker. A submission cannot enter `rolling-testing` without a pass.

## Out of scope

- Cohort-level checks (closure, reverse-dependency drift, boot, migration): those belong to the promotion gate.
- Signing: pkgcheck holds no keys. Signing happens on the server after the gate.

## Design

See the "Per-package promotion, cohorts and the trust boundary" section of the SmechOS Rolling design document.

## License

MIT, see `LICENSE`. Contributions need a sign-off, see `DCO.md`.
