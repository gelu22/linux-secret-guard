# Cryptographic strategy and PQC feasibility (M0, corrected 2026-12-21)

Status: Research / Architecture — Not production-ready. Labels: [F]/[A]/[H]/[Q]; sources and revisions → [SOURCES.md](SOURCES.md) (R1 = Chromium main @ 5b13a6302c97, R2 = Chromium 160.0.8195.60), verified 2026-12-21. LSG designs **no** cryptographic primitive, protocol or DBSC extension.

## 1. Principles (unchanged)

Reuse mature, reviewed implementations; record algorithm, provider, hardware/software status and security level per key; no silent downgrade (SI-02, SI-11); separate at-rest wrapping, key establishment, signatures and session-protocol semantics.

## 2. Five layers — kept separate

Support in one layer does **not** imply support in the next.

| Layer | What it answers | Finding | Rev./source | Confidence | Status |
|---|---|---|---|---|---|
| L1 JOSE mapping in Chromium (`kKindToJoseAlgorithm`, `To/FromJoseAlgorithm`) | which `crypto::sign::SignatureKind` values have a JOSE name | R2: only ES256, RS256. R1: widened on **16 Dec 2026** (commit 4e60f34db9ac, "[DBSC] Map all JOSE signature algorithms…") to ES*/RS*/PS*/Ed25519/ML-DSA-44/65/87. The commit message says DBSC and signin "behave as before" and JWKs are still built only for ES256/ES384/RS256. Not in R2 | S35, C11; `session_binding_utils.cc` lines 47–63 (R1), 134–170 (R2) | High | confirmed fact |
| L2 Algorithms DBSC **accepts** | what a server can negotiate in `Secure-Session-Registration` | R1: ES256 (ECDSA_SHA256), RS256 (RSA_PKCS1_SHA256), and ES384 only behind the default-off `kDeviceBoundSessionsEs384`. R2: ES256 and RS256 only. The spec's "none" is **not** in Chromium's accepted set. Ed25519 and ML-DSA are **not** accepted | `ParseSupportedAlgorithms` lines 170–198 (R1), 170+ (R2); `features.cc` line 611 (R1); S01; C9 | High | confirmed fact |
| L2b JWK creation | which key types can be turned into the registration JWK | only EC P-256, EC P-384 and RSA; `CreateJwkForAlgorithm` requires the key type to match the algorithm | `jwk_utils.cc` lines 44–86; `session_binding_utils.cc` lines 137–146 (R1); C10 | High | confirmed fact |
| L3 TPM 2.0 capabilities | what the hardware/spec can do | TPM 2.0 classical: ECC NIST P-256/P-384, RSASSA, ECDSA. TCG "TPM 2.0 v185" (announced 22 Mar 2026) adds ML-KEM and ML-DSA (and sequence commands, Curve25519/448) in the **specification** | S10, C14 | High for spec announcement | confirmed fact (spec) |
| L4 Library capabilities | what software stacks expose | tpm2-tss tag 4.2.3: ECC P-256/P-384, RSASSA, ECDSA defined; **no** ML-DSA/ML-KEM algorithm IDs (also none on master); PQC work is open PR #3046; go-tpm has an open PQC request (#439) | S09, S24, C13 | High (headers read) | confirmed fact |
| L5 Real Linux hardware provider | whether any shipping TPM + Linux stack can produce a PQC key | **No primary source found** for shipping TPMs with v185 PQC firmware; **no Linux hardware provider exists in Chromium at all** (C4) | S10, C4 | Low (absence of evidence) | unconfirmed — unresolved [Q] |

Consequences:
- The L1 change of 16 Dec 2026 is a naming table. **It does not mean DBSC supports Ed25519 or ML-DSA as session keys**: L2 and L2b still exclude them, and the commit message says behaviour is unchanged. (The Mojo `SignatureAlgorithm` enum listing ED25519 and MLDSA_* is likewise an enumeration, C12.)
- Whether upstream will add PQC algorithms to DBSC is unknown [Q]; LSG will not propose a private DBSC extension.

