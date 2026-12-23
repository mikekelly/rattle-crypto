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

**rattle-mldsa** at [`77090fa`](https://github.com/mikekelly/rattle-mldsa/blob/77090fabb5f802b8620b78996882753040fd51d3/docs/CLAIMS.md)
proves totality for ML-DSA-65 and ML-DSA-87. Its contracts use the bounded FIPS 204 twin.

**Verification.** The proof covers Verify and Verify_internal. The public Verify
contract covers every verification key and signature of the prescribed sizes and
every byte message and context.
`Ok` corresponds to true, `VerificationContextTooLongError` to ⊥ and every other
error to false. SampleInBall and RejNTTPoly use the twin's 2^64-pass bound.

The proof composes the arithmetic, both transforms, SHAKE, ExpandA, signature
decoding, norm checks, the message representative μ, `compute_w_approx` and UseHint.
Verification establishes the coefficient bounds of ±(q − 1)/2 needed for the
twin's norm and proves that the hint array starts at zero.

**Key generation.** For every 32-byte seed, `generate_key_pair` writes both byte
strings of KeyGen_internal (Algorithm 6), independently of the initial buffers.
This includes the zero tail if RejBoundedPoly exhausts its 2^64-byte budget.

**Signing.** `sign` uses the supplied expanded key. `sign_from_seed` uses the
signing key from KeyGen_internal.
[Every generated key passes](https://github.com/mikekelly/rattle-mldsa/blob/5e0d88b5c39bbae434aeb791908c11a0920e0ad0/docs/PROOFS.md#why-a-generated-signing-key-always-passes)
the expanded-key check, so the invalid-key case below is possible only for a
supplied expanded key. For either path the
[public contracts](https://github.com/mikekelly/rattle-mldsa/blob/77090fabb5f802b8620b78996882753040fd51d3/docs/PROOFS.md#signing-from-a-key-or-seed)
determine the outcome for the caller's message, context and randomness.
Every error leaves the signature buffer all zero.

| Condition, checked in order | Result |
|---|---|
| The context exceeds 255 bytes | `ContextTooLongError`. The twin's Sign returns ⊥. |
| The twin's skDecode gives a coefficient of s₁ or s₂ outside [−η, η] | `InvalidSigningKey` before the first attempt. |
| A candidate succeeds in the first 814 attempts | `Ok` with the exact bytes of Sign's first accepted candidate. |
| All 814 attempts fail | `RejectionSamplingError`. Sign's result equals the continuation at counter 814ℓ with 2^64 − 814 attempts left. |

The proof derives the β bound on cs₂ and matches the second rejection test to
Algorithm 7's r₀ test. It relates the optimized loop to Sign_internal, starting
attempt i at counter iℓ from i = 0. Successful encodings have ‖z‖∞ < γ₁ − β and
binary hints with at most ω ones. See [the signing limits](NOT-CLAIMED.md#ml-dsa-signing).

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
