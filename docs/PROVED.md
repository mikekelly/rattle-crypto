# What "proved" means here

[Back to the index](../README.md)

Rattle is a verified Rust-like language. Contracts are written in AnTT, a proof assistant, and
proved of the program's MIR. A library's contracts count only once a proved Rattle program uses
them; Rust or C callers get no guarantee. So every repository has a test driver that is itself
a proved Rattle program. Its verdict establishes three things for every input:
- the driver has no undefined behavior;
- every call it makes meets the called function's contract;
- by Rattle's backend theorem, every fair run of its executable corresponds to a fair run of
  its MIR.

That theorem leaves out the runtime's own memory, thread and waiting system calls. It allows an
abort for lack of a resource, such as stack, at any call, and a killed process. What the driver
prints in answer to a request has no contract: the tests check it, on that same executable.

Rattle's [threat model](https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/rattle/docs/THREAT_MODEL.md)
describes the trusted base and known limitations at the compiler revision used here,
`3237c1496bb7`. In particular, the guarantees depend on

- AnTT's kernel, elaborator, cache and interface, including native arithmetic used in the proofs,
- the front end's translation to MIR and reading of the contracts,
- the definitions of MIR semantics and program logic, the theorem statements and standard
  library contracts,
- the x86-64-v3 and Linux models and their assumptions about the machine,
- the compiler driver, compiler executable, bootstrap and linked libraries, and
- Bazel, build rules, caches, SHA-256 and the producers of any prechecked proofs.

AnTT checks the proof generator's output. A `prove!` check in the code does not become an
exported theorem.

A proof is only as good as the specification it is against. Each of the primitive repositories
has a specification in AnTT, called the twin:
- It is transliterated from the upstream verified specification where one exists (SymCrypt's
  Lean, HACL*'s F*), and otherwise written from the standard.
- It is read against the standard in `docs/SPEC-REVIEW.md`.
- It is checked against published test vectors by theorems that AnTT's kernel evaluates.

The ML-KEM and ML-DSA twins bound the standards' unbounded loops by 2^64 steps, which those
reviews document. The [ML-DSA signers](CLAIMS.md#ml-dsa-and-the-composites) impose
a separate 814-attempt limit and a check on the expanded key.

The two hybrids and the composite instead specify the composition over their
components' results, in `specs/Lib.antt`, which `docs/DESIGN.md` reads against the RFC. RFC
10024 publishes no hybrid vectors, so the hybrids are tested on vectors assembled from their
components' and against OpenSSL; the composite is tested on RFC 10073's Appendix E vectors and
against OpenSSL.

## Evidence terms

| Status | Meaning |
|---|---|
| **Proved** | AnTT checks the claim under its preconditions. For a library contract, a proved driver links the library. A partial function's postcondition applies when it returns. |
| **Proved, given a named hypothesis** | AnTT checks the implication. Check the build's pins to see whether it also establishes the premise. |
| **Reviewed** | A reading against the standard, twin or stated requirement at a particular revision. |
| **Tested only** | Evidence from running the executable, for example on published vectors or against an independent implementation. |
| **Open** | A planned claim still lacks the required evidence. |

The repositories also distinguish mechanical checks such as comparing a port with its
source and properties they do not claim. [Published revisions and open work](OPEN-WORK.md)
records where a consumer uses an earlier proof or a review covers an earlier revision.
