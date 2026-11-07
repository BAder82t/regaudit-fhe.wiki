# regaudit-fhe

> **Which state this page describes.** This page covers both states and keeps them apart.
> **Published v0.2.1** is what you install from PyPI (git tag `v0.2.1`).
> **Experimental master** holds newer security changes, merged into master on 2026-11-05, and the Evidence Verification Portal, merged on 2026-11-07. Neither is released. Nothing on master is a released product.
> Where a statement is true of only one state, the text says which.
> Links to repository files point at commit 155687a (the snapshot these pages were checked against), so they do not change meaning when master moves. Links for the published version point at the v0.2.1 tag.

## What it does

regaudit-fhe runs six calculations on an AI system: fairness, provenance, concordance, calibration, drift and disagreement. It then puts each result into a signed report. A second party can check that report against a list of signing keys it has approved.

The calculations run on plaintext by default. An optional backend can run them on CKKS encrypted data. In its current form the same process holds the key and sees both the inputs and the result, so it is not yet a setup where the data holder and the evaluator are different parties.

The verification step gives one of three answers: `TRUSTED`, `SELF_SIGNED_ONLY` or `INVALID`. `TRUSTED` means a key in the verifier's own trust store signed the report, nothing was changed, and every rule the verifier set was met. It does not mean the calculation was correct, and it does not show that any encrypted computation took place. See [Security and Trust](Security-and-Trust).

regaudit-fhe checks signatures and trust rules. It does not make anything compliant. A report is technical evidence that a person or organisation may use inside their own compliance work.

## Who it is for

- **Issuers**: a company that wants to give a regulator or customer signed evidence about its model without handing over raw data.
- **Verifiers**: the regulator, customer or reviewer who checks that evidence against keys they approved.
- **Developers**: people who integrate the library, the command line or the HTTP server into a pipeline.

## How the parts fit together

```mermaid
flowchart LR
    A[Issuer runs a calculation] --> B[Issuer signs a report with a private key]
    B --> C[Report file, JSON]
    C --> D[Verifier checks the signature and the rules]
    T[(Verifier's own trust store of approved keys)] --> D
    R[(Optional local replay record)] --> D
    D --> E{Verdict}
    E --> F[TRUSTED]
    E --> G[SELF_SIGNED_ONLY]
    E --> H[INVALID, with reason codes]
```

The trust store is a local file that belongs to the verifier. A report cannot add itself to it.

On experimental master, the Evidence Verification Portal sits on the verifier side. It is a local web page that calls the published 0.2.1 verifier and shows the result. See [The Portal](Evidence-Verification-Portal).

## The two states

| | Published v0.2.1 | Experimental master |
|---|---|---|
| Where it comes from | PyPI, tag `v0.2.1` | The `master` branch of the repository |
| Released | Yes | No. Nothing on master is a released product |
| Security changes after 0.2.1 | Not included | Included, not independently security-qualified |
| Evidence Verification Portal | Not included | Included |

Published v0.2.1 has known limitations, listed in [Security and Trust](Security-and-Trust) and in the advisories linked there.

## About the project

regaudit-fhe is AI-assisted engineering work. Its releases rely on AI-assisted testing and review. It has had no independent external security audit.

It is maintained by VaultBytes Innovations Ltd and is dual-licensed: AGPL-3.0-or-later, or the VaultBytes Commercial License. Contributions are not accepted. Details are in the [README](https://github.com/BAder82t/regaudit-fhe/blob/155687aaee9edc490d34f3baaf42ad8161f984db/README.md).

## Pages in this wiki

**For users**

- [Getting Started](Getting-Started): install the published package, make a key, sign and verify a first report.
- [The Portal](Evidence-Verification-Portal): the local upload, verify and export page (experimental master only).

**For developers**

- [How It Works](How-It-Works): signing, verification, trust stores, profiles, replay checks, verdicts and reason codes.
- [Supported Backends](Supported-Backends): plaintext, TenSEAL (CKKS) and OpenFHE, with their limits.

**Security and trust**

- [Security and Trust](Security-and-Trust): what `TRUSTED` does and does not mean, known limitations, advisories, threat model.

## Authoritative documents in the repository

This wiki summarises. When a detail matters, read the repository file.

| Document | For |
|---|---|
| [README (published v0.2.1)](https://github.com/BAder82t/regaudit-fhe/blob/v0.2.1/README.md) | What PyPI users see |
| [README (master)](https://github.com/BAder82t/regaudit-fhe/blob/155687aaee9edc490d34f3baaf42ad8161f984db/README.md) | The current short overview |
| [SECURITY.md](https://github.com/BAder82t/regaudit-fhe/blob/155687aaee9edc490d34f3baaf42ad8161f984db/SECURITY.md) | Supported versions, known limitations, how to report a vulnerability |
| [COMPLIANCE.md](https://github.com/BAder82t/regaudit-fhe/blob/155687aaee9edc490d34f3baaf42ad8161f984db/COMPLIANCE.md) | What each calculation does not prove, by regulation |
| [docs/STATUS.md](https://github.com/BAder82t/regaudit-fhe/blob/155687aaee9edc490d34f3baaf42ad8161f984db/docs/STATUS.md) | What is checked, what is not provided |
| [docs/THREAT_MODEL.md](https://github.com/BAder82t/regaudit-fhe/blob/155687aaee9edc490d34f3baaf42ad8161f984db/docs/THREAT_MODEL.md) | Roles, leakage and out-of-scope attacks |
| [docs/TRUST_SPEC.md](https://github.com/BAder82t/regaudit-fhe/blob/155687aaee9edc490d34f3baaf42ad8161f984db/docs/TRUST_SPEC.md) | The trust specification. Some parts describe designs that are not implemented |
| [CHANGELOG.md](https://github.com/BAder82t/regaudit-fhe/blob/155687aaee9edc490d34f3baaf42ad8161f984db/CHANGELOG.md) | Changes, including the unreleased ones |
| [portal/README.md](https://github.com/BAder82t/regaudit-fhe/blob/155687aaee9edc490d34f3baaf42ad8161f984db/portal/README.md) | The portal guide (master only) |
