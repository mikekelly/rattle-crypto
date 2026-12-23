# What is not claimed

[Back to the index](../README.md)

- **Constant-time execution.** No repository proves it. Many arithmetic kernels keep the
  branch-free shape of their verified source. Each primitive repository's `docs/PORTING.md`
  lists the known exceptions; the two hybrids and the composite, which are written from their
  RFCs and port nothing, describe their own code in `docs/USAGE.md`. Examples:
  - the import of a malformed ML-KEM decapsulation key;
  - P-384's checks of a secret's validity;
  - ML-DSA's expanded-key check, rejection sampling and hint processing.

  Machine code was inspected only selectively, and no secret-tracking tool such as Valgrind was
  run.
- **Erasure of secrets.** No repository guarantees it. The libraries leave copies of secrets on
  the stack. Where code does wipe, the wipes are ordinary stores that nothing proves to survive
  compilation: rattle-sha3 and rattle-mlkem keep SymCrypt's wipes as such loops, and rattle-ed448
  has rattle-sha3 wipe the Keccak state of its two hashes. Several functions are proved to leave
  their outputs all zero when they fail (the hybrids' outputs, the composite's signature,
  rattle-x25519's and rattle-p384's ECDH, and signing in rattle-p384 and rattle-ed448); that is
  a statement about the outputs, not an erasure of secrets.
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

## ML-DSA signing

The [signers](CLAIMS.md#ml-dsa-and-the-composites) check the decoded s₁ and s₂
coefficients before trying any candidate. FIPS 204 does not require that check.
For keys it rejects, the library makes no claim about the signature the twin
might produce. A well-formed signature alone does not establish that it verifies.

The implementation stops after 814 attempts. The twin can still succeed in
its remaining 2^64 − 814 attempts. The [proof](https://github.com/mikekelly/rattle-mldsa/blob/77090fabb5f802b8620b78996882753040fd51d3/docs/PROOFS.md#what-is-not-proved)
gives neither a guarantee of success nor a probability bound. Reading the
bounded twin against FIPS 204 still assumes the standard's unbounded loops
finish within the twin's bounds.

## ACME composition

The [TLS and HTTP/1.1 proofs](OPEN-WORK.md#tls-and-http-streams) concern runs of
their own step contracts. TLS accounts for acknowledged and queued handshake
bytes at `c80d9e9`. Physical delivery, output discarded on failure, an exact
twin of `step` and the concrete driver's event order on one connection remain
outside that proof. These library results leave the assumptions and implication
labels emitted at the CAT gate unchanged.

## Curve orders

**P-384.** At `32cf158` the projective formulas compute the affine law (`RcbLaws`), and
closure and associativity (`GroupLaws`) justify the window method as SEC 1's scalar
multiplication. The proofs include nG = O and the order of G. The full group order n is
still open. Consequently the ECDH contract still allows a failure if multiplying a valid
peer point by a valid private scalar gives the point at infinity.

**Ed448.** At `b549616`, `EdwardsLaws` establishes the complete projective formulas for
points on the curve, including closure, representation and bounds. The proofs also cover
associativity, [r]B = [r mod L]B and B's order L. The full group order 4L is still open.
The twin uses RFC 8032 §5.2.7's verification equation with unreduced k. Its equivalence to
Appendix A's equation for every decoded public point remains open.

The composite uses both revisions. The [P-384 hybrid](OPEN-WORK.md#library-revisions)
also uses `32cf158`. Its ECDH success and agreement proof covers the public keys
generated in an honest exchange with valid scalars. Agreement of the full hybrid
secret still assumes ML-KEM recovery.
