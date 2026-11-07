# How It Works

> **Which state this page describes.** Mainly published v0.2.1. Where experimental master differs, the text says "experimental master". Nothing on master is a released product. For more detail, read the trust specification, [docs/TRUST_SPEC.md](https://github.com/BAder82t/regaudit-fhe/blob/v0.2.1/docs/TRUST_SPEC.md) (published) or the [master copy](https://github.com/BAder82t/regaudit-fhe/blob/155687aaee9edc490d34f3baaf42ad8161f984db/docs/TRUST_SPEC.md). Some of its sections describe target designs that are not implemented, so check a rule against the README of the same version.

This page explains the moving parts in plain language. Each section ends with the limits of that part.

## 1. Signing

An issuer runs one of the six calculations and wraps the result in a JSON file called an envelope, or report. The report holds the result, the name of the calculation, the backend and parameter set the issuer declares, commitments to the inputs, an issuer name and a key id. The report carries a SHA-256 hash and an Ed25519 signature over its contents.

There are two report formats:

- `report.v1` is the older format. Its key id and public key sit outside the signed bytes, so it cannot bind its issuer key, deployment or run identity.
- `report.v2` signs more of the report's identity: the issuer, key id and fingerprint, deployment, a unique run id and the intended audience. There is no default signer. You must name the key.

The command `regaudit-fhe audit` with `--signing-key` produces `report.v2`. Without it, the command signs `report.v1` with a throw-away key. See [REPORT_FORMAT.md](https://github.com/BAder82t/regaudit-fhe/blob/155687aaee9edc490d34f3baaf42ad8161f984db/docs/REPORT_FORMAT.md) for the fields (master copy, the file is not in the v0.2.1 tag; it includes text about unreleased code).

**Limits**

- A report carries the public key that checks its own signature. Anyone can make a report whose signature is consistent. A consistent signature shows that the contents were not changed after signing. It does not show who signed.
- Backend and parameter values in a report are statements by the signer. See [Supported Backends](Supported-Backends).
- The key file made by `regaudit-fhe keygen` is an unencrypted PEM. Whoever can read it can sign as the issuer.

## 2. Verification

A verifier checks a report against its own trust store. The verifier gives exactly one of three answers:

| Answer | In plain words |
|---|---|
| `TRUSTED` | An approved key signed it, it has not been altered, and every rule the verifier set was met. |
| `SELF_SIGNED_ONLY` | It has not been altered, but there was no list of approved keys, so nothing shows who signed it. |
| `INVALID` | It was altered, or the key is unknown, revoked or out of scope, or it is too old, replayed, or breaks a rule. |

Decide on `result.accepted` in the library, or on exit code `0` of `regaudit-fhe verify`. Do not decide on the older `valid` field or on `integrity_valid`.

**Limits.** A `TRUSTED` verdict answers two questions: is the report intact, and is the signer a key in my trust store. It does not say the calculation was correct, that anything is compliant, or that an encrypted computation ran. See [Security and Trust](Security-and-Trust).

## 3. Trust stores

A trust store is a local JSON file on the verifier's machine. It lists the keys the verifier approves. In the `entries` form, each key records its issuer, its status, and optionally the deployments and calculations it may be used for.

You create and extend a store with `regaudit-fhe trust add`. The command checks the fingerprint you pass against the public key file. Nothing is ever enrolled from a report.

**Limits**

- A trust store is a local file. Published v0.2.1 does not check who owns it or who can write to it. See [Security and Trust](Security-and-Trust).
- The older flat format (`keys`, or a bare `{key_id: PEM}` mapping) does not bind a key to an issuer. With such a store, `TRUSTED` covers the key and not the issuer name. With such a store a valid signature from an enrolled key can give `TRUSTED` even when the report names a different issuer. See the [issuer attribution advisory](https://github.com/BAder82t/regaudit-fhe/blob/155687aaee9edc490d34f3baaf42ad8161f984db/docs/advisories/issuer-attribution-0.2.1.md). Use the `entries` form.
- There is no revocation service. Removing trust means editing or replacing the local file. In published v0.2.1 there are no retire or revoke commands.
- A retired or compromised key is refused for historical reports by default, because this release cannot authenticate a trust history.
- Experimental master adds `trust retire` and `trust revoke`, which edit a local, unauthenticated file. They are not issuer-authorised revocation. See the [changelog](https://github.com/BAder82t/regaudit-fhe/blob/155687aaee9edc490d34f3baaf42ad8161f984db/CHANGELOG.md).

## 4. Profiles

A profile makes the verifier stricter. There are three: `development`, `confidential` and `high-assurance`. Select one with `--profile`.

On the command line, `confidential` and `high-assurance` both need `--max-age-seconds` and the replay options (`--replay-db` with `--replay-mode check` or `record`). `high-assurance` also needs `--verifier-id`, and refuses a report that names no audience. Without a required option the command exits `2`. Published v0.2.1 accepts `confidential` without `--verifier-id`. Under `confidential`, a report that names an audience is then refused, and a report that names none is not. `report.v1` is refused in those two profiles because it has no signed run id. `--allow-self-signed` is allowed only in `development`.

Experimental master adds a `secure-v1` profile and stricter checks on the files a profile loads. See [Security and Trust](Security-and-Trust).

**Limits.** The `--strict` option is kept for compatibility and does not select a profile. Use `--profile`.

## 5. Replay protection

Replay protection tries to notice when the same report is presented twice. It works through a local record, a SQLite file or an in-memory cache, that the verifier keeps.

The result reports what happened in a field called `consumption`: `NOT_CHECKED`, `CHECKED_NOT_CONSUMED` or `RECORDED_LOCAL`. `RECORDED_LOCAL` means the report was recorded in this verifier's own store. `replay_durable` says whether that record survives a restart.

**Limits**

- It is local to one store. It is not global single-use protection and not an exactly-once guarantee. It does not show that an authorised operation completed.
- Raising `max_age` or `clock_skew` against an existing replay store can let a previously accepted report be accepted again in published v0.2.1. Keep these settings fixed for each store. See the [replay limitations advisory](https://github.com/BAder82t/regaudit-fhe/blob/155687aaee9edc490d34f3baaf42ad8161f984db/docs/advisories/replay-limitations-0.2.1.md).
- Published v0.2.1 does not check who owns or can write the replay file. See the [replay file permissions advisory](https://github.com/BAder82t/regaudit-fhe/blob/155687aaee9edc490d34f3baaf42ad8161f984db/docs/advisories/replay-file-permissions-0.2.1.md).
- Where persistence is unavailable under `development`, a verifier may still accept a report while reporting `REPLAY_STATE_UNAVAILABLE`. That is not enforced replay protection.

## 6. The verdict and reason codes

The verdict JSON holds `trust_status`, `accepted`, and fields that explain it. The ones you will use most:

| Field | Meaning |
|---|---|
| `accepted` | The final decision. True only when `trust_status` is `TRUSTED`. |
| `integrity_valid` | The hash and signature are consistent, checked against your registered key. |
| `issuer_trusted` | The key is registered, in scope and not revoked, and, with an `entries` store, the signed issuer name is the one your store states for it. A legacy store states no issuer, so there it covers the key only. |
| `key_status` | `active`, `retired`, `compromised`, `revoked`, `unknown` or `none`. |
| `blocking_reasons` | The codes that caused a refusal. |
| `reasons` | Everything noted, including informational labels. |
| `consumption`, `replay_scope`, `replay_durable` | What the local replay check did. |

Reason codes are stable names. Some you may meet:

| Code | In plain words |
|---|---|
| `HASH_MISMATCH` | The signed contents no longer match the hash in the report. The report changed after signing. |
| `SIGNATURE_INVALID` | The signature does not check out against the key registered for that key id. The report changed, or a different key signed it. |
| `ISSUER_UNKNOWN` | The report's key id is not in the trust store |
| `REPORT_TOO_OLD` | The report is older than the maximum age in force |
| `REPLAY_DETECTED` | This report's run id is already in this verifier's local replay record |
| `REPLAY_STATE_UNAVAILABLE` | The replay record could not be used. Under `development` this is a note and does not refuse the report. |

These plain words are a summary written for this page. [docs/TRUST_SPEC.md section 8.3](https://github.com/BAder82t/regaudit-fhe/blob/v0.2.1/docs/TRUST_SPEC.md) gives the full list of codes. It names every code and explains only some of them. Codes are stable. New codes may be added, and existing codes do not change meaning.

**Limits**

- The verdict JSON repeats identifiers taken from the report, such as `issuer` and `key_id`, even for a refused report. The report's producer chose them. Treat them as untrusted text.
- Timestamps in a report are the signer's statement unless you pin a timestamp verifier. No timestamp authority is bundled or trusted by default.

## Where to read more

- [Signing and verifying reports](https://github.com/BAder82t/regaudit-fhe/blob/155687aaee9edc490d34f3baaf42ad8161f984db/docs/SIGN_AND_VERIFY.md) (master copy; it includes text for the unreleased code)
- [Report format and JSON schemas](https://github.com/BAder82t/regaudit-fhe/blob/155687aaee9edc490d34f3baaf42ad8161f984db/docs/REPORT_FORMAT.md) (master copy; it includes text for the unreleased code)
- [Primitives, depth and benchmarks](https://github.com/BAder82t/regaudit-fhe/blob/155687aaee9edc490d34f3baaf42ad8161f984db/docs/PRIMITIVES.md) (master copy; it includes text for the unreleased code)
- [Threat model](https://github.com/BAder82t/regaudit-fhe/blob/v0.2.1/docs/THREAT_MODEL.md)
