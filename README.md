# rattle-crypto

An attempt to build, in [Rattle](https://github.com/anthropics/rattle), every building block of
today's post-quantum hybrid cryptography for TLS and X.509. Each primitive is its own small
public repository, with machine-checked proofs where we could get them, standard conformance
and interoperability tests everywhere, and a README that says exactly which claims are proved
and which are only tested. This repository holds no code. It is the index, and an account of
what was attempted and how.

**Status, 20 December 2026: research code.** Nothing here has had a human cryptographic audit,
constant-time execution is not proved anywhere, and several proofs rest on stated, unproved
hypotheses (listed below). Read each repository's README before relying on any of it.

## The targets

| Target | Standard | What it needs | Status |
|---|---|---|---|
| X25519MLKEM768 | [RFC 10024](https://www.rfc-editor.org/rfc/rfc10024.html) §4, TLS 1.3 NamedGroup 0x11EC | ML-KEM-768, X25519, SHA-3 | **Published** |
| SecP384r1MLKEM1024 | RFC 10024 §4, NamedGroup 0x11ED | ML-KEM-1024, P-384 ECDH, SHA-3 | **Published** |
| MLDSA65-ECDSA-P384-SHA512 | [RFC 10073](https://www.rfc-editor.org/rfc/rfc10073.html) composite signatures | ML-DSA-65, ECDSA P-384 with SHA-384, SHA-512 | Components in progress |
| MLDSA87-ECDSA-P384-SHA512 | RFC 10073 | ML-DSA-87, ECDSA P-384 with SHA-384, SHA-512 | Components in progress |
| MLDSA87-Ed448-SHAKE256 | RFC 10073 | ML-DSA-87, Ed448, SHAKE256 | Components in progress |

## The repositories

| Repository | What | Ported from | Proved, in brief | Rests on (not proved) |
|---|---|---|---|---|
| [rattle-sha3](https://github.com/mikekelly/rattle-sha3) | SHA-3 and SHAKE (FIPS 202) | Microsoft SymCrypt's Lean-verified Rust | Keccak-f[1600] equals FIPS 202's KECCAK-f on every state; no panic or overflow anywhere | The sponge (padding, absorbing, squeezing) is tested only; its proof is in progress |
| [rattle-mlkem](https://github.com/mikekelly/rattle-mlkem) | ML-KEM-768 and ML-KEM-1024 (FIPS 203) | SymCrypt's Lean-verified Rust | 28 arithmetic, NTT, sampling, codec and linear-algebra kernels equal a FIPS 203 specification; no panic or overflow | Key generation, encapsulation and decapsulation as wholes are tested only; SampleNTT's loop bound is not proved |
| [rattle-x25519](https://github.com/mikekelly/rattle-x25519) | X25519 (RFC 7748) | HACL*'s Curve25519_51, as libcrux ships it | End to end: every exported function equals both HACL*'s F* specification and RFC 7748 §5 as written, for every input | Nothing beyond the trusted base |
| [rattle-x25519mlkem768](https://github.com/mikekelly/rattle-x25519mlkem768) | The X25519MLKEM768 hybrid | Written here from RFC 10024 | Share and secret layout, the X25519 halves, every outcome and alert, zeroed outputs on failure | The ML-KEM halves inherit rattle-mlkem's tested-only status |
| [rattle-sha2](https://github.com/mikekelly/rattle-sha2) | SHA-384, SHA-512, HMAC (FIPS 180-4, RFC 2104) | HACL*'s SHA-2 and HMAC, as libcrux ships them | Every function, streaming included, equals HACL*'s F* specification for every input; its message schedule shown to be FIPS 180-4's | Nothing beyond the trusted base |
| [rattle-p384](https://github.com/mikekelly/rattle-p384) | P-384 ECDH (SP 800-56A, SEC 1); ECDSA in progress | fiat-crypto's field, AUCurves' Rocq-extracted RCB formulas | Validation, encodings and scalar multiplication equal a specification of the code's projective formulas, for every input | Equality with the affine specification rests on `RcbLaws`; reading its window as SEC 1's dQ rests on `GroupLaws` |
| [rattle-secp384r1mlkem1024](https://github.com/mikekelly/rattle-secp384r1mlkem1024) | The SecP384r1MLKEM1024 hybrid | Written here from RFC 10024 | Layout, the P-384 halves, every outcome and alert, zeroed outputs on failure | As rattle-p384 and rattle-mlkem |
| [rattle-ed448](https://github.com/mikekelly/rattle-ed448) | Ed448 (RFC 8032 §5.2) | fiat-crypto's field; the rest written here from RFC 8032 | `public_key`, `sign` and `verify` equal a projective, lane-level specification for every input | Equality with the RFC's affine specification rests on `EdwardsLaws` and `ShakeLanes` |
| rattle-mldsa (not yet published) | ML-DSA-65 and ML-DSA-87 (FIPS 204) | libcrux-ml-dsa 0.0.13, portable | No panic or overflow (the rejection samplers are `#[partial]`, with no proved loop bound); the signing loop is bounded at 814 attempts; the arithmetic and rounding kernels, the public-key and signature encodings (hints included) and the NTT-domain products equal a FIPS 204 specification | Key generation, signing and verification as wholes, the NTT, MakeHint and the samplers are tested only; under independent review |

Composite signatures (RFC 10073) will follow once ML-DSA and ECDSA P-384 are published.

```mermaid
graph LR
  sha3[rattle-sha3] --> mlkem[rattle-mlkem]
  sha3 --> ed448[rattle-ed448]
  sha3 --> mldsa[rattle-mldsa]
  mlkem --> x768[rattle-x25519mlkem768]
  x25519[rattle-x25519] --> x768
  mlkem --> s1024[rattle-secp384r1mlkem1024]
  p384[rattle-p384] --> s1024
  sha2[rattle-sha2] -.-> p384
  mldsa -.-> comp[composite signatures]
  p384 -.-> comp
  ed448 -.-> comp
  sha2 -.-> comp
```

Dashed edges are in progress. Each repository pins its dependencies to published commits.

## What "proved" means here

Rattle is a verified Rust-like language. Contracts are written in AnTT, a proof assistant, and
proved of the program's MIR. A library's contracts count once a proved program uses them, so
every repository has a test driver that is itself a proved Rattle program. The driver's
verdict covers it and everything it calls. Rattle's backend theorem then says that every fair
run of the driver's executable corresponds to a fair run of that MIR, unless the process is
killed or runs out of a resource. The tests run on that executable. See Rattle's
[threat model](https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/rattle/docs/THREAT_MODEL.md)
for what is trusted: the Rattle compiler and runtime, AnTT's kernel, and the specifications
themselves. All repositories build with Rattle at commit `3237c1496bb7`.

A proof is only as good as the specification it is against. So each repository has a
specification written in AnTT, called the twin. It is transliterated from the upstream verified
specification where one exists (SymCrypt's Lean, HACL*'s F*), and otherwise written from the
standard. It is read line by line against the standard in `docs/SPEC-REVIEW.md`, and checked
against published test vectors by theorems that AnTT's kernel evaluates.

Every claim in every README is one of three kinds:

- **Proved**: AnTT checks it, for every input.
- **Proved, given a named hypothesis**: the implication is checked, and the hypothesis is
  stated precisely, not proved, and backed by evidence such as numerical checks and an
  independent review.
- **Tested only**: checked on test vectors and against another implementation, not proved.

## The method

The same steps for every repository:

1. **Start from verified code where it exists.** Use SymCrypt's Lean-verified Rust, HACL*'s
   F*-generated Rust (via Cryspen's libcrux), or fiat-crypto's Coq-generated field arithmetic.
   For P-384, use the RCB complete formulas extracted from Rocq by AUCurves. Otherwise write from
   the standard.
2. **Write the twin**, review it against the standard, and prove published vectors against it.
3. **Port function by function**, keeping names and comments, and list every change in
   `docs/PORTING.md`. Where possible, a script checks the port against the original mechanically.
4. **Prove.** Every library is `#![total]` or says why not: no panic, no overflow, every index in
   bounds, every loop terminates. Then prove functional contracts against the twin as far as
   was tractable. Contracts are never weakened to get a pass. No axioms, no `unproved`
   declarations, no raised proof limits.
5. **Test the proved driver.** Tests use NIST ACVP and CAVP vectors, Wycheproof, C2SP CCTV, the
   RFCs' own vectors, and protocol tests of the driver. Interoperability tests run against
   OpenSSL 3.5, comparing outputs byte for byte where both sides are deterministic.
6. **Plant bugs** in the code and the specifications, to show that each proof and each test
   suite can fail.
7. **Get an independent adversarial review** of each repository, by a model from a different
   family, run read-only. Fix its findings before publication.
8. **Publish**, with the README stating precisely what is proved and what is only tested.

## What is not claimed

- **Constant-time execution.** No repository proves it. Secret-dependent code keeps the
  branch-free shape of its verified source, and some binaries were checked by reading the
  disassembly, but no secret-tracking tool such as Valgrind was run.
- **Erasure of secrets.** No repository guarantees it. The libraries leave copies of secrets on
  the stack, and do not wipe the caller's buffers.
- **FIPS validation or module compliance.** These are deterministic primitives that take their
  randomness from the caller (FIPS 203's and FIPS 204's internal interfaces). They are components
  for building a module, not a module.
- **TLS or X.509.** The hybrids compute key-exchange values and secrets. Framing, negotiation,
  alerts on the wire and the key schedule are the caller's.
- **The unproved hypotheses**, all stated in AnTT in the repositories that use them:
  - `RcbLaws`: the RCB formulas, as transcribed, compute the affine group law of P-384, in
    range, with closure.
  - `GroupLaws`: closure and associativity of P-384's affine addition.
  - `EdwardsLaws`: RFC 8032's projective formulas compute Ed448's affine group law, completely,
    in range.
  - `ShakeLanes`: Ed448's own lane-level sponge is FIPS 202's SHAKE256. It is to be discharged
    once rattle-sha3's sponge proof lands.

## How it was done

It began as a pilot, rattle-sha3, to measure how fast verified Rust cryptography can be ported
to Rattle while keeping its guarantees. After the pilot, the other repositories were built in
one overnight session on 20 December 2026, several in parallel. Each took roughly one to three
hours from its first commit to publication.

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
  remainder is tested, and marked as tested only (the top level of ML-KEM, and the SHA-3
  sponge).

Issues and corrections are welcome on the individual repositories.

## Licence

This index is under the MIT licence ([LICENSE](LICENSE)). Each repository states its own
licences and those of the code and test vectors it includes.
