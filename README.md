# rattle-crypto

An attempt to build, in [Rattle](https://github.com/anthropics/rattle), the building blocks of
today's post-quantum hybrid cryptography for TLS and X.509: two of the three hybrid key exchanges
of RFC 10024 (X25519MLKEM768 and SecP384r1MLKEM1024; the third, SecP256r1MLKEM768, is not done)
and three composite ML-DSA signatures of RFC 10073, with the hashes, curves, ML-KEM and ML-DSA
they need. Rattle is a Rust dialect whose programs carry machine-checked proofs, checked by
its proof assistant AnTT.

Each primitive gets its own small repository, with machine-checked proofs where we could get them,
standard conformance and differential tests everywhere, and a claims table (`docs/CLAIMS.md`,
summarised in its README) that says exactly which claims are proved and which are only tested.
This repository holds no code. It is the index, and an account of what was attempted and how.

**Research code, 23 December 2026.** Nothing here has had a human cryptographic audit,
and constant-time execution is not proved anywhere. The [published revisions and open
work](docs/OPEN-WORK.md) distinguish each library's results from the versions its consumers
actually use.

## At a glance

- **All five targets are implemented and published**, in ten repositories, each ported from
  verified code where it exists (SymCrypt, HACL* via libcrux, fiat-crypto, AUCurves) and
  otherwise written from the standard.
- **The hash and X25519 libraries** prove their public functions against AnTT
  transliterations of their specifications (the twins). One-shot SHA-256 takes at most
  2^61 − 1 bytes. SHA-3, SHAKE, X25519, SHA-384/512 and HMAC-SHA-384/512 cover every
  input. Streaming SHA-256 and HMAC-SHA-256 are not ported.
- **ML-KEM-768 and ML-KEM-1024** are proved against the FIPS 203 twin, including key
  generation, encapsulation, decapsulation and key checks. The code and the twin bound
  SampleNTT at 2^64 steps. Decapsulation-key import is stricter than FIPS 203.
- **Both hybrids** prove which ML-KEM inputs, results and verdicts they use. They prove
  the classical computations, layouts and zero outputs on failure. All exchange functions
  are total. Neither hybrid proves unconditional equality of the two parties' secrets.
- **P-384 and Ed448** meet their affine specifications without group-law hypotheses.
  The composites use both proofs. For honest peers with valid P-384 scalars,
  SecP384r1MLKEM1024 proves agreement of the ECDH bytes. Agreement of the full secret
  still depends on ML-KEM recovery.
- **ML-DSA-65 and ML-DSA-87** prove both KeyGen outputs and Verify against the
  bounded FIPS 204 twin. After the context and expanded-key checks pass, both
  [signing paths](docs/CLAIMS.md#ml-dsa-and-the-composites) return the first accepted
  candidate's exact bytes or report that all 814 attempts failed. The twin can
  keep trying.
- **All three composites** prove the message representative, layouts, classical halves
  and zero signature on failure. Their use of ML-DSA's results remains tested only.
- **Interoperation:** differential tests run against OpenSSL 3.5 (Python's hashlib for the
  hashes), byte for byte where both sides are deterministic, alongside NIST ACVP and CAVP
  vectors, Wycheproof, C2SP CCTV and the RFCs' own vectors.
- **Two things are built on the libraries:** [post-quantum TLS in a Rattle
  server](#post-quantum-tls-in-a-rattle-server), and [a post-quantum ACME CA built from proved
  parts](#a-post-quantum-acme-ca-built-from-proved-parts).

These bullets are a summary. [What each repository proves](docs/CLAIMS.md) is the longer one, and
each repository's own claims table is authoritative.

## Why it is interesting

The effort began as a measurement of how fast verified Rust cryptography can be ported to
Rattle while keeping its guarantees. ML-KEM and ML-DSA both have checked known answers for their
specifications and proofs relating each public operation to its specification.
The signing proof shows why the details matter. Given the caller's message, context
and randomness, it identifies the exact signature on success. If the signer runs
out of attempts, it identifies where the specification would resume.

Each repository also plants bugs in its code and its specifications, to show what the proofs and
the tests each catch. Some planted bugs are caught by the proofs and by no test.
[The method, and how it was done](docs/METHOD.md) has the full account.

## Where to start

- **To see the strongest result:** [rattle-x25519](https://github.com/mikekelly/rattle-x25519) or
  [rattle-sha3](https://github.com/mikekelly/rattle-sha3), which are proved end to end. rattle-sha3
  was the pilot, and has no sibling dependencies.
- **To see a named hypothesis become a theorem**, compare the group laws in
  [rattle-p384](https://github.com/mikekelly/rattle-p384) and
  [rattle-ed448](https://github.com/mikekelly/rattle-ed448) with their earlier contracts.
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

The root `MODULE.bazel` chooses the pins for a build's whole dependency graph. The six
crypto repositories that pin rattle-sha3 all use `74185fa`, with the sponge proof. Both
hybrids pin rattle-mlkem at `fbf0383`. The P-384 hybrid and composite use rattle-p384
at `32cf158`, with the proved curve laws. The composite also uses rattle-ed448 at
`b549616` and rattle-mldsa at `f36032f`, before the Verify proof.
[Published revisions and open work](docs/OPEN-WORK.md) lists the commits behind the
claims and the pins in the ACME build.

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

The launcher passed issuance, denial and recovery from a dropped finalize reply on
127.0.0.1 at rattle-cat `0acbd2c` on 23 December. It checked 28, 19 and 22 items
respectively, with two socket observations from tested adapter code per case. This
[command gate](docs/OPEN-WORK.md#reviews-pins-and-acceptance-runs) used the published
TLS `0d2f9d0`, ML-DSA `4bba3e0` and HTTP/1.1 `4f92740`.
The focused reviews and passing runs leave programme-wide conformance open.

The ACME model proves twelve safety laws. The dispatcher now relates its history to the
model, preserves the launch-selected policy and ties a certificate response to its owner
and committed chain. For calls that return, PKI relates issuance to validation and
JOSE ties JWS verification to the received signing input. TLS proves AES-GCM, the
key schedule and record operations against their twins.

The gate includes [the TLS and HTTP proofs](docs/OPEN-WORK.md#tls-and-http-streams).
For both roles TLS `0d2f9d0` matches received handshake messages to the single
completion's transcript, log and secrets while the engine stays running with writes
open. HTTP/1.1 `4f92740` accounts for the unread suffix at a parse decision. Under
its stream and acknowledgement conditions it proves one dispatch of the submitted
request and one delivery of the response.

Two later proofs are outside that gate. TLS `c80d9e9` accounts for the handshake
records each side generates, including any bytes still queued at completion.
ML-DSA `77090fa` includes the exact signing proof. The
[revision history](docs/OPEN-WORK.md) distinguishes these standalone builds
from the versions the launcher used.

End-to-end composition remains a conditional paper argument. The driver still needs
to establish those HTTP conditions over TLS on one connection and preserve the same
bootstrapped dispatcher throughout its loop. The account-key association is also
[open across repositories](docs/OPEN-WORK.md#open-across-repositories).

## What "proved" means here

Rattle checks AnTT contracts against a program's intermediate representation (MIR).
A library's contracts count only once a proved Rattle program uses them. Rust or C
callers get no guarantee. Each library has a proved test driver, and the tests run on
that executable.

A proof covers the stated contract under its preconditions. A conditional proof establishes
the implication. It matters whether the build also proves its premises. Reading the twin
against a standard is a review, and running the executable on vectors is a test.
[What "proved" means here](docs/PROVED.md) explains the evidence terms, what a driver's
verdict establishes and what is trusted. The libraries use Rattle at commit `3237c1496bb7`.

## What is not claimed

- **Constant-time execution.** No repository proves it.
- **Erasure of secrets.** No repository guarantees it.
- **FIPS validation or module compliance.** These are components for building a module, not a
  module.
- **TLS or X.509.** The hybrids compute key-exchange values and secrets; framing, negotiation,
  the key schedule and the handling of randomness and private state are the caller's.
- **Full curve group orders.** The proofs establish the orders of the base points.

[What is not claimed](docs/NOT-CLAIMED.md) gives the limits in full, including the known
constant-time exceptions and the remaining conditions on the P-384 hybrid.

## How it was done

The initial ports started with verified code where it existed. Each repository records
its specification, proofs, tests and planted bugs. [The method, and how it was
done](docs/METHOD.md) describes the initial publication and subsequent proofs.

## Documentation

| Document | What it holds |
|---|---|
| [docs/CLAIMS.md](docs/CLAIMS.md) | What the ten libraries prove and what they only test |
| [docs/OPEN-WORK.md](docs/OPEN-WORK.md) | Published commits, dependency pins, gate results, open obligations and unmerged work |
| [docs/PROVED.md](docs/PROVED.md) | What a proved driver's verdict establishes, what is trusted, and how the specifications were written and checked |
| [docs/METHOD.md](docs/METHOD.md) | The eight steps followed for every repository, and how the work was done |
| [docs/NOT-CLAIMED.md](docs/NOT-CLAIMED.md) | Constant time, erasure, FIPS, TLS and X.509, and full curve orders |

Issues and corrections are welcome on the individual repositories.

## Licence

This index is under the MIT licence ([LICENSE](LICENSE)). Each repository states its own
licences and those of the code and test vectors it includes.
