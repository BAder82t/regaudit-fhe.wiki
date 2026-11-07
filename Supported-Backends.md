# Supported Backends

> **Which state this page describes.** Published v0.2.1 by default. Where a statement comes from experimental master (unreleased, not a product), it is labelled "experimental master". The repository documents that carry the limits quoted here are [docs/PRIMITIVES.md](https://github.com/BAder82t/regaudit-fhe/blob/155687aaee9edc490d34f3baaf42ad8161f984db/docs/PRIMITIVES.md), [docs/REPORT_FORMAT.md](https://github.com/BAder82t/regaudit-fhe/blob/155687aaee9edc490d34f3baaf42ad8161f984db/docs/REPORT_FORMAT.md) and [docs/STATUS.md](https://github.com/BAder82t/regaudit-fhe/blob/155687aaee9edc490d34f3baaf42ad8161f984db/docs/STATUS.md). Those three files exist only on master, and they include text that describes unreleased code. Each section says which state a statement belongs to.

regaudit-fhe has a plaintext reference model and two optional encrypted backends. The project describes itself as a plaintext slot-vector reference model, TenSEAL CKKS backend support, signed reports, schema validation and evidence helpers.

| Backend | Install | Status in the documents |
|---|---|---|
| Plaintext | `pip install regaudit-fhe` | The default path |
| TenSEAL (CKKS) | `pip install "regaudit-fhe[fhe]"` | The verified reference backend |
| OpenFHE (CKKS) | `pip install "regaudit-fhe[openfhe]"` | Experimental. Five of the six calculations |

## Plaintext

**What it does.** Runs the six calculations in a slot-vector reference model, with strict depth-budget enforcement. This is the default. The command line and the HTTP server use it.

**What it does not do.** It does not encrypt anything. A report from the command line, the server, or `envelope(...)` and `envelope_v2(...)` without a parameter set signs `backend: "plaintext"`, `poly_modulus_degree: 0`, an empty chain and `security_bits: 128`.

From REPORT_FORMAT.md: "No encrypted computation took place. The `128` is a field default, and both schemas require at least 128, so the field cannot say anything else. It is not 128-bit cryptographic protection." The document says that every published version from 0.0.2 to 0.2.1 signs it this way by default, and that such a report should be read as "no encryption".

## TenSEAL (CKKS)

**What it does.** Runs the calculations on CKKS ciphertexts with the TenSEAL library, behind the `[fhe]` extra. The documents say it passes end-to-end ciphertext and plaintext equivalence tests. It is the verified reference backend. The repository also holds benchmark results for ring sizes 2^14 and 2^15, reproducible with `benchmarks/bench_fhe.py`.

**What it does not do, from the documents**

- **Key holder and evaluator are the same process.** The context holds the secret key and the call decrypts the aggregate scalars. In this form the same process sees both the inputs and the result. It demonstrates that the encrypted circuit matches the plaintext one. It is not a deployment where the data holder and the evaluator differ. STATUS.md lists "Evaluator / key-holder separation" under what is not provided.
- **Signing does not follow automatically.** `rf.envelope(...)` records `backend: "plaintext"` unless you pass a `parameter_set=`, even when the calculation ran on TenSEAL. In that default case it also signs `security_bits: 128`. That number is a field default and not a security level, and the signed parameter set then describes no encryption.
- **It needs a wheel.** TenSEAL needs a wheel for your platform and Python. If pip cannot find one, the `[fhe]` install fails and the base package still works.
- **Not qualified.** The 0.2.1 changelog lists these as not qualified: Python 3.15, native Windows, the `[fhe]` Docker image and the OpenFHE backend.
- **Benchmark caveats.** In PRIMITIVES.md the "Threshold flip" column is a measured rate only for fairness, drift and disagreement. For provenance, concordance and calibration the benchmark writes a fixed `0.0`, so the `0.00%` in those rows is a placeholder and not a result. The document also says zero flips shows noise did not change the decision for those inputs, and does not show that noise cannot change a decision close to the threshold.
- **Depth numbers.** The master copy of PRIMITIVES.md says the observed-depth counter does not count `mul_scalar` or negation, and that a recount on TenSEAL 0.3.18 at N = 2^14 gave 2 for fairness, 1 for provenance, 6 for concordance, 5 for calibration, 2 for drift and 5 for disagreement. The document says concordance and calibration are above their declared depths of 5 and 4, that all of them fit in the 6 levels of the 360-bit chain, and that the count was not run at N = 2^15. The published v0.2.1 README presents its depth table as measured and does not carry this caveat. Read the master document for the current text.

## OpenFHE (CKKS), experimental

**What it does.** An experimental OpenFHE CKKS backend, `regaudit_fhe.fhe.openfhe`, is opt-in through the `[openfhe]` extra. It covers five of the six calculations. Encrypted concordance is pending, because it needs a rectangular `mm_pt` and the current adapter implements only the square case. The OpenFHE library is a third-party dependency installed by the extra, not vendored in the repository.

**What it does not do, from the documents**

- It is not the verified reference. TenSEAL is.
- The 0.2.1 changelog lists the OpenFHE backend as not qualified.
- Experimental master only: the changelog states that a change to `parameter_set_from_openfhe_context` "has not been run against a real implementation". The ring-dimension call and OpenFHE's enforcement of the level "are exercised only against stand-ins". In the same entry the chain is still signed empty. MIGRATION_0.3.md says the same.
- The design note says the backend is not a hard dependency, will not be swapped in silently behind another import path, and will report `openfhe-ckks` in the `parameter_set.backend` field.

The project's automated tests do not install the `[openfhe]` extra, and its OpenFHE tests skip when OpenFHE is not installed. The backend's own source says its results must be checked against the plaintext model in an environment where the OpenFHE library is installed. The repository records no qualification run against a real OpenFHE installation.

## What the signed backend and security level mean

These limits apply to every backend.

- **`backend` is what the signer asserted.** A `TRUSTED` verdict shows which enrolled key signed the claim. It does not verify that an encrypted computation ran.
- **`security_bits` is a declaration that nothing checks, in published v0.2.1 and on experimental master.** From REPORT_FORMAT.md: "`security_bits` is not a measured cryptographic security level. A valid signature does not substantiate it." `verify` does not read it.
- **In published versions, a `192` or `256` can be higher than the parameters support.** TenSEAL builds its context at SEAL's default 128-bit level and gives no way to ask for another. Published v0.2.1 is in this state.
- **Experimental master changes what producers can sign.** Per the changelog, `CKKSParams` refuses the 192 and 256 levels, builds a real context and reads the ring dimension and chain back. Reports already signed are not affected, and a report signed earlier with a `192` or `256` cannot be told from a correct one by looking at it.
- **Reading an existing report.** A report that signs `backend: "plaintext"` with `security_bits: 128` makes no claim of encryption, whatever the number says. REPORT_FORMAT.md says to show it as "no encryption" and never as "128-bit".
- **The parameter checks are not a security estimate.** They compare the chain with a table of 128-bit limits for `N`. The documents say this is not an IND-CPA claim for a deployment, and that no separate estimate is recorded in the repository.

## Choosing a backend

- To learn the flow, or to sign and verify reports, use the plaintext default.
- To see the encrypted circuit match the plaintext one, use TenSEAL and read the limits above first.
- Treat OpenFHE as an experiment.

None of the backends changes what a verdict means. See [Security and Trust](Security-and-Trust).
