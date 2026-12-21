# rattle-crypto

An attempt to build, in [Rattle](https://github.com/anthropics/rattle), every building block of
today's post-quantum hybrid cryptography for TLS and X.509. Each primitive gets its own small
repository, with machine-checked proofs where we could get them, standard conformance and
differential tests everywhere, and a README that says exactly which claims are proved and which
are only tested. This repository holds no code. It is the index, and an account of what was
attempted and how.

**Status, 21 December 2026: research code.** Nothing here has had a human cryptographic audit,
and constant-time execution is not proved anywhere. Several proofs rest on stated, unproved
hypotheses, listed below. Read each repository's README before relying on any of it.

## The targets

| Target | Standard | What it needs | Status |
|---|---|---|---|
| X25519MLKEM768 | [RFC 10024](https://www.rfc-editor.org/rfc/rfc10024.html) §4, TLS 1.3 NamedGroup 0x11EC | ML-KEM-768, X25519, SHA-3 | **Published** |
| SecP384r1MLKEM1024 | RFC 10024 §4, NamedGroup 0x11ED | ML-KEM-1024, P-384 ECDH, SHA-3 | **Published** |
| MLDSA65-ECDSA-P384-SHA512 | [RFC 10073](https://www.rfc-editor.org/rfc/rfc10073.html) composite signatures | ML-DSA-65, ECDSA P-384 with SHA-384, SHA-512 | **Published** |
| MLDSA87-ECDSA-P384-SHA512 | RFC 10073 | ML-DSA-87, ECDSA P-384 with SHA-384, SHA-512 | **Published** |
| MLDSA87-Ed448-SHAKE256 | RFC 10073 | ML-DSA-87, Ed448, SHAKE256 | **Published** |

## The repositories

All ten are published, and every target above is implemented.

| Repository | What | Ported from |
|---|---|---|
| [rattle-sha3](https://github.com/mikekelly/rattle-sha3) | SHA-3 and SHAKE (FIPS 202) | Microsoft SymCrypt's Lean-verified Rust |
| [rattle-mlkem](https://github.com/mikekelly/rattle-mlkem) | ML-KEM-768 and ML-KEM-1024 (FIPS 203) | SymCrypt's Lean-verified Rust |
| [rattle-x25519](https://github.com/mikekelly/rattle-x25519) | X25519 (RFC 7748) | HACL*'s Curve25519_51, as Cryspen's libcrux ships it |
| [rattle-x25519mlkem768](https://github.com/mikekelly/rattle-x25519mlkem768) | The X25519MLKEM768 hybrid | Written here from RFC 10024 |
| [rattle-sha2](https://github.com/mikekelly/rattle-sha2) | SHA-256 (one-shot), SHA-384, SHA-512 and their HMACs (FIPS 180-4, RFC 2104) | HACL*'s SHA-2 and HMAC, as libcrux ships them |
| [rattle-p384](https://github.com/mikekelly/rattle-p384) | P-384 ECDH (SP 800-56A, SEC 1) and ECDSA with SHA-384 (FIPS 186-5, RFC 6979 nonces, strict DER) | fiat-crypto's fields; AUCurves' Rocq-extracted complete formulas; ECDSA written here from the standards |
| [rattle-secp384r1mlkem1024](https://github.com/mikekelly/rattle-secp384r1mlkem1024) | The SecP384r1MLKEM1024 hybrid | Written here from RFC 10024 |
| [rattle-ed448](https://github.com/mikekelly/rattle-ed448) | Ed448 (RFC 8032 §5.2) | fiat-crypto's field; the rest written here from RFC 8032 |
| [rattle-mldsa](https://github.com/mikekelly/rattle-mldsa) | ML-DSA-65 and ML-DSA-87 (FIPS 204) | libcrux-ml-dsa 0.0.13, portable |
| [rattle-composite-mldsa](https://github.com/mikekelly/rattle-composite-mldsa) | Composite ML-DSA signatures (RFC 10073): MLDSA65-ECDSA-P384-SHA512, MLDSA87-ECDSA-P384-SHA512 and MLDSA87-Ed448-SHAKE256 | Written here from RFC 10073 |

```mermaid
graph LR
  sha3[rattle-sha3] --> mlkem[rattle-mlkem]
  sha3 --> ed448[rattle-ed448]
  sha3 --> mldsa[rattle-mldsa]
  mlkem --> x768[rattle-x25519mlkem768]
  x25519[rattle-x25519] --> x768
  mlkem --> s1024[rattle-secp384r1mlkem1024]
  p384[rattle-p384] --> s1024
  sha2[rattle-sha2] --> p384
  mldsa --> comp[rattle-composite-mldsa]
  ed448 --> comp
  sha3 --> comp
  p384 --> comp
  sha2 --> comp
```

Sibling repositories are pinned to published commits. Rattle
itself is a local checkout at the revision that each README gives.

### What each one proves, in brief

Each README has the full claims table, which is authoritative where this summary is shorter.

- **rattle-sha3.** Proved for every input: Keccak-f[1600] is FIPS 202's KECCAK-f on every
  state; the six one-shot functions (SHA3-224/256/384/512, SHAKE128/256) equal an AnTT
  transliteration of FIPS 202; and the streaming sponge (`append`, `extract`, `reset`) has
  functional contracts against it. Both libraries are total.
- **rattle-mlkem.**
  - Proved: 28 kernels meet contracts against an AnTT twin of FIPS 203, some up to an explicit
    Montgomery factor. They cover arithmetic, the NTT, CBD sampling, the codecs and the linear
    algebra.
  - Tested only: SampleNTT, the SHAKE wrappers, and key generation, encapsulation and
    decapsulation as wholes.
  - No panic, overflow or out-of-bounds index anywhere. Termination is not proved for SampleNTT
    and its callers, which include the public functions.
- **rattle-x25519.** Proved end to end, for every input: each exported function equals two AnTT
  transliterations, of HACL*'s F* specification and of RFC 7748 §5's procedure, and the two are
  proved equal.
- **rattle-x25519mlkem768** and **rattle-secp384r1mlkem1024.**
  - Proved: the layout of every share and secret, the classical halves, the zeroing of outputs on
    failure, and the alert mapping. The outcomes are proved exactly, relative to the ML-KEM
    results passed in.
  - Tested only: that the ML-KEM results are ML-KEM's and are forwarded correctly, that a valid
    exchange succeeds, and that both sides agree.
  - Termination of the exchange functions is not proved, as for ML-KEM.
  - For SecP384r1MLKEM1024, the P-384 halves carry rattle-p384's hypotheses.
- **rattle-sha2.** Proved for every input: every public function, streaming included with its
  2^64 − 1-byte limit, meets an AnTT transliteration of HACL*'s F* specification. That
  specification is extended from F*'s HMAC key lengths to all of them. Its message schedule is
  proved to be FIPS 180-4's.
- **rattle-p384.**
  - Proved, for every input: validation, encodings and scalar multiplication compute a
    specification of the code's projective formulas.
  - Given `RcbLaws`: equality with the affine specification.
  - Given `GroupLaws`: reading its window method as SEC 1's dQ.
  - ECDSA: `sign`, `verify` and `verify_der` compute a code-level specification for every
    input, and, given `RcbLaws`, an affine specification of FIPS 186-5 with RFC 6979's
    deterministic nonces (HMAC-SHA-384 from rattle-sha2) and strict DER. Reading that
    specification as the standards also assumes p and n prime (inversion by Fermat). The
    README lists eight disclosed departures, such as at most four nonce candidates.
- **rattle-ed448.**
  - Proved, for every input: `public_key`, `sign` and `verify` compute a projective, lane-level
    specification.
  - Given `EdwardsLaws`: equality with an affine specification of RFC 8032. Hashing is
    rattle-sha3's proved SHAKE256, so no hypothesis about the hash remains.
- **rattle-mldsa.**
  - Proved against an AnTT twin of FIPS 204, under stated preconditions:
    - modular arithmetic, and rounding and UseHint coefficient by coefficient;
    - the norm checks;
    - Montgomery-scaled pointwise products in the NTT domain;
    - pkEncode, and the decoding of t1, s1 and s2;
    - the signature encoder and decoder, hints included.
  - The range check on a signing key's s1 and s2 accepts exactly the keys in range; that
    `sign` refuses a key exactly when it fails is reviewed and tested.
  - Tested only: both transforms, the matrix products, MakeHint, the samplers, the complete
    signing-key codecs, and key generation, signing and verification as wholes. Byte-for-byte
    agreement with OpenSSL 3.5, deterministic and hedged signatures included.
  - No panic or overflow anywhere. Termination is not proved for the rejection samplers and
    their callers, signing among them.
- **rattle-composite-mldsa** (all three algorithms).
  - Proved: the message representative M′ (prefix, label, context length, context, and the
    SHA-512 or SHAKE256-64 pre-hash) and the key and signature layouts, including the
    variable-length DER ECDSA half and the RFC's 64-octet ECPrivateKey encoding. The
    classical halves equal rattle-ed448's and rattle-p384's code-level specifications, and,
    given `EdwardsLaws` or `RcbLaws`, their RFC 8032 and FIPS 186-5 specifications.
  - Tested only: the ML-DSA half (rattle-mldsa has no top-level functional contract), so a
    verifier that ignored ML-DSA's verdict would pass the proofs; the tests catch it. Checked
    on RFC 10073's Appendix E vectors for all three algorithms, and byte for byte against
    composites built from OpenSSL 3.5's ML-DSA, Ed448 and deterministic ECDSA.

## Post-quantum TLS in a Rattle server

A fork of [ratgnix](https://github.com/mikolalysenko/ratgnix), an nginx-like reverse proxy written in
Rattle with its own TLS 1.3, uses these libraries to serve HTTPS with post-quantum key exchange
and certificates: [mikekelly/ratgnix, branch `pq-tls`](https://github.com/mikekelly/ratgnix/tree/pq-tls).

- Key exchange: X25519MLKEM768 or SecP384r1MLKEM1024, through rattle-x25519mlkem768 and
  rattle-secp384r1mlkem1024, with X25519 as the fallback, over TCP and over QUIC/HTTP/3.
- Certificates: ML-DSA-65 or ML-DSA-87 chains, with CertificateVerify signed by rattle-mldsa.
- Stock curl 8.18 and `openssl s_client` from OpenSSL 3.5.5 connect, verify the chain and get
  HTTP 200 over HTTP/1.1 and HTTP/2; OpenSSL's own QUIC client (`s_client -quic`) completes
  the HTTP/3 handshake with both hybrids and both ML-DSA levels. `tools/pq-demo.sh` reproduces
  this on 127.0.0.1.
- Over QUIC, an ML-DSA certificate flight is larger than the 3× budget a server may send before
  the client's address is validated (RFC 9000 §8.1), so it costs one extra round trip (two for
  the longest chains), measured; the handshake stays within RFC 9002's congestion window.
- ratgnix's whole-program build still proves its own guarantees, and the libraries' contracts
  hold at every call. The handshake logic itself is tested, not proved. Browsers don't yet
  accept ML-DSA certificates.

## A post-quantum ACME CA built from proved parts

A second programme built a tracer bullet on these libraries: an ephemeral ACME CA that issues an
ML-DSA-65 certificate over post-quantum TLS 1.3, and a second HTTPS server that serves with it.
It is split into reusable repositories, each with its own claims table and review record.

| Repository | What |
|---|---|
| [rattle-http](https://github.com/mikekelly/rattle-http) | The programme index: frozen profile, interfaces, the composition theorem and its assumption ledger, change rulings and reviews; and the shared crate that logs every ML-DSA sign and verify per operation |
| [rattle-pki](https://github.com/mikekelly/rattle-pki) | Strict DER, X.509 path validation, PKCS#10 checks and ML-DSA-87/65 certificate issuance |
| [rattle-jose](https://github.com/mikekelly/rattle-jose) | ML-DSA-65 JWS verification and signing (RFC 9964), bounded JSON, base64url and PEM |
| [rattle-tls](https://github.com/mikekelly/rattle-tls) | A TLS 1.3 client and server for one profile: X25519MLKEM768, ML-DSA certificates, AES-256-GCM |
| [rattle-http1](https://github.com/mikekelly/rattle-http1) | HTTP/1.1 parsing, serialization and sans-IO client and server engines for a bounded profile |
| [rattle-cat](https://github.com/mikekelly/rattle-cat) | The ACME state machine, the CA and enrolment drivers, and the acceptance launcher that checks each run's evidence |

- Three end-to-end runs pass on 127.0.0.1: issuance, a policy denial, and recovery from a
  dropped finalize reply. A launcher builds the drivers itself, binds every dependency's pinned
  commit and fetched source, and checks each run's evidence against a schema; OpenSSL 3.5
  verifies the chains and completes TLS handshakes with both Rattle peers.
- Proved: the ACME model's twelve safety laws (for example, at most one signature per order and
  none after a denial) and the implementation's equality with its specification; certificate
  issuer binding; JWS verification over the received bytes; the TLS record layer, key schedule
  and acceptance rules; HTTP/1.1 framing and engines.
- Not proved: the end-to-end composition is a reviewed paper argument, conditional on three
  named open refinements (the concrete TLS connection's history, the association of application
  bytes with HTTP requests, and preservation of the launch-selected policy), and several
  end-to-end implications are tested only. Each repository's README says exactly which.

## What "proved" means here

Rattle is a verified Rust-like language. Contracts are written in AnTT, a proof assistant, and
proved of the program's MIR. A library's contracts count only once a proved Rattle program uses
them; Rust or C callers get no guarantee. So every repository has a test driver that is itself
a proved Rattle program. Its verdict establishes three things for every input:
- the driver has no undefined behavior;
- every call it makes meets the called function's contract;
- by Rattle's backend theorem, every fair run of its executable corresponds to a fair run of
  its MIR.

That theorem leaves out the runtime's own memory, thread and waiting system calls. It allows an
abort for lack of a resource, such as stack, at any call, and a killed process. What the driver
prints in answer to a request has no contract: the tests check it, on that same executable.

Rattle's [threat model](https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/rattle/docs/THREAT_MODEL.md)
says what is trusted:
- the Rattle compiler, runtime and program logic;
- AnTT's kernel, elaborator, caches and native arithmetic;
- the bootstrap and the build;
- the x86-64 Linux machine model;
- the specifications themselves.

All repositories build with Rattle at commit `3237c1496bb7`.

A proof is only as good as the specification it is against. Each of the primitive repositories
has a specification in AnTT, called the twin:
- It is transliterated from the upstream verified specification where one exists (SymCrypt's
  Lean, HACL*'s F*), and otherwise written from the standard.
- It is read against the standard in `docs/SPEC-REVIEW.md`.
- It is checked against published test vectors by theorems that AnTT's kernel evaluates.

The ML-KEM and ML-DSA twins bound the standards' unbounded loops by 2^64 steps, which those
reviews document. The two hybrids instead specify the composition over their components'
results, in `docs/DESIGN.md`. RFC 10024 publishes no hybrid vectors, so they are tested on
vectors assembled from their components' and against OpenSSL.

Functional claims are of three kinds. Each holds for every input that meets the contract's
preconditions:
- **Proved**: AnTT checks it.
- **Proved, given a named hypothesis**: AnTT checks the implication. The hypothesis is stated
  precisely, and is backed by evidence such as numerical checks and an independent review, but
  not proved.
- **Tested only**: checked on test vectors and against another implementation, not proved.

The READMEs also mark what was reviewed, what was checked mechanically, and what is not
claimed.

## The method

The same steps for every repository:

1. **Start from verified code where it exists.** Use SymCrypt's Lean-verified Rust, HACL*'s
   F*-generated Rust (via Cryspen's libcrux), or fiat-crypto's Coq-generated field arithmetic.
   For P-384, use the complete formulas of Renes, Costello and Batina extracted from Rocq by
   AUCurves. Otherwise, write from the standard.
2. **Write the twin**, review it against the standard, and prove published vectors against it.
3. **Port function by function.** Keep the source's structure where practical, and list every
   change in `docs/PORTING.md`, including any place where an upstream assertion or invariant is
   carried over in a weaker form. Where possible, a script checks the port against the
   original mechanically.
4. **Prove.** Prove no panic, no overflow and every index in bounds everywhere, and termination
   wherever a loop has a proved bound. Then prove functional contracts against the twin as far
   as was tractable. No axioms, no `unproved` declarations, no raised proof limits.
5. **Test the proved driver.** Tests use NIST ACVP and CAVP vectors, Wycheproof, C2SP CCTV, the
   RFCs' own vectors, and protocol tests of the driver. Differential tests run against OpenSSL
   3.5, or Python's hashlib for the hashes, comparing outputs byte for byte where both sides
   are deterministic.
6. **Plant bugs** in the code and the specifications, to show what the proofs and the tests each
   catch. Some planted bugs are caught by the proofs and by no test.
7. **Get an independent adversarial review** of each repository, by a model from a different
   family, run read-only. Fix its findings before publication.
8. **Publish**, with the README stating precisely what is proved and what is only tested.

## What is not claimed

- **Constant-time execution.** No repository proves it. Many arithmetic kernels keep the
  branch-free shape of their verified source. Each PORTING.md lists the known exceptions, such
  as these:
  - the import of a malformed ML-KEM decapsulation key;
  - P-384's checks of a secret's validity;
  - ML-DSA's rejection sampling and hint processing.

  Machine code was inspected only selectively, and no secret-tracking tool such as Valgrind was
  run.
- **Erasure of secrets.** No repository guarantees it. The libraries leave copies of secrets on
  the stack, and do not wipe the caller's buffers.
- **FIPS validation or module compliance.** These are components for building a module, not a
  module:
  - ML-KEM exposes FIPS 203's deterministic internal operations, with §7's input checks.
  - ML-DSA exposes internal key generation, and pure signing and verification with
    caller-supplied signing randomness.
  - Both apply key-import checks stricter than the standards'.
- **TLS or X.509.** The hybrids compute key-exchange values and secrets. Framing, negotiation,
  alerts on the wire and the key schedule are the caller's. So are validating lengths,
  supplying fresh, independent randomness, checking every outcome, and protecting and erasing
  private state. The test drivers print secrets by design and are not for deployment.
- **The unproved hypotheses**, all stated in AnTT in the repositories that use them:
  - `RcbLaws`: the RCB formulas for a = −3, as transcribed, compute P-384's affine group law, in
    the specification's representation and in range, and the sum lies on the curve.
  - `GroupLaws`: closure and associativity of P-384's affine addition.
  - `EdwardsLaws`: RFC 8032's projective formulas compute Ed448's affine group law, completely,
    in range.

  Some readings of the specifications also rest on unproved group-order facts. Examples are
  [r]B = [r mod L]B in Ed448, and nG = O in P-384, which is checked by evaluation. Each README
  says where.

## How it was done

It began as a pilot, rattle-sha3, to measure how fast verified Rust cryptography can be ported
to Rattle while keeping its guarantees. After the pilot, the other repositories were developed
in one overnight session on 20 December 2026, several in parallel. Each took roughly one to
three hours from its first commit to publication.

The code, proofs, tests and documentation were written by Claude (Anthropic) agents in Claude
Code, directed by Mike Kelly. The independent reviews were by GPT-6.3 Astra (OpenAI), through
the Codex CLI in a read-only sandbox. Each verdict's findings were fixed before publication.

The interesting results are in the gaps:

- **Upstream code with a usable specification.** The port could be proved to meet it end to end
  (X25519, SHA-2).
- **Mathematics not yet formalised in AnTT.** Where correctness rests on it, the proofs stop at a
  precisely stated hypothesis. This is the case for the group laws of elliptic curves, in P-384
  and Ed448.
- **Upstream verification that is partial.** Ours is partial too (ML-DSA).
- **Upstream verification that is complete but was not fully re-proved in the time.** The
  remainder is tested, and marked as tested only (the top level of ML-KEM). The SHA-3 sponge
  was in this group until it was proved later the same day.

Issues and corrections are welcome on the individual repositories.

## Licence

This index is under the MIT licence ([LICENSE](LICENSE)). Each repository states its own
licences and those of the code and test vectors it includes.