## 3. Other cryptography facts

| Topic | Fact | Source |
|---|---|---|
| ML-KEM / ML-DSA / SLH-DSA | final NIST standards FIPS 203/204/205, 13 Aug 2024; ML-KEM is a KEM, not a signature; 203 and 204 have pending errata notes | S23 |
| tpm2-tss PQC | open PR #3046 ("Initial PQC work", --enable-pqc, OpenSSL ≥ 3.5); maintainer TODO list includes missing FAPI_Sign ML-DSA; #3108 closed with pointer to that PR | S09 |
| libtpms | no PQC item found by issue search (not proof) | S11 |
| OpenSSH | hybrid KEX mlkem768x25519-sha256 default since 9.9; hybrid signature ssh-mldsa44-ed25519 in 10.6 (software only; not TPM-resident) | S13 |
| ssh-tpm-agent | README lists ECDSA key creation; no PQC | S12 |
| secp256k1 | classical ECC; **not post-quantum**; not a DBSC algorithm; irrelevant to LSG | S01, S23 |

## 4. Key classes

| Class | Description | Today |
|---|---|---|
| N — native TPM PQC | private ML-DSA/ML-KEM key generated and used inside the TPM | spec exists (S10); no released TSS support (S09); hardware availability unknown [Q] |
| S — software PQC + TPM-wrapped KEK | PQC key in software, encrypted at rest by a TPM key | feasible, but a loaded key is **exportable by same-UID memory reads** → not "non-exportable" [H, T05/T13] |
| C — classical TPM key | ECC P-256 / RSA in TPM | available on TPM 2.0 hardware; what DBSC on Linux could use |

Rule: each key is recorded as N, S or C; classes S and C are never described as quantum-resistant hardware protection (SI-02).

## 5. Compatibility conclusions

- **DBSC:** classical only in practice (L2/L2b). PQC would need browser, spec and server changes. [F]
- **SSH:** hybrid PQ signatures exist in software (S13); TPM-resident PQC for SSH is not available [F/Q].
- **At-rest data (later module):** hybrid KEM options exist in libraries; selection needs a maturity/licence/test-vector assessment not done in M0.

## 6. Prototype conclusion (justification stated)

If a prototype is ever approved, it stays **classical (class C, ES256, ECC P-256)**. Reason: protocol and integration limits — DBSC accepts only ES256/RS256 (+ES384 behind a flag), JWK creation covers only P-256/P-384/RSA, no Linux hardware provider exists, tpm2-tss has no PQC IDs, and v185 hardware availability is unknown. The reason is **not** the JOSE mapping and not a claim that PQC is unimportant. Any claim of quantum resistance requires the entire path (key establishment, signature, storage boundary) to be class N or an interoperable standardised hybrid, with tests.

## 7. Migration and algorithm agility (requirements, not code)

Key identifiers carry algorithm+provider+class (N/S/C); versioned key-blob formats; explicit rollback prevention (no automatic fallback to a weaker class); hybrid classical+PQC only where standardised and interoperable.

## 8. Falsifiable claims

| Claim | Falsifier |
|---|---|
| DBSC (Chromium R1/R2) accepts no Ed25519/ML-DSA session keys | a `ParseSupportedAlgorithms`/`CreateJwk` change, or a registration test where a server offering ED25519/MLDSA succeeds (re-read source at each Chromium revision; BT-08) |
| tpm2-tss stable (4.2.3) has no ML-DSA IDs | released headers contain them (CT-01) |
| No shipping TPM supports v185 PQC | any vendor datasheet/firmware release showing it (CT-02); absence of evidence ≠ evidence of absence |
| A class-S key is readable by a same-UID process holding it | memory read under the same UID after load (BT-05-style) |
