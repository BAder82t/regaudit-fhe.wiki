# Evidence Verification Portal

> **Which state this page describes.** Experimental master only. The Evidence Verification Portal was merged into master on 2026-11-07. It is not released, it is not in the PyPI package, and nothing on master is a released product. The portal calls the published v0.2.1 verifier, so its verdicts are the published verifier's verdicts. It does not add the experimental protections to that verifier.

The Evidence Verification Portal is a local browser page for checking a signed regaudit-fhe report. A person who has never used the command line can choose a report file, verify it and save the result. This page is experimental master only, and the portal is a first local version.

It has no cryptography of its own. It calls the published `regaudit-fhe` 0.2.1 verifier and shows what that verifier returns. It checks a signature and the trust rules an administrator set. It is not a regulatory certification and not proof of encrypted computation.

The authoritative guide is [portal/README.md](https://github.com/BAder82t/regaudit-fhe/blob/155687aaee9edc490d34f3baaf42ad8161f984db/portal/README.md). The safety notes are in [portal/SECURITY.md](https://github.com/BAder82t/regaudit-fhe/blob/155687aaee9edc490d34f3baaf42ad8161f984db/portal/SECURITY.md).

## Two notices on every result

The portal shows two notices on every result, whatever the verdict. Both are saved in every exported result.

1. "Signature verification does not verify that any FHE (encrypted) computation was executed."
2. A short warning about the published v0.2.1 limitation below, with a link to the full text. The full text is served by the portal itself and works offline.

## The published v0.2.1 limitation

This is the approved text, copied from [portal/SECURITY.md](https://github.com/BAder82t/regaudit-fhe/blob/155687aaee9edc490d34f3baaf42ad8161f984db/portal/SECURITY.md):

> Published regaudit-fhe v0.2.1 does not enforce the strict filesystem ownership and writable-permission protections for local trust-store and replay-state files introduced in the experimental code.
>
> Users with sufficient filesystem access may be able to modify those files. A valid report signature does not prove that the signing key was enrolled by an authenticated administrator.
>
> These protections are not included in the published v0.2.1 package. Do not rely on that version for security guarantees requiring them.

The portal makes its own basic start-up check of the file ownership and permission bits of its configuration, trust store and replay file. According to its guide, that check is not the protection described above, and it does not make the published engine enforce anything.

## Walkthrough: upload, verify, export

Requirements from the guide: a Mac or a Linux computer (Windows is not supported), Python 3.10 or newer, and a terminal. You also need the `portal` folder from a checkout or download of the repository. The portal is a separate small app and is not part of the PyPI package.

The guide's five-minute route uses only synthetic keys and reports. These steps are copied from it. They need an internet connection for the install. Run them from the `portal` folder.

1. Create a private Python environment: `python3 -m venv .venv`. If this fails with a message about `ensurepip` or `python3-venv`, install the system's `python3-venv` package first (on Debian and Ubuntu: `sudo apt install python3-venv`), then run this step again.
2. Install the portal. This also installs the published `regaudit-fhe` 0.2.1: `.venv/bin/pip install .`
3. Create the demonstration files: `.venv/bin/regaudit-portal demo-setup ~/portal-demo`
4. Start the portal: `.venv/bin/regaudit-portal serve --config ~/portal-demo/portal-config.json`. Leave this terminal open. The page works only while this command runs.
5. Open http://127.0.0.1:8765 in a browser.
6. Choose a file from `~/portal-demo/sample-reports`, press **Verify report**, read the result, then press **Download result**.

Press Ctrl-C in the terminal to stop it.

### Reading the result

The large word is the verifier's own `trust_status`, copied as returned: `TRUSTED`, `SELF_SIGNED_ONLY` or `INVALID`. Only `TRUSTED` means the report was accepted. Under it the page keeps separate questions apart: signature and contents, issuer, limits of the result, encryption claims in the report, and the verification engine. Each reason code has a plain-language line beside it that explains the code and does not change it.

The page shows what the report says about encryption as a statement by the signer, never as a finding. A report that names an encrypted backend is shown as a declaration the portal cannot verify. A report that says `plaintext` is shown as no encryption.

### Export

**Download result** saves one JSON file. It holds the verifier's result unchanged, the plain-language explanation, the encryption statements with `encryption_verified: false`, the engine that was checked, the full limitation text above, and the report's file name and SHA-256. The report itself is not stored in the file.

## Demonstration samples

`demo-setup` makes a synthetic trust store, a configuration and seven sample reports. Nothing in them is real evidence. The private keys exist only while the command runs and are not written anywhere. The samples show each outcome:

| File | What you should see |
|---|---|
| `1-trusted.json` | `TRUSTED`. The report says it was computed on plaintext, so the page says there was no encryption |
| `2-untrusted-signer.json` | `INVALID`, because the signing key is not enrolled |
| `3-valid-signature-wrong-issuer.json` | `INVALID`. The signature is valid, but the report names the wrong issuer |
| `4-changed-after-signing.json` | `INVALID`, because the contents no longer match the signature |
| `5-not-a-report.json` | No verdict, because this is not a report |
| `6-too-large.json` | No verdict, because it is over the 1 MB limit |
| `7-declares-encrypted-backend.json` | `TRUSTED`. The report says it used an encrypted backend. Nothing was encrypted: the file only says so, and the page says it cannot verify that |

Sample 7 is the one to remember. A valid signature does not show that any encrypted computation took place.

## For the administrator

The page cannot change the trust rules. They live in a configuration file that the administrator writes and the portal reads once at start-up. A change needs a restart. The file names the trust store, the profile (`confidential` or `high-assurance`; `development` also works and every result then says not to rely on it), a `verifier_id`, a maximum report age, a replay mode and a replay file.

The administrator builds the trust store with `regaudit-fhe trust add`, using a fingerprint the issuer gave by a route other than the report. The guide has the full steps, the file format and the file ownership rules. This page does not repeat them, because they may change. Read [the administrator section of the guide](https://github.com/BAder82t/regaudit-fhe/blob/155687aaee9edc490d34f3baaf42ad8161f984db/portal/README.md#for-the-administrator).

## The strict engine check

Only the published `regaudit-fhe` 0.2.1 gives verdicts. The portal gives a verdict only when the installed engine reports version 0.2.1 and its installed source files match the digest pinned in the portal's own code. It checks at start-up and before every verification.

In every other case it refuses: the portal is not ready, nothing is verified and no result is saved. A page headed "Verification unavailable" is shown, and the reason is printed only in the administrator's terminal. No setting, flag or environment variable changes this.

The check does not show which code is actually running. It does not cover `.pth` files, the libraries the engine uses, or the rest of the environment. It is not a defence against a tampered environment.

## What it keeps

The portal does not store uploaded reports. Uploads are limited to 1 MB (1,048,576 bytes), parsed as data and never executed. It has no sign-in, no accounts and no hosted version, and the page loads nothing from outside the computer.

The portal creates its replay file when it starts. In the `check` replay mode, which the demonstration uses, nothing is written to it. In the `record` mode it keeps, for each recorded report, the key id, the report's run id and the time the record expires. It keeps nothing else about the report.

While it runs, the portal also keeps a private folder for Python's compiled files in the system's temporary directory. It removes that folder when it stops normally, on Ctrl-C or on SIGTERM. A portal that is killed hard or crashes can leave the folder behind, and it is safe to delete when that portal is not running.

The result file you download is yours to keep or delete.

## Safety rules from the guide

- It listens on `127.0.0.1` only and has no sign-in. Do not put it on a network, behind a proxy or on a shared server.
- It is not a production deployment.
- Verdicts and reason codes are exactly what the verifier returned.
- It does not tell you whether a report's findings are correct, whether anything was encrypted, or whether a key was withdrawn after your trust list was made.
