# Casibus Perplexis · Erdős 167 and 644

Reproducibility audit v2.0.1, 17 December 2026. **Local Lean checks passed. Independent review pending.**

This repository is separate from the three original submissions. Each audit targets a specific revision.

| Study | Scope | Source |
|---|---|---|
| 167 A | Tuza's inequality on split graphs with degrees at most four on the independent side | [c23542b](https://github.com/Ovidio1988/Erdos-167-Tuza/tree/c23542b512c9cd67b1d35c2121e6932233c708c1) |
| 167 supplement | Extensions under explicit hypotheses on the split partition | [44b710c](https://github.com/Ovidio1988/Erdos-167-Tuza/tree/44b710c944b04a76dced10cbf7e87af0311cdb5a) |
| 644 | The single value f(12,7) = 10, including the known lower bound | [ddcf125](https://github.com/Ovidio1988/Erdos-644-Transversals/tree/ddcf125da5e2d552d168c5869e3abdea1c480774) |

Both general problems remain outside the scope of these results. Automated verification does not establish historical priority or peer acceptance. AI-assisted research by Carlos Ibáñez Sánchez with ChatGPT and Codex.

**Version history.** The [first CI run](https://github.com/Ovidio1988/Casibus-Erdos-Audit-v2/actions/runs/50018756228) verified both graph studies, the sets study, the arithmetic and the Mathlib graph adapter. It rejected a declaration in the new Mathlib adapter for 644. In v2.0.1 that declaration uses set comprehension at line 119 instead of a bare predicate. The pinned inputs and original submissions are unchanged. See [clarifications for reviewers](https://github.com/Ovidio1988/Casibus-Erdos-Audit-v2/blob/main/CLARIFICATIONS.md) for the mathematical details raised in the audit.

## Local reproduction

Extract Casibus_Audit_v2.zip into an empty directory and run the commands below there. The archive contains only sources, evidence and documentation. No precompiled Lean objects are used. You need official Lean 4.37.0 on PATH, Python 3.9 or later and a C++17 compiler. The default local checks run offline.

```sh
shasum -a 256 -c SHA256SUMS
python3 -I -B audit.py all
```

On Linux the checksum command may also be run as `sha256sum -c SHA256SUMS`. To isolate a study, replace `all` with `degree`, `split`, `sets` or `arithmetic`. A successful run returns zero and ends with SUCCESS for the requested job. The evidence in logs/ records the local runs, each invoked individually. For the live results and any failures, see [GitHub Actions](https://github.com/Ovidio1988/Casibus-Erdos-Audit-v2/actions/workflows/audit.yml). Check the revision printed on the run before citing it.

## What was checked

- The manifest pins 48, 55 and 34 source entries. Shared files are counted once per revision. The runner compares both SHA-256 and Git blob identifiers and verifies the common Lean sources of the two graph submissions. Each isolated build runs the original declaration audits, the additional axiom checks and the official LeanChecker in fresh mode. The axiom allowlist is propext, Classical.choice and Quot.sound. Replay uses the same Lean kernel. It is not a second implementation of that kernel.
- The degree-four study tests a complete graph on four vertices where the factor two is necessary. It checks seven more controls including empty vertex types, an edge in reverse order, and two triangles sharing just one vertex. The original working note's **Case B** on at most three common external neighbours per clique pair is excluded. It must not be confused with the supplement or advertised as verified.
- The supplement preserves each sufficient hypothesis. In particular at most one exterior vertex can have arbitrary degree in the single-exception result. For several exceptions see the explicit bounds and certificate requirements. A failed balanced-cut strategy gives no counterexample to Tuza's inequality.
- For 644 the extensional formulation tests both arbitrary families and the finite version, including an obstruction with 22 labels. The runner regenerates the JSON and the two generated Lean certificates. The known parity construction supplies the lower bound. The two coupled rows 69 and 70 require three applications, in order 69, 70, 70. The last uses a changed triple. The independent program checks all 600 × 81 choices.
- The independent finite tests for 167 cover 151,195 incidence matrices on at most eight vertices, including label repetitions across isomorphism classes. Six larger examples use explicit witnesses. The 644 lower-bound checker handles all 497,420 nine-element sets and 10,388 complete profile multisets with a distinguished pair fixed. Details and sample output are in arith167/, arith644/ and lower644/.
- The original auxiliary check_pivots.py uses twenty Python assertions which disappear in optimized mode. A deliberate change from 15 to 16 is then accepted. The replacement rejects the mutation with and without optimization. This concerns an example script. The original formal proof is independent of it. The original files have been preserved exactly.

## Correspondence with Formal Conjectures

The mathematical bridges in bridge167/ and bridge644/ were checked locally with Lean Std. Their definitions and assumptions are explained in AUDIT.md. The Mathlib adapters are an additional test. [Formal Conjectures](https://github.com/google-deepmind/formal-conjectures/tree/f38734212fbfaf2eb2fdfc0f8cee4e0d889fce30) uses Lean 4.34.1. The audit extracts the relevant definitions with their Apache 2.0 notices, compares the text to that pinned revision and targets Mathlib v4.37.0. No proof placeholders from the question files are imported. The two text comparisons passed locally. No local Mathlib success is claimed. Only count these adapters as checked once the corresponding job on the exact revision has succeeded.

```sh
python3 -I -B ci/mathlib.py math167
python3 -I -B ci/mathlib.py math644
```

These additional commands require network access, Git, the official Lean distribution and the Mathlib cache. They compile the adapters after reconstructing the relevant formal proof. They do not prove the unrestricted statements in Formal Conjectures.

## Manuscripts and replication

The archive contains three separate English manuscripts in papers/ and a Spanish audit guide. The same manuscripts are available directly on GitHub.

1. [Outside degree at most four](https://github.com/Ovidio1988/Casibus-Erdos-Audit-v2/blob/main/167A-Degree-Four.md)
2. [Exceptional vertices and residual cuts](https://github.com/Ovidio1988/Casibus-Erdos-Audit-v2/blob/main/167B-Extensions.md)
3. [Transversals at uniformity twelve](https://github.com/Ovidio1988/Casibus-Erdos-Audit-v2/blob/main/644-Transversals.md)

Please reference the exact revision and the archive digest in any replication report. The manifest authenticates file consistency against those identifiers. It is not a digital signature or a priority certificate. Third-party excerpts retain their notices and license terms. No publication decision by a reviewer is asserted.
