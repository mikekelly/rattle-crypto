# What each repository proves, in brief

[Back to the index](../README.md)

Each repository's own README has the full claims table, which is authoritative where this summary
is shorter. The status words used here (proved; proved, given a named hypothesis; tested only) are
defined in [What "proved" means](PROVED.md), and the hypotheses are stated in
[What is not claimed](NOT-CLAIMED.md#the-unproved-hypotheses).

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
- **rattle-sha2.** Proved: every public function meets an AnTT transliteration of HACL*'s F*
  specification, one-shot SHA-256 for inputs of at most 2^61 − 1 bytes, and SHA-384/512 for
  every input, streaming included with its 2^64 − 1-byte limit. That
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
    spec review lists eight disclosed ECDSA departures (and six for the curve and ECDH), such as
    at most four nonce candidates.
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
