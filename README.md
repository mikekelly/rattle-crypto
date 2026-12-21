# rattle-crypto

An attempt to build, in [Rattle](https://github.com/anthropics/rattle), the building blocks of
today's post-quantum hybrid cryptography for TLS and X.509: two of the three hybrid key exchanges
of RFC 10024 (X25519MLKEM768 and SecP384r1MLKEM1024; the third, SecP256r1MLKEM768, is not done)
and three composite ML-DSA signatures of RFC 10073, with the hashes, curves, ML-KEM and ML-DSA
they need. Rattle is a Rust dialect whose programs carry machine-checked proofs, checked by
its proof assistant AnTT.

**Update, 21 December 2026 (later the same day).** Since this index was written, on each
repository's `main`: rattle-mlkem proves key generation, encapsulation and decapsulation as
wholes against its FIPS 203 twin, and both hybrids state their exchanges in those terms;
rattle-p384 proves `RcbLaws` and `GroupLaws`, that p and n are prime, and that G has order n;
rattle-ed448 proves `EdwardsLaws`, associativity and that B has order L; rattle-composite-mldsa
states its classical halves without those hypotheses; rattle-mldsa proves its hash wrappers,
both transforms and the samplers Verify uses, while Verify, KeyGen and Sign as wholes are still
tested only. The summaries below have not yet been revised and describe the earlier state; each
repository's `docs/CLAIMS.md` is current.

Each primitive gets its own small repository, with machine-checked proofs where we could get them,
standard conformance and differential tests everywhere, and a claims table (`docs/CLAIMS.md`,
summarised in its README) that says exactly which claims are proved and which are only tested.
This repository holds no code. It is the index, and an account of what was attempted and how.

**Status, 21 December 2026: research code.** Nothing here has had a human cryptographic audit,
and constant-time execution is not proved anywhere. Several proofs rest on stated, unproved
hypotheses, [listed here](docs/NOT-CLAIMED.md#the-unproved-hypotheses). Read each repository's
README and `docs/CLAIMS.md` before relying on any of it.

## At a glance

- **All five targets are implemented and published**, in ten repositories, each ported from
  verified code where it exists (SymCrypt, HACL* via libcrux, fiat-crypto, AUCurves) and
  otherwise written from the standard.
- **Proved end to end**, each against an AnTT transliteration of its specification: SHA-3 and
  SHAKE, X25519, and SHA-384, SHA-512, HMAC-SHA-384 and HMAC-SHA-512, for every input; and
  one-shot SHA-256, for every input of at most 2^61 − 1 bytes. Streaming SHA-256 and
  HMAC-SHA-256 are not ported.
- **Proved, given a named hypothesis:** P-384 ECDH and ECDSA (`RcbLaws`, `GroupLaws`) and Ed448
  (`EdwardsLaws`). The code is proved to compute a code-level specification for every input; the
  hypotheses are the elliptic-curve group laws, which are stated in AnTT and not proved.
- **Partly proved, the rest tested only:** ML-KEM (28 kernels proved; key generation,
  encapsulation and decapsulation as wholes tested only) and ML-DSA (modular arithmetic, rounding, norm
  checks and several codecs proved under stated preconditions; the transforms, samplers and
  whole operations tested only).
- **The hybrids and composites** prove their layouts and their classical halves (with the P-384
  and Ed448 hypotheses where those curves are used). The hybrids also prove that a failure
  leaves their outputs all zero, and the composite that a failure leaves its signature all zero.
  That the ML-KEM or ML-DSA half is computed and used correctly is tested
  only.
- **Interoperation:** differential tests run against OpenSSL 3.5 (Python's hashlib for the
  hashes), byte for byte where both sides are deterministic, alongside NIST ACVP and CAVP
  vectors, Wycheproof, C2SP CCTV and the RFCs' own vectors.
- **Two things are built on the libraries:** [post-quantum TLS in a Rattle
  server](#post-quantum-tls-in-a-rattle-server), and [a post-quantum ACME CA built from proved
  parts](#a-post-quantum-acme-ca-built-from-proved-parts).

These bullets are a summary. [What each repository proves](docs/CLAIMS.md) is the longer one, and
each repository's own claims table is authoritative.

## Why it is interesting

The effort began as a measurement of how fast verified Rust cryptography can be ported to Rattle
while keeping its guarantees. Every repository states where its guarantees stop, and the
interesting results are in those gaps:

- **Upstream code with a usable specification.** The port could be proved to meet it end to end
  (X25519, SHA-2).
- **Mathematics not yet formalised in AnTT.** Where correctness rests on it, the proofs stop at a
  precisely stated hypothesis. This is the case for the group laws of elliptic curves, in P-384
  and Ed448.
- **Upstream verification that is partial.** Ours is partial too (ML-DSA).
- **Upstream verification that is complete but was not fully re-proved in the time.** The
  remainder is tested, and marked as tested only (the top level of ML-KEM).

Each repository also plants bugs in its code and its specifications, to show what the proofs and
the tests each catch. Some planted bugs are caught by the proofs and by no test.
[The method, and how it was done](docs/METHOD.md) has the full account.

## Where to start

- **To see the strongest result:** [rattle-x25519](https://github.com/mikekelly/rattle-x25519) or
  [rattle-sha3](https://github.com/mikekelly/rattle-sha3), which are proved end to end. rattle-sha3
  was the pilot, and has no sibling dependencies.
- **To see where proofs stop at a hypothesis:**
  [rattle-p384](https://github.com/mikekelly/rattle-p384) and
  [rattle-ed448](https://github.com/mikekelly/rattle-ed448).
- **To see a target assembled from its parts:**
  [rattle-x25519mlkem768](https://github.com/mikekelly/rattle-x25519mlkem768) and
  [rattle-composite-mldsa](https://github.com/mikekelly/rattle-composite-mldsa).
- **To see the libraries in use:** the [ratgnix fork](https://github.com/mikekelly/ratgnix/tree/pq-tls)
  and [rattle-http](https://github.com/mikekelly/rattle-http), the hub of the ACME CA programme.
- **To build and run one:** each repository's README has its own quick start. All of them need a
  checkout of Rattle at commit `3237c1496bb7` with its compiler built; the README gives the
  details.
- **To judge the claims:** read [what "proved" means](docs/PROVED.md) and
  [what is not claimed](docs/NOT-CLAIMED.md) first.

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
| [rattle-sha2](https://github.com/mikekelly/rattle-sha2) | SHA-256 (one-shot), SHA-384 and SHA-512, and HMAC-SHA-384/512 (FIPS 180-4, RFC 2104) | HACL*'s SHA-2 and HMAC, as libcrux ships them |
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

Sibling repositories are pinned to published commits, not always to their siblings' latest:
each repository builds against the commits that its own `MODULE.bazel` names, and its results
rest on what those commits establish. As published on 21 December 2026, rattle-mldsa,
rattle-mlkem, rattle-x25519mlkem768 and rattle-secp384r1mlkem1024 pin rattle-sha3 at `4a6ba8d`,
from before the sponge proof described [above](#at-a-glance). At that commit Keccak-f is proved,
but the sponge and the one-shot SHA-3 and SHAKE functions are tested only, with no functional
contract. rattle-ed448 and rattle-composite-mldsa pin `74185fa`, which has the proof; the
composite's build also gives it to rattle-mldsa, since a root module's pins decide the whole
graph. Rattle itself is a local checkout at the revision that each README gives.

[What each repository proves, in brief](docs/CLAIMS.md) summarises the claims of all ten. Each
repository's own `docs/CLAIMS.md` has its full claims table, which is authoritative where that
summary is shorter.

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
  bytes with HTTP requests, and preservation of the launch-selected policy); the association
  of an order's account with the enrolling client's key is open; and several end-to-end
  implications are tested only. rattle-http's `docs/THEOREM.md` and each repository's
  `docs/CLAIMS.md` say exactly which.

## What "proved" means here

Rattle is a verified Rust-like language. Contracts are written in AnTT, a proof assistant, and
proved of the program's MIR. A library's contracts count only once a proved Rattle program uses
them; Rust or C callers get no guarantee. So every repository has a test driver that is itself
a proved Rattle program, and the tests run on that executable.

Functional claims are of three kinds. Each holds for every input that meets the contract's
preconditions:
- **Proved**: AnTT checks it.
- **Proved, given a named hypothesis**: AnTT checks the implication. The hypothesis is stated
  precisely and backed by numerical evidence (for P-384's, also an independent review's checks),
  but not proved.
- **Tested only**: checked on test vectors and against another implementation, not proved.

A proof is only as good as the specification it is against, and it trusts the Rattle compiler,
runtime and program logic, AnTT, the build and the machine model.
[What "proved" means here](docs/PROVED.md) says exactly what a driver's verdict establishes, what
is trusted, and how each specification was written and checked. All repositories build with
Rattle at commit `3237c1496bb7`.

## What is not claimed

- **Constant-time execution.** No repository proves it.
- **Erasure of secrets.** No repository guarantees it.
- **FIPS validation or module compliance.** These are components for building a module, not a
  module.
- **TLS or X.509.** The hybrids compute key-exchange values and secrets; framing, negotiation,
  the key schedule and the handling of randomness and private state are the caller's.
- **The unproved hypotheses** `RcbLaws`, `GroupLaws` and `EdwardsLaws`, and some unproved
  group-order facts.

[What is not claimed](docs/NOT-CLAIMED.md) gives each of these in full, with the known
constant-time exceptions and the exact statement of each hypothesis.

## How it was done

It began as a pilot, rattle-sha3, to measure how fast verified Rust cryptography can be ported
to Rattle while keeping its guarantees. After the pilot, the other repositories were developed
in one overnight session on 20 December 2026, several in parallel. Each took roughly one to
three hours from its first commit to publication.

The code, proofs, tests and documentation were written by Claude (Anthropic) agents in Claude
Code, directed by Mike Kelly. The independent reviews were by GPT-6.3 Astra (OpenAI), through
the Codex CLI in a read-only sandbox. Each verdict's findings were fixed before publication.

Every repository followed the same eight steps: start from verified code where it exists, write
and review the specification, port function by function, prove, test the proved driver, plant
bugs, get an independent adversarial review, and publish.
[The method, and how it was done](docs/METHOD.md) describes each step.

## Documentation

| Document | What it holds |
|---|---|
| [docs/CLAIMS.md](docs/CLAIMS.md) | What each of the ten repositories proves, proves given a hypothesis, and only tests |
| [docs/PROVED.md](docs/PROVED.md) | What a proved driver's verdict establishes, what is trusted, and how the specifications were written and checked |
| [docs/METHOD.md](docs/METHOD.md) | The eight steps followed for every repository, and how the work was done |
| [docs/NOT-CLAIMED.md](docs/NOT-CLAIMED.md) | Constant time, erasure, FIPS, TLS and X.509, and the unproved hypotheses |

Issues and corrections are welcome on the individual repositories.

## Licence

This index is under the MIT licence ([LICENSE](LICENSE)). Each repository states its own
licences and those of the code and test vectors it includes.
