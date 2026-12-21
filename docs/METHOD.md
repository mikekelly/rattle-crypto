# The method, and how it was done

[Back to the index](../README.md)

## The method

The same steps for every repository:

1. **Start from verified code where it exists.** Use SymCrypt's Lean-verified Rust, HACL*'s
   F*-generated Rust (via Cryspen's libcrux), or fiat-crypto's Coq-generated field arithmetic.
   For P-384, use the complete formulas of Renes, Costello and Batina extracted from Rocq by
   AUCurves. Otherwise, write from the standard.
2. **Write the twin**, review it against the standard, and prove published vectors against it.
3. **Port function by function.** Keep the source's structure where practical, and list every
   change in `docs/PORTING.md`, including any place where an upstream assertion or invariant is
   carried over in a weaker form. Where possible, a script checks the port against the
   original mechanically.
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
  remainder is tested, and marked as tested only (the top level of ML-KEM). The SHA-3 sponge
  was in this group until it was proved later the same day.

Issues and corrections are welcome on the individual repositories.
