# The method, and how it was done

[Back to the index](../README.md)

## The method

The original library ports followed eight steps.

1. **Start from verified code where it exists.** Use SymCrypt's Lean-verified Rust, HACL*'s
   F*-generated Rust (via Cryspen's libcrux), or fiat-crypto's Coq-generated field arithmetic.
   For P-384, use the complete formulas of Renes, Costello and Batina extracted from Rocq by
   AUCurves. Otherwise, write from the standard.
2. **Write the twin**, review it against the standard, and prove published vectors against it.
3. **Port function by function.** Keep the source's structure where practical, and list every
   change to ported code in `docs/PORTING.md`, including any place where an upstream
   assertion or invariant is carried over in a weaker form. Where possible, check the
   port against the original with a script.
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

## How it was done

It began as a pilot, rattle-sha3, to measure how fast verified Rust cryptography can be ported
to Rattle while keeping its guarantees. After the pilot, the other repositories were developed
in one overnight session on 20 December 2026, several in parallel. Each took roughly one to
three hours from its first commit to publication.

Claude (Anthropic) agents in Claude Code wrote the initial code, proofs, tests and
documentation, directed by Mike Kelly. GPT-6.3 Astra (OpenAI) performed the independent
reviews through the Codex CLI in a read-only sandbox. Those reviews covered specific
revisions. Later changes need their own review.

The initial ports left several gaps. The SHA-3 sponge proof followed the pilot. On
21 December the ML-KEM public operations and the two hybrids gained contracts against
the ML-KEM twin. P-384 and Ed448 proved the group laws that had been hypotheses. The
composite adopted both proofs. ML-DSA gained proofs of many pieces of Verify.

On 23 December ML-DSA gained proofs of verification, both KeyGen outputs and
the signing policy for both parameter sets. A later proof identified the exact
signature under that policy and the 814-attempt limit. The P-384 hybrid
adopted the proved curve laws and established agreement of the ECDH bytes
in an honest exchange with valid scalars. The composite proved that every
accepted ECPrivateKey is an encoder output. See [the revisions and remaining
work](OPEN-WORK.md).

Issues and corrections are welcome on the individual repositories.
