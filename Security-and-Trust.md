# Security and Trust

> **Which state this page describes.** Both, kept apart. Sections marked **Published v0.2.1** describe what you get from PyPI. Sections marked **Experimental master** describe unreleased changes. The security changes were merged into master on 2026-11-05 and the portal on 2026-11-07. Nothing on master is a released product, and those changes are not independently security-qualified. Never assume the published package has a protection because master has it.
>
> This page summarises. For anything that decides a security question, read the linked repository file.

## What `TRUSTED` means

**Applies to published v0.2.1 and to master.**

`TRUSTED` says only this: a key in the verifier's own trust store signed the report, within that key's registered scope, the report has not been altered, and every rule the verifier set was met.

With a legacy trust store (`keys` or a bare `{key_id: PEM}` mapping), this covers the key and not the issuer name in the report. See the issuer attribution row below.

The documents list five questions. A `TRUSTED` verdict answers the first two.

1. Is the report intact? Yes, the Ed25519 signature and the content hash match.
2. Is the signer someone I trust? Yes, the key is enrolled in your own trust store. Trust stores are local files.
3. Does the signed provenance agree with itself? This is a consistency check. The documents call it a bug detector, not a defence against an adversarial signer.
4. Did the computation really run under FHE? Not provided. `backend` is what the signer asserted.
5. Does `parameter_set.security_bits` state a security level that was reached? Not provided. The number is a declaration that nothing measures and `verify` never reads.

