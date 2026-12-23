# What each repository proves, in brief

[Back to the index](../README.md) · [Published revisions and open work](OPEN-WORK.md)

This summary covers the ten library repositories on 23 December 2026. Each library's own
`docs/CLAIMS.md` at the linked revision gives the full contracts. [What "proved" means](PROVED.md)
explains the evidence. In particular, the proofs relate the code to a specification in AnTT
(the twin). The reading of that specification against the standard is reviewed.

## Hashes and X25519

- **rattle-sha3** proves Keccak-f[1600], the six one-shot functions (SHA3-224/256/384/512
  and SHAKE128/256) and the streaming sponge against the FIPS 202 twin. Both libraries are
  total. The build also checks 23 CAVP known answers against the twin.
- **rattle-sha2** proves one-shot SHA-256 for inputs of at most 2^61 − 1 bytes, SHA-384/512
  for every input and HMAC-SHA-384/512 for every key and message. Streaming SHA-384/512
  accepts updates up to 2^64 − 1 bytes in total. The twin extends HACL*'s F* specification
  to all HMAC key lengths. Its message schedules are proved to be FIPS 180-4's.
- **rattle-x25519** proves all three public functions for every input against two AnTT
  transliterations, of HACL*'s F* specification and of RFC 7748 §5's procedure, and proves
  the two equal. `ecdh` returns false exactly when the output is all zero.

## ML-KEM and the hybrids

**rattle-mlkem** proves the public operations for both ML-KEM-768 and ML-KEM-1024 against
its FIPS 203 twin. The library is total, including the hash wrappers, sampling and K-PKE.

- `generate_*` computes KeyGen_internal for the supplied seed.
- `encapsulate_*` returns the §7.2 encapsulation-key check and, on acceptance, computes
  Encaps_internal. The equivalence of the decoder check and the modulus check is proved.
- `decapsulate_*` returns `dk_accepted` and, on acceptance, computes Decaps_internal,
  including implicit rejection. Import is stricter than §7.3. It checks the stored hash
  and also checks the coefficients of both ŝ and t̂.

The implementation and the twin stop SampleNTT after 2^64 steps, leaving any unfilled
coefficients zero. The reading against FIPS 203 assumes sampling finishes within that bound.

**rattle-x25519mlkem768** and **rattle-secp384r1mlkem1024** both pin this ML-KEM proof.
Their total `client_share`, `server_respond` and `client_finish` contracts state which ML-KEM
inputs, results and verdicts they use. The layouts, classical computations, failure
precedence, zero outputs on failure and alert mappings are proved.

- In X25519MLKEM768, `exchange` proves that keys generated in the exchange pass both
  ML-KEM checks. Each side succeeds unless its own X25519 result is all zero. The theorem
  gives each side's secret separately. Equality of the two is tested only.
- In SecP384r1MLKEM1024, all six affine clauses use the proved curve laws at P-384
  `32cf158`. For an honest exchange with valid scalars and a 48-byte client private
  scalar, `honest-affine` proves that all three calls succeed and both parties obtain
  the same 48 ECDH bytes. The complete 80-byte secrets agree if ML-KEM decapsulation
  recovers the encapsulated secret.

Neither hybrid establishes unconditional agreement. In particular, ML-KEM allows a
decryption failure.

## P-384 and Ed448

- **rattle-p384** at `32cf158` proves `RcbLaws`, `GroupLaws`, primality of p and n, and
  that G has order n. The window computes SEC 1's scalar multiple. `public_key`, `ecdh`,
  `sign`, `verify` and `verify_der` meet their projective and affine specifications for
  every input. Public-key generation succeeds for every valid scalar. ECDSA uses
  RFC 6979 nonces with HMAC-SHA-384 and strict DER. The specification allows at most
  four nonce candidates.
- **rattle-ed448** at `b549616` proves `EdwardsLaws`, associativity, the interpretation of
  scalar multiplication as repeated addition and that B has order L. `public_key`, `sign`
  and `verify` compute the projective and affine specifications for every input, using
  rattle-sha3's proved SHAKE256.

