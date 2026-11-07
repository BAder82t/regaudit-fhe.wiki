# Getting Started

> **Which state this page describes.** Published v0.2.1, the version you install from PyPI. Every command below comes from the repository documents for that version. The one change is that the documents write `python -m venv`, and this page writes `python3 -m venv`, because many systems have no `python` command until a virtual environment is active. Nothing here needs experimental master. The portal is not covered here: see [The Portal](Evidence-Verification-Portal).

You will play two roles on one machine: the issuer, who signs reports, and the verifier, who decides which keys to trust. In real use these are different people, and the trust store lives only on the verifier's machine.

## 1. Install

Python 3.10 or newer is required.

Start in a private Python environment. Many systems, including recent Ubuntu and Debian and Homebrew Python on macOS, refuse `pip install` outside one, and some have no `pip` or `python` command until one is active. These are the [walkthrough's](https://github.com/BAder82t/regaudit-fhe/blob/v0.2.1/docs/WALKTHROUGH.md) commands, with `python3` where it writes `python`:

```bash
python3 -m venv .venv
. .venv/bin/activate
```

On Debian and Ubuntu, if the first command says `ensurepip` is not available, install the system package `python3-venv` first and run it again.

Then install:

```bash
pip install regaudit-fhe
```

This is enough for the six calculations in the plaintext model, signing, verification, the JSON schemas and the `regaudit-fhe` command. The only hard dependencies are `numpy`, `cryptography` and `jsonschema`.

To install exactly the version this page describes, use `pip install regaudit-fhe==0.2.1`.

Check the install from any directory:

```bash
regaudit-fhe --help
regaudit-fhe schema --list                         # the 14 bundled JSON Schemas
python -c "import regaudit_fhe as rf; print(rf.__version__)"
```

The last command should print `0.2.1`.

### Extras

These are optional and need extra packages. The examples further down do not need them.

| You want to | Install | Notes |
|---|---|---|
| Run the calculations on CKKS ciphertexts | `pip install "regaudit-fhe[fhe]"` | Adds TenSEAL. It needs a TenSEAL wheel for your platform and Python. If pip cannot find one the install fails, and the base package still works. |
| Run the HTTP server | `pip install "regaudit-fhe[server]"` | Adds FastAPI and uvicorn. Without it `serve` stops with a message naming this extra. |
| Try the experimental OpenFHE backend | `pip install "regaudit-fhe[openfhe]"` | Optional and experimental. On Linux the OpenFHE wheel needs the system OpenMP library (`libgomp`) to import. See [Supported Backends](Supported-Backends). |

Quote the extra. In zsh, the default macOS shell, an unquoted `regaudit-fhe[fhe]` fails with `no matches found`.

## 2. Sign and verify a first report

This is the command-line flow from the published README. The commands are copied exactly.

```bash
# Issuer, once: a long-lived key (the private file is created 0600 and never overwritten)
regaudit-fhe keygen --key-id acme-2026 --issuer acme \
  --private-key acme.pem --public-key acme.pub      # prints the key's SHA-256 fingerprint

# Issuer, per audit: report.v2 signed by that key
echo '{"y_true":[1,0,1,1],"y_pred":[1,0,0,0],"group_a":[1,1,0,0],"group_b":[0,0,1,1]}' \
  > input.json
regaudit-fhe audit fairness -i input.json -o report.json \
  --signing-key acme.pem --key-id acme-2026 --issuer acme --deployment-id prod-1

# Verifier, once: enrol the issuer's key. Send acme.pub and the fingerprint over a channel
# you trust; the fingerprint you pass is checked against the file, and nothing is ever
# enrolled from a report.
regaudit-fhe trust add --store trust_store.json --key-id acme-2026 --issuer acme \
  --public-key acme.pub --fingerprint <fingerprint from the issuer>

# Verifier, per report: exit 0 only for TRUSTED
regaudit-fhe verify -i report.json --trusted-keys trust_store.json
```

Replace `<fingerprint from the issuer>` with the fingerprint that `keygen` printed. In real use the issuer sends it to the verifier over a separate, trusted channel.

What you should see:

- `verify` exits `0` and prints a JSON verdict with `"trust_status": "TRUSTED"`.
- The report says `"backend": "plaintext"`. That is correct: this flow runs the plaintext model. No encryption took place.

### Exit codes of `verify`

`regaudit-fhe verify` exits 0 only when the report is accepted.

| Exit | Meaning |
|---|---|
| `0` | Accepted (`trust_status: TRUSTED`) |
| `1` | A well-formed report refused by policy, including `SELF_SIGNED_ONLY`, a revoked or compromised issuer, a stale or replayed report. The JSON names the reason. |
| `2` | Invalid input, command usage or an incompatible combination of options |
| `3` | A trust or verification resource that you specified is unavailable or unusable |

## 3. See the other verdicts

Without `--signing-key`, `regaudit-fhe audit` still produces a report, signed by a throw-away key. It can never be more than `SELF_SIGNED_ONLY`.

For a development-only integrity check without a trust store:

```bash
regaudit-fhe verify -i report.json --allow-self-signed
```

This can report `SELF_SIGNED_ONLY` and exits `1`. It never accepts a report, and it is refused outside the `development` profile.

If you change one signed field in `report.json` and verify against your trust store again, the verdict is `INVALID` and the reasons include `HASH_MISMATCH`. The walkthrough shows this with real output.

## Things to know before you rely on it

- **The private key file is an unencrypted PEM.** Whoever can read it can sign as the issuer. Keep it mode 0600, off shared or synced folders. For production the README says to use a KMS or HSM backed signer through the library.
- **The trust store and the replay file are local files.** Published v0.2.1 does not check who owns them or who can write to them. Read [the published v0.2.1 limitation](Security-and-Trust#the-approved-limitation-text) and the [trust store permissions](https://github.com/BAder82t/regaudit-fhe/blob/155687aaee9edc490d34f3baaf42ad8161f984db/docs/advisories/trust-store-permissions-0.2.1.md) and [replay file permissions](https://github.com/BAder82t/regaudit-fhe/blob/155687aaee9edc490d34f3baaf42ad8161f984db/docs/advisories/replay-file-permissions-0.2.1.md) advisories. `trust add` in 0.2.1 is enrolment only. It is not a key lifecycle or revocation system.
- **`verify` prints text supplied by the report**, such as `issuer` and `key_id`. Treat it as untrusted text in logs and terminals.
- **The HTTP server is not a privacy boundary by itself.** Read [docs/DEPLOYMENT.md](https://github.com/BAder82t/regaudit-fhe/blob/v0.2.1/docs/DEPLOYMENT.md) and [docs/THREAT_MODEL.md](https://github.com/BAder82t/regaudit-fhe/blob/v0.2.1/docs/THREAT_MODEL.md) before exposing it.

## Where to go next

- A hands-on run with real output: [docs/WALKTHROUGH.md at v0.2.1](https://github.com/BAder82t/regaudit-fhe/blob/v0.2.1/docs/WALKTHROUGH.md). It was run against 0.2.0, and its install command installs `regaudit-fhe==0.2.0`, which is no longer supported. To follow it with the version this page describes, install `regaudit-fhe==0.2.1` where it says 0.2.0. Its recorded output came from 0.2.0.
- How the pieces work: [How It Works](How-It-Works).
- What a verdict means and what it does not: [Security and Trust](Security-and-Trust).
- The README of the published version: [README at v0.2.1](https://github.com/BAder82t/regaudit-fhe/blob/v0.2.1/README.md).