The numbering follows the master copy of [SIGN_AND_VERIFY.md](https://github.com/BAder82t/regaudit-fhe/blob/155687aaee9edc490d34f3baaf42ad8161f984db/docs/SIGN_AND_VERIFY.md). The published README lists the first four.

## What `TRUSTED` does not prove

- That the calculation was correct. A signature authorises the bytes. It does not vouch for the computation.
- That any FHE (encrypted) computation was executed. Signature verification does not verify that.
- That the signing key was enrolled by an authenticated administrator. The trust store is a local file.
- That a key has not been withdrawn since the trust list was made. There is no revocation service.
- That the report was not used before, beyond what one local replay record knows.
- That anything is compliant with a regulation. regaudit-fhe produces technical evidence. It is not a regulator approval, and nothing about it is production assurance. See [COMPLIANCE.md](https://github.com/BAder82t/regaudit-fhe/blob/155687aaee9edc490d34f3baaf42ad8161f984db/COMPLIANCE.md).
- Anything about who signed a `SELF_SIGNED_ONLY` report. Anyone can make one.

## Published v0.2.1: known limitations

**Published v0.2.1.** Four limitations have their own advisory. They are linked from [SECURITY.md](https://github.com/BAder82t/regaudit-fhe/blob/155687aaee9edc490d34f3baaf42ad8161f984db/SECURITY.md).

| Limitation | Summary | Advisory |
|---|---|---|
| Issuer attribution | With a legacy trust store (`keys` or a bare `{key_id: PEM}` mapping), a valid signature from an enrolled key can be accepted even if the report names a different issuer. Use the issuer-bound `entries` format. A related case needs Python code that builds the report object itself. | [issuer-attribution-0.2.1.md](https://github.com/BAder82t/regaudit-fhe/blob/155687aaee9edc490d34f3baaf42ad8161f984db/docs/advisories/issuer-attribution-0.2.1.md) |
| Replay protection | Raising `max_age` or `clock_skew` against an existing replay store can let an accepted report be accepted again. Replay detection is limited to the configured store. | [replay-limitations-0.2.1.md](https://github.com/BAder82t/regaudit-fhe/blob/155687aaee9edc490d34f3baaf42ad8161f984db/docs/advisories/replay-limitations-0.2.1.md) |
| Trust store permissions | Loading a trust store from a file does not check who owns it or who can write to it. Another local account that can write the file or a directory above it could add its own key. | [trust-store-permissions-0.2.1.md](https://github.com/BAder82t/regaudit-fhe/blob/155687aaee9edc490d34f3baaf42ad8161f984db/docs/advisories/trust-store-permissions-0.2.1.md) |
| Replay file permissions | The replay file has the same gap. Someone who can write it could make a report already refused as a replay acceptable again, while it is still within its maximum age. | [replay-file-permissions-0.2.1.md](https://github.com/BAder82t/regaudit-fhe/blob/155687aaee9edc490d34f3baaf42ad8161f984db/docs/advisories/replay-file-permissions-0.2.1.md) |

The advisories say these do not let anyone forge a signature made with a key already in the store. The conditions differ. The issuer attribution case needs only a legacy trust store and the holder of any enrolled key. Its related case needs Python code that builds the report object. The replay setting case needs only a raised `max_age` or `clock_skew` on an existing replay store. The two permission cases need write access to the file or a directory above it. Read each advisory for the mitigation. SECURITY.md says the two storage permission issues have mitigations in their advisories. As of 7 November 2026, no additional v0.2.x patch release is currently scheduled. The latest published version is v0.2.1. Experimental fixes on master are not included in the published package.

The advisories are stored on master. They are not in the `v0.2.1` tag.

### The approved limitation text

This is copied exactly from [portal/SECURITY.md](https://github.com/BAder82t/regaudit-fhe/blob/155687aaee9edc490d34f3baaf42ad8161f984db/portal/SECURITY.md):

> Published regaudit-fhe v0.2.1 does not enforce the strict filesystem ownership and writable-permission protections for local trust-store and replay-state files introduced in the experimental code.
>
> Users with sufficient filesystem access may be able to modify those files. A valid report signature does not prove that the signing key was enrolled by an authenticated administrator.
>
> These protections are not included in the published v0.2.1 package. Do not rely on that version for security guarantees requiring them.

### Other published v0.2.1 limits

- The CLI private key is an unencrypted PEM.
- The HTTP server is not a privacy boundary by itself. Production use needs the CKKS secret key held off-host, TLS ended at the ingress, and the other controls in [docs/DEPLOYMENT.md](https://github.com/BAder82t/regaudit-fhe/blob/v0.2.1/docs/DEPLOYMENT.md).
- `backend` and `security_bits` are signer statements. In every published version from 0.0.2 to 0.2.1 the default path signs `backend: "plaintext"` with `security_bits: 128` for a run that performed no encryption.
- The 0.2.1 changelog lists these as not qualified: Python 3.15, native Windows, the `[fhe]` Docker image and the OpenFHE backend.
- The wording of the published THREAT_MODEL.md, SECURITY.md and COMPLIANCE.md implied a verified 128-bit level. The master changelog says that wording was corrected on master. Do not read a verified level into the published text.

## Experimental master: what changed

**Experimental master.** The changelog describes these in its unreleased 0.3.0 section. Its own statement is: "Published v0.2.1 has none of these changes, including the storage refusals below, so do not assume it is protected." It also says the experimental code is not independently security-qualified, that v0.3.0 is unreleased and subject to security acceptance, and that release scope is undecided.

In summary, and subject to that changelog:

- Under the strict profiles (`confidential`, `high-assurance` and `secure-v1`), the trust store file and the replay file are refused if another account owns them (root may own the trust store) or can write them, directly or through a directory above, and symbolic links are refused. New replay files are created with mode 0600 in all profiles.
- `trust add`, `trust retire` and `trust revoke` refuse a store file that another account could have changed, in all profiles.
- `confidential` and `high-assurance` refuse a trust store that states no issuer.
- A replay file written by a published version is refused until it is migrated.
- A replay store keeps a floor for `max_age`, so raising the setting no longer lets an old report back in.
- A `secure-v1` profile is added.
- `CKKSParams` refuses the 192 and 256 levels, and signed parameter sets are read from what the backend built. The repository records no qualification run of the OpenFHE part against a real OpenFHE installation.
- Local `trust retire` and `trust revoke` commands edit an unauthenticated local file. They are not issuer-authorised revocation.
- Experimental signed revocation data is added, off by default. Its revocation-aware `high-assurance` mode is unavailable and refuses, and the local file store it can use is not independent.

These protections do not cover the same account, an administrator or a restored backup. Read [CHANGELOG.md](https://github.com/BAder82t/regaudit-fhe/blob/155687aaee9edc490d34f3baaf42ad8161f984db/CHANGELOG.md) and [docs/MIGRATION_0.3.md](https://github.com/BAder82t/regaudit-fhe/blob/155687aaee9edc490d34f3baaf42ad8161f984db/docs/MIGRATION_0.3.md) for the exact list.

The Evidence Verification Portal is also experimental master only. It uses the published 0.2.1 engine, so it does not gain these protections. It shows the published limitation on every page. See [The Portal](Evidence-Verification-Portal).

## Threat model summary

**Summary of the master [SECURITY.md](https://github.com/BAder82t/regaudit-fhe/blob/155687aaee9edc490d34f3baaf42ad8161f984db/SECURITY.md) and [docs/THREAT_MODEL.md](https://github.com/BAder82t/regaudit-fhe/blob/155687aaee9edc490d34f3baaf42ad8161f984db/docs/THREAT_MODEL.md). The wording about the security level was corrected on master, so the published copies read differently on that point.**

- The model is a standard CKKS threat model. The party that runs the calculations is honest but curious. Encrypted inputs are never decrypted server-side. In the current encrypted path one process holds the key, so this separation is not provided yet.
- Some values are public to the verifier by design: the regulation citations, the report schema, and a set of group-size scalars listed for each calculation.
- The parameter checks target 128-bit security by comparing the chain with a table of limits. This is not an IND-CPA claim for a deployment.
- Out of scope, per the threat model: side channels on the host, a malicious data subject who sends crafted inputs, an operator who controls the signing key entirely, a malicious auditor who leaks decrypted results, long-term cryptanalytic advances, and a SHA-256 collision.
- A signed report binds the parameters used. A report with different parameters fails a pinned parameter list, if the verifier set one.
- Verifier-side trust relies on local files. Anyone who can change the trust store or replay file under the verifier's own account is outside what the project protects against.

## Reporting a problem

Follow [SECURITY.md](https://github.com/BAder82t/regaudit-fhe/blob/155687aaee9edc490d34f3baaf42ad8161f984db/SECURITY.md). It gives the contact address, what to include, and the stated response times. The project has had no independent external security audit.
