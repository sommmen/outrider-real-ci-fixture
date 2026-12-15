# Outrider real-CI fixture

This repository is a provisioned copy of the canonical seed in
[sommmen/stallions](https://github.com/sommmen/stallions) at
`scripts/outrider/fixtures/real-ci/`. The seed is the source: changes are made
there and re-provisioned with `scripts/outrider/scripts/New-RealCiFixture.ps1`
(see [INTENT.md](INTENT.md), FIX-SEED). Edits made only in this copy are
overwritten on the next provisioning.

It is the opt-in live GitHub Actions fixture for Outrider. It deliberately
contains one required check, `fixture-ci / required-ci`.

- `fixture-control.txt` set to `pass` makes the check succeed.
- Changing it to `fail` makes the check fail with a deterministic, searchable log
  line: `Intentional real-CI fixture failure.`

`New-RealCiFixture.ps1` copies this seed into a dedicated **private** GitHub
repository, protects its `main` branch with the check, and creates an open PR
whose head intentionally fails. The provisioner does not alter the fixture PR
once it has created it; follow-up live testing owns log download, rerun, head
movement, and final merge-policy observations.

## Files and omissions

The fixture is minimal on purpose. It holds only the seed's four files:
`fixture-control.txt`, `INTENT.md`, `README.md` and `.github/workflows/fixture-ci.yml`.
The seed does not contain a `LICENSE`, an `AGENTS.md`, an `.editorconfig` or other
baseline files, and that omission is deliberate: the repository holds no application
code (FIX-NOCODE). Whether to add a licence is the repository owner's decision and
is not made here.

## Provisioning

The provisioner is `scripts/outrider/scripts/New-RealCiFixture.ps1` in
sommmen/stallions. Re-provisioning creates or reuses the dedicated repository
and reapplies the seed.

GitHub Free does not support branch protection on private repositories. Keep the
default private mode wherever protection is available. An operator who explicitly
accepts a public fixture containing only these non-secret canonical files can pass
`-AllowPublicFixture`; only after GitHub rejects private protection does the
provisioner change that dedicated fixture repository to public and retry. Its JSON
handoff reports `protectionMode: "public-fallback"` so evidence cannot misstate
that the fixture remained private.

Head movement marker: 2026-09-26.