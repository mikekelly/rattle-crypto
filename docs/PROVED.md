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
says what is trusted:
- the Rattle compiler, runtime and program logic;
- AnTT's kernel, elaborator, caches and native arithmetic;
- the bootstrap and the build;
- the x86-64 Linux machine model;
- the specifications themselves.

All repositories build with Rattle at commit `3237c1496bb7`.

A proof is only as good as the specification it is against. Each of the primitive repositories
has a specification in AnTT, called the twin:
- It is transliterated from the upstream verified specification where one exists (SymCrypt's
  Lean, HACL*'s F*), and otherwise written from the standard.
- It is read against the standard in `docs/SPEC-REVIEW.md`.
- It is checked against published test vectors by theorems that AnTT's kernel evaluates.

The ML-KEM and ML-DSA twins bound the standards' unbounded loops by 2^64 steps, which those
reviews document. The two hybrids and the composite instead specify the composition over their
components' results, in `specs/Lib.antt`, which `docs/DESIGN.md` reads against the RFC. RFC
10024 publishes no hybrid vectors, so the hybrids are tested on vectors assembled from their
components' and against OpenSSL; the composite is tested on RFC 10073's Appendix E vectors and
against OpenSSL.

Functional claims are of three kinds. Each holds for every input that meets the contract's
preconditions:
- **Proved**: AnTT checks it.
- **Proved, given a named hypothesis**: AnTT checks the implication. The hypothesis is stated
  precisely and backed by numerical evidence (for P-384's, also an independent review's checks),
  but not proved.
- **Tested only**: checked on test vectors and against another implementation, not proved.

The claims tables (each repository's `docs/CLAIMS.md`) also mark what was reviewed, what was
checked mechanically, and what is not claimed.