Both libraries are total. The [orders of the full curve groups](NOT-CLAIMED.md#curve-orders)
remain open.

## ML-DSA and the composites

**rattle-mldsa** at [`eac8947`](https://github.com/mikekelly/rattle-mldsa/blob/eac8947830fab2b43ca2c3da35cb9355e585bef8/docs/CLAIMS.md)
proves total Verify and Verify_internal for ML-DSA-65 and ML-DSA-87 against the
FIPS 204 twin. The public contracts cover every fixed-size verification key
and signature and every byte message and context. `Ok` corresponds to true,
`VerificationContextTooLongError` to ⊥ and every other error to false. SampleInBall
and RejNTTPoly use the twin's 2^64-pass bound.

The proof composes the arithmetic, both transforms, SHAKE, ExpandA, signature
decoding, norm checks, the message representative μ, `compute_w_approx` and UseHint.
Verification establishes the coefficient bounds of ±(q − 1)/2 needed for the
twin's norm and proves that the hint array starts at zero. At the earlier CAT pin `eac8947`,
whole-function agreement for KeyGen and Sign was tested only.

**Key generation and signing.** [`4bba3e0`](https://github.com/mikekelly/rattle-mldsa/blob/4bba3e01f55173e9b1780b80059f7ec7afe050ac/docs/CLAIMS.md)
passed the linked driver verdict and both test suites. The following
contracts hold for both parameter sets.

- For every 32-byte seed, `generate_key_pair` writes both byte strings of the bounded
  KeyGen_internal twin (Algorithm 6), independently of the initial buffers. This includes
  the zero tail if RejBoundedPoly exhausts its 2^64-byte budget.
- `sign` uses the supplied signing key. `sign_from_seed` applies the same
  [policy](https://github.com/mikekelly/rattle-mldsa/blob/4bba3e01f55173e9b1780b80059f7ec7afe050ac/mldsa/specs/Lib.antt)
  to the signing key from KeyGen_internal. Contexts longer than 255 bytes give
  `ContextTooLongError` first. Otherwise `InvalidSigningKey` occurs exactly when the
  twin's skDecode gives s₁ or s₂ with infinity norm above η. In range, either success
  or `RejectionSamplingError` is allowed.
- Both signing paths zero the signature on every error. Success gives the twin's
  sigEncode of some c̃, z and h with the specified outer lengths, ‖z‖∞ < γ₁ − β
  and binary hints with at most ω ones. This clause does not fix each inner row's
  length or identify the candidate for the message and randomness.
- The [internal contracts](https://github.com/mikekelly/rattle-mldsa/blob/4bba3e01f55173e9b1780b80059f7ec7afe050ac/docs/PROOFS.md#signing-from-a-key-or-seed)
  cover termination, signing setup, ExpandMask and its transform, the mask and
  challenge products, decomposition and conditional MakeHint. Attempt i starts
  at counter iℓ, counting from zero, for at most 814 attempts.

Agreement with Sign and Sign_internal remains open. See [the signing limits](NOT-CLAIMED.md#ml-dsa-signing).

**rattle-composite-mldsa** proves, for calls that return, the message representative M′,
pre-hash, key and signature layouts and classical computations for all three algorithms.
The `affine` clauses use the proved curve laws at the two revisions above. The proofs
cover the variable-length DER signature, refusal of contexts longer than 255 octets
and zero signatures on failure. Both directions of the 64-octet ECPrivateKey encoding
are proved. Reading an encoding recovers the scalar bytes, and re-encoding the bytes
from any successful read reproduces the entire input.

The contracts specify ML-DSA values of the right sizes without identifying the actual
values. Correct propagation of ML-DSA results and verdicts is **tested only**, on RFC
10073 Appendix E vectors and against composites built from OpenSSL's primitives. The
composite pins rattle-mldsa at `f36032f`. Its own `public_key`, `sign` and `verify`
have no termination proof.
