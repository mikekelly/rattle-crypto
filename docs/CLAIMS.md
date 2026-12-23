# What each repository proves, in brief

[Back to the index](../README.md) · [Published revisions and open work](OPEN-WORK.md)

This summary covers the ten library repositories on 21 December 2026. Each library's own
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
- In SecP384r1MLKEM1024, `honest-exchange` assumes P-384 accepts the secrets, produces the
  expected public keys and both ECDHs succeed. `honest-agreement` assumes agreement of
  both components. The projective P-384 clauses are unconditional. At the hybrid's P-384
  pin `86aa436`, the affine clauses require `RcbLaws` and reading the window as SEC 1's
  scalar multiplication also requires `GroupLaws`.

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

**rattle-mldsa** proves parts of its implementation against the FIPS 204 twin for
ML-DSA-65 and ML-DSA-87. Under the stated preconditions the proofs cover modular
arithmetic, rounding, norm checks, pointwise products, both transforms, SHAKE and XOF
squeezes, SampleInBall, RejNTTPoly and ExpandA.
Verify's message representative μ, `compute_w_approx` and vector UseHint are proved.
So are pkEncode, decoding t1, s1 and s2, and the signature codecs including hints.

- The norm checks compare the stored integers exactly. Their interpretation as the
  twin's norm requires coefficients within ±(q − 1)/2. Signing's proved bounds are
  wider. The signature encoder and hint decoder assume an initially zero hint section
  or array, established by inspection.
- The s1 and s2 range check is proved. Signing's use of the check is reviewed and tested.
  MakeHint, RejBoundedPoly, ExpandMask and the complete signing-key codecs still lack
  functional contracts.
- KeyGen, Sign and Verify as wholes are **tested only**, including byte-for-byte comparison
  with OpenSSL for deterministic and hedged signing. SampleInBall and RejNTTPoly are total
  with the twin's 2^64-pass bound. RejBoundedPoly remains unbounded. The eight public
  functions are panic-free but have no termination proof.

**rattle-composite-mldsa** proves, for calls that return, the message representative M′,
pre-hash, key and signature layouts and classical computations for all three algorithms.
The `affine` clauses use the proved curve laws at the two revisions above. The proofs
cover the variable-length DER signature, reading back the 64-octet ECPrivateKey encoding,
refusal of contexts longer than 255 octets and zero signatures on failure.

- Inspection and tests cover the converse, that the private-key reader accepts only
  encoder outputs.
- The contracts allow some ML-DSA values of the right sizes. The values and verdict
  reaching the outputs correctly are **tested only**, on RFC 10073 Appendix E vectors
  and against composites built from OpenSSL's primitives. The composite pins rattle-mldsa
  at `f36032f`. Its own `public_key`, `sign` and `verify` have no termination proof.
