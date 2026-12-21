# What is not claimed

[Back to the index](../README.md)

- **Constant-time execution.** No repository proves it. Many arithmetic kernels keep the
  branch-free shape of their verified source. Each primitive repository's `docs/PORTING.md`
  lists the known exceptions; the two hybrids and the composite, which are written from their
  RFCs and port nothing, describe their own code in `docs/USAGE.md`. Examples:
  - the import of a malformed ML-KEM decapsulation key;
  - P-384's checks of a secret's validity;
  - ML-DSA's rejection sampling and hint processing.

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

## The unproved hypotheses

These are not proved. All are stated in AnTT in the repositories that use them:

- `RcbLaws`: the RCB formulas for a = −3, as transcribed, compute P-384's affine group law, in
  the specification's representation and in range, and the sum lies on the curve.
- `GroupLaws`: closure and associativity of P-384's affine addition.
- `EdwardsLaws`: RFC 8032's projective formulas compute Ed448's affine group law, completely,
  in range.

Some readings of the specifications also rest on unproved group-order facts. Examples are
[r]B = [r mod L]B in Ed448, and nG = O in P-384, which is checked by evaluation. Each
repository's `docs/CLAIMS.md` says where.
