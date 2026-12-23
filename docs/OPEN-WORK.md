# Published revisions and open work

[Back to the index](../README.md) · [Library claims](CLAIMS.md) · [Evidence terms](PROVED.md)

This 23 December 2026 index updates the [21 December snapshot](https://github.com/mikekelly/rattle-crypto/blob/dc8860e9cd1b6d2347a055e2535dcd850477d671/docs/OPEN-WORK.md)
of the roadmap merge. The tables link each claim to the revision that made it. A
consumer's root `MODULE.bazel` decides the revisions for its whole build, even where an
intermediate library pins a different version. The [command gate](#reviews-pins-and-acceptance-runs)
at rattle-cat `b16d102` used TLS `567e629`, HTTP/1.1 `4f92740` and ML-DSA
`5e0d88b`. Earlier gates used the pins recorded with each run.

## Library revisions

| Library and revision | What to carry forward |
|---|---|
| [rattle-sha3 `745f759`](https://github.com/mikekelly/rattle-sha3/blob/745f7592404bb44cf12e1ea9e576c299af7a7482/docs/CLAIMS.md) | The 23 known answers are now a Bazel target. All six crypto repositories that pin SHA-3 use `74185fa`, which already has the sponge proof. |
| [rattle-sha2 `70a0029`](https://github.com/mikekelly/rattle-sha2/blob/70a002959287cd83a1b39a1c555673dd54606d7e/docs/CLAIMS.md) | The one-shot SHA-256 length bound still applies. P-384 uses `917a2f2`. Streaming SHA-256 and HMAC-SHA-256 are outside this port. |
| [rattle-x25519 `ea26aec`](https://github.com/mikekelly/rattle-x25519/blob/ea26aec2742b2e7912277d69ffac4de0197cc6a7/docs/CLAIMS.md) | The two specifications agree for every input. The hybrid pins `4999802`. Equality of the peers' secrets is a separate claim. |
| [rattle-mlkem `fbf0383`](https://github.com/mikekelly/rattle-mlkem/blob/fbf0383b2637807169bbbc6c19354f45c2ae088e/docs/CLAIMS.md) | Both hybrids use this total implementation. Keep the SampleNTT bound and stricter decapsulation-key import policy in downstream claims. |
| [rattle-x25519mlkem768 `c8c8d2d`](https://github.com/mikekelly/rattle-x25519mlkem768/blob/c8c8d2d246a15495bbecc78ee3558d9aa4800c10/docs/CLAIMS.md) | The three exchange functions use the ML-KEM twin. The CAT gate includes this revision. The standalone TLS build pins an earlier hybrid. |
| [rattle-secp384r1mlkem1024 `1fc2ead`](https://github.com/mikekelly/rattle-secp384r1mlkem1024/blob/1fc2ead683eeee1d92b0c7f8ac7adf8d1e97f6e3/docs/CLAIMS.md) | All six affine clauses use the proved P-384 laws at `32cf158`. For honest peers with valid scalars, `honest-affine` establishes all three successes and the same ECDH bytes. Full agreement assumes ML-KEM recovery. |
| [rattle-p384 `32cf158`](https://github.com/mikekelly/rattle-p384/blob/32cf15836bdecb335224cd28ae69063468d3188a/docs/CLAIMS.md) | The order of G is proved. The group order remains open, as does proving that ECDH never reaches the point at infinity on valid inputs. |
| [rattle-ed448 `b549616`](https://github.com/mikekelly/rattle-ed448/blob/b54961643988ccb9aed80e916afd2c6ebfd58cb1/docs/CLAIMS.md) | The order of B is proved. The group order and the link between the two RFC verification equations remain open. |
| [rattle-mldsa `77090fa`](https://github.com/mikekelly/rattle-mldsa/blob/77090fabb5f802b8620b78996882753040fd51d3/docs/CLAIMS.md) | Both parameter sets have total KeyGen_internal and Verify proofs against the bounded FIPS 204 twin. The signing proofs cover the first 814 attempts after the context and expanded-key checks. |
| [rattle-composite-mldsa `e522472`](https://github.com/mikekelly/rattle-composite-mldsa/blob/e522472fa2a2a951faf7e86b272c66bab3fda564/docs/CLAIMS.md) | Both classical halves use the proved affine contracts. The 64-octet ECPrivateKey encoding is proved in both directions. The contracts quantify over ML-DSA outputs of the right sizes without identifying the actual results. The ML-DSA pin is `f36032f`. |

### ML-DSA key generation and signing

The [exact signing proof](https://github.com/mikekelly/rattle-mldsa/commit/7a6280f45b4b9fb3bb310567023669ebbaf65aff)
in `77090fa` identifies the first accepted candidate for the caller's message,
context and randomness. After the checks pass, both paths give Sign's bytes on
success and report exhaustion exactly when all 814 attempts fail. The
[twin can continue](NOT-CLAIMED.md#ml-dsa-signing). All eight targets built,
the driver hash was unchanged from `4bba3e0`, and all 983 vector checks and
1,050 OpenSSL interoperability checks passed.

[The generated-key proof](https://github.com/mikekelly/rattle-mldsa/blob/5e0d88b5c39bbae434aeb791908c11a0920e0ad0/docs/PROOFS.md#why-a-generated-signing-key-always-passes)
at `5e0d88b` excludes `InvalidSigningKey` from seed-based signing for every
seed, including the error sampler's exhaustion case. All eight targets and
both driver suites passed again. The exact signing suite now has 24 negative
checks.

For both parameter sets this establishes the library part of H-MLDSA-SIGN
for a successful `sign_from_seed` with empty context. The
[public contracts](CLAIMS.md#ml-dsa-and-the-composites) also cover the library
parts of H-MLDSA-KEYGEN and H-MLDSA-VERIFY against the bounded twin.
The shared wrappers and composite still need to relate their results to the
primitive under the pins of their respective builds.

**Earlier CAT pins.** [`eac8947`](https://github.com/mikekelly/rattle-mldsa/blob/eac8947830fab2b43ca2c3da35cb9355e585bef8/docs/CLAIMS.md)
proved Verify and Verify_internal. [`4bba3e0`](https://github.com/mikekelly/rattle-mldsa/blob/4bba3e01f55173e9b1780b80059f7ec7afe050ac/docs/CLAIMS.md)
added both KeyGen outputs and the signing policy and output contracts, leaving
candidate selection open at that pin. The [linked build](https://github.com/mikekelly/rattle-mldsa/blob/cfbd65149b4e35d731afe35c3e799eb6fb7a4010/docs/REPRODUCING.md#integrated-keygen-and-signing-build)
passed all eight targets, 983 driver checks and 1,050 OpenSSL interoperability
checks. All 43 mutation probes were rejected.

## ACME revisions

| Record and revision | What is proved at that revision and where it stops |
|---|---|
| [rattle-http `db9a61c`](https://github.com/mikekelly/rattle-http/blob/db9a61c1eaf11a0dce33649e9496be0790ca571a/shared/README.md) | The shared crate at the gate pin proves log equations for returning calls. [Source review](https://github.com/mikekelly/rattle-cat/blob/c5195f3aae03453b0de5c937113f72330e9b7864/docs/REVIEWS.md) checked the KeyGen wrapper's call count and use of the seed for all four roles. Termination and the link to primitive results remain separate obligations. |
| [rattle-pki `c397699`](https://github.com/mikekelly/rattle-pki/blob/c397699e8e8e5fb0b684b622d5660b69b40fd33e/docs/CLAIMS.md) | `round-trip-producers` relates issuance to validation under the producers' contracts for calls that return. The result can still be `BadSignature`. The five wrapper callers remain partial. The I0 type migration is proposed, and the profile does not require the proposed anchor AKI check. |
| [rattle-jose `b27da05`](https://github.com/mikekelly/rattle-jose/blob/b27da05593de6283475845f15c19329fea1dbbf4/docs/REVIEWS.md) | The CR-12 acknowledgement records that thumbprints meet the one-shot SHA-256 length bound. The JWS contracts hold for returning calls. The meaning of logged values depends on the wrappers and ML-DSA. |
| [rattle-http1 `0e55b8b`](https://github.com/mikekelly/rattle-http1/blob/0e55b8bf7c459f3cb4388f0f525e7a493b71baa3/docs/REVIEWS.md) | The review of `035478d` confirms response completion, loop and drained-client results. The state bound from `server_new` requires a date of at most 29 bytes. A new Close requires draining a previously nonempty queue. The converse of sendability remains open. |
| [rattle-tls `c80d9e9`](https://github.com/mikekelly/rattle-tls/blob/c80d9e96d3d69cb56cf21a2c9b17c34d8b5b81f1/docs/CLAIMS.md) | For either role, the same completion witness accounts for received messages and generated records, including the queued suffix. Peer delivery and an exact twin of `step` remain open. |
| [rattle-cat `0acbd2c`](https://github.com/mikekelly/rattle-cat/blob/0acbd2ca2434a641944081a0e81ca3e8ae558b2f/docs/CLAIMS.md) | The dispatcher preserves policy and isolates refusals. The HTTPS adapter preserves delivered bytes through completion filtering, carries the stopped-engine and monotone completion guarantees, and relates accepted sends to sealed HTTP prefixes while TLS stays running. I-5 through I-7 still rely on tested links across calls. |
| [rattle-cat `41515eb`](https://github.com/mikekelly/rattle-cat/blob/41515eba242293ef4f282b914906dfc4054cb799/docs/PROOFS.md#f1-eleventh-round-connection-history) | Both TLS owners expose the history from construction. Matched epochs, correct framing, local acknowledgements and ciphertext delivery yield a conditional paired exchange. The actual Rust driver still has to establish those premises. |

### TLS and HTTP streams

**TLS output at [`c80d9e9`](https://github.com/mikekelly/rattle-tls/commit/c80d9e96d3d69cb56cf21a2c9b17c34d8b5b81f1).**
All 40 targets built with the previous driver hash. For either role, `flight-run`
covers a run from a newly constructed running engine through completion.
Each step begins incomplete and leaves the engine running with writes open. The same completion
witness identifies both the received messages and the exact records generated
locally. Concatenating the prefixes acknowledged by `NetWriteCompleted` with
the queue remaining at completion gives those records in order. Each successful
acknowledgement is bounded by the bytes exposed and the queue length.

The client frames ClientHello and protects client Finished. The server frames
ServerHello, adds a plaintext ChangeCipherSpec exactly for a nonempty selected
session ID and protects EncryptedExtensions, Certificate, CertificateVerify and
Finished. Each message is fragmented separately at 16,384 bytes. The protected
fragments use successive states from the sender's fresh handshake epoch. Both
roles finish with a fresh application write epoch.

With later steps, even failure or retirement, `flight-history` preserves the
single completion and its decomposition in the retained transcript and log,
including the client's validation time. The queue and keys in the theorem are
those at completion. Physical delivery and output discarded on failure are
outside the result.

**Earlier TLS pins.** At [`5427985`](https://github.com/mikekelly/rattle-tls/blob/54279850c72e94258abe7ea7dd01ac2d3475ceb2/docs/CLAIMS.md),
`wire-run` related consumed handshake records to received transcript segments
through completion for both roles. Each step starts running and incomplete
outside Connected and leaves the engine running with writes open. Record
split and reset uniqueness remain unproved.

**TLS [`0d2f9d0`](https://github.com/mikekelly/rattle-tls/blob/0d2f9d09ba5c476b54324fcb0685ec69680bab20/docs/CLAIMS.md).**
For either role, `handshake-run` starts in the initial phase with an empty
reassembler and plaintext read epoch. Each step begins running and incomplete and
leaves the engine running with writes open. Through the completing step, the
received messages from the consumed records and the transcript extension use the
same segment boundaries as the single completion's `CFacts2` or `SFacts2` witness.
The transcript and log have no extra suffix, the secrets match the state, and
the reassembler is empty. `SFacts2` now fixes the server role. The record flags,
split and key reset choices remain existential. The [standalone build and tests](https://github.com/mikekelly/rattle-tls/blob/0d2f9d09ba5c476b54324fcb0685ec69680bab20/docs/TESTING.md)
passed all 40 targets and 14 test commands with the previous driver hash and the
documented D1 skips. The [four mutation checks](https://github.com/mikekelly/rattle-tls/blob/b00c13dfdf06b90084f05177695899527b6df00e/docs/plants/MATCH.md)
rejected each altered copy.

**HTTP/1.1 [`4f92740`](https://github.com/mikekelly/rattle-http1/blob/4f9274000793f3510a10e2b1c306f7c9340f4b89/docs/CLAIMS.md).**
Under either read invariant a parse decision, including refusal, leaves exactly
the pending suffix followed by all later input. A live reader has no pending bytes
and fewer than 73,728 admitted bytes. EOF consumes no bytes.

For `stream-exchange`, both encodings must succeed. It needs both read invariants
at server dispatch and client decision, the server write invariant for that method
and a prefix of the peer's acknowledged bytes in each direction. Then both messages
were fully acknowledged and consumed. Every matching partition dispatches the
submitted request once and delivers the response's `head_view` once. The client
stream starts at submit and the theorem excludes the fallback 500. The
[nine negative checks](https://github.com/mikekelly/rattle-http1/blob/4f9274000793f3510a10e2b1c306f7c9340f4b89/docs/PROOFS.md#stream-correspondence-checks-23-december-2026)
rejected all nine altered conclusions.

### Reviews, pins and acceptance runs

**Programme conformance remains open.** The [earlier programme reviews](https://github.com/mikekelly/rattle-http/blob/5cce6f4c5df264bfbc508c68545009147217c0ee/docs/REVIEWS.md)
returned “Does not conform” for the revisions they read. The [23 December reviews](https://github.com/mikekelly/rattle-cat/blob/c5195f3aae03453b0de5c937113f72330e9b7864/docs/REVIEWS.md)
covered specific dispatcher, adapter, provider and TLS claims. They supplied no new
programme-wide verdict. The [hub's change record](https://github.com/mikekelly/rattle-http/blob/1804064022dcd41001a6518905845cb1f286c267/docs/WORKSTREAMS.md)
records CR-13(a,b), accepting the local HTTPS observations and TLS failure origins
expressible in schema v3. The [CR-13 and CR-14 follow-ups](https://github.com/mikekelly/rattle-http/blob/1804064022dcd41001a6518905845cb1f286c267/docs/REVIEWS.md#cr-13-consistency-review-23-december-2026)
closed the findings on success observations, dispatcher claims and evidence versioning.
[CR-14](https://github.com/mikekelly/rattle-cat/blob/09ac44d5d7b5efbb2f8d0d1a5017668f26609f56/docs/REVIEWS.md)
distinguishes the five `Crossed` fields from the driver's separate `ca:dispatch`
observation. A recorded refusal remains isolated even if its reply is dropped.
A drop alone does not establish a refusal. These checks cover the gate and its
documentation, leaving the later provider proofs outside their scope.

**Command gates.** Each cell gives checked items followed by observations from tested
adapter code. All external checks passed in each run (5, 3 and 4 respectively).

| rattle-cat build | success | deny | lost_reply |
|---|---|---|---|
| [Earlier publication `c8eff20`](https://github.com/mikekelly/rattle-cat/blob/c8eff2046efee067195ae0aa06a0357c93ad6249/MODULE.bazel) | 24/24 + 6/6 | 17/17 + 4/4 | 20/20 + 4/4 |
| [21 December `4104c40`](https://github.com/mikekelly/rattle-cat/blob/4104c4095fab7d7ac1a542871b537671d584ccee/MODULE.bazel) | 28/28 + 2/2 | 19/19 + 2/2 | 22/22 + 2/2 |
| [23 December `c5195f3`](https://github.com/mikekelly/rattle-cat/blob/c5195f3aae03453b0de5c937113f72330e9b7864/MODULE.bazel) | 28/28 + 2/2 | 19/19 + 2/2 | 22/22 + 2/2 |
| [23 December `7a95078`](https://github.com/mikekelly/rattle-cat/blob/7a950787720672963852f5cff30d10b5f2831150/MODULE.bazel) | 28/28 + 2/2 | 19/19 + 2/2 | 22/22 + 2/2 |
| [23 December `99b1144`](https://github.com/mikekelly/rattle-cat/blob/99b114483035a9befa37219cd295e7624d93c6e8/MODULE.bazel) | 28/28 + 2/2 | 19/19 + 2/2 | 22/22 + 2/2 |
| [23 December `0acbd2c`](https://github.com/mikekelly/rattle-cat/blob/0acbd2ca2434a641944081a0e81ca3e8ae558b2f/MODULE.bazel) | 28/28 + 2/2 | 19/19 + 2/2 | 22/22 + 2/2 |
| [23 December `b16d102`](https://github.com/mikekelly/rattle-cat/blob/b16d10291760a6725951e493ef09ba11063e9b4c/MODULE.bazel) | 28/28 + 2/2 | 19/19 + 2/2 | 22/22 + 2/2 |
| [23 December `41515eb`](https://github.com/mikekelly/rattle-cat/blob/41515eba242293ef4f282b914906dfc4054cb799/MODULE.bazel) | 28/28 + 2/2 | 19/19 + 2/2 | 22/22 + 2/2 |

The [21 December run](https://github.com/mikekelly/rattle-cat/blob/7bac3af29dd147206498ecc2ccd4d36a6764db5d/docs/HANDOFF.md)
moved the HTTPS observations into the checked counts. Only the two sockets remained
with the tested adapter. That run used TLS `d565eac`, before its history proofs.

The 23 December run at `c5195f3` (local archive `2026-12-23T055458Z`) repeated the
[recorded runs at `e400506` and `aa21c53`](https://github.com/mikekelly/rattle-cat/blob/c5195f3aae03453b0de5c937113f72330e9b7864/docs/HANDOFF.md)
with the same counts and executable hashes. Its root pinned the hub at `db9a61c`,
PKI at `c397699`, JOSE at `9c8db97`, HTTP/1.1 at `035478d`, TLS at `d92678e` and
ML-DSA at `6982375`. It included X25519MLKEM768 `c8c8d2d` and ML-KEM `fbf0383`.
The [standalone TLS build](https://github.com/mikekelly/rattle-tls/blob/54279850c72e94258abe7ea7dd01ac2d3475ceb2/MODULE.bazel)
instead pins X25519MLKEM768 `0d2f618`, ML-KEM `da3d2c7` and ML-DSA `f36032f`.

**Compatibility builds.** At CAT `e400506` and `aa21c53`, local overrides selected
TLS `5427985` and ML-DSA `eac8947`. All four executable hashes matched, 13 HTTPS
checks passed and 23 in-memory scenarios passed 545 checks. These builds establish
compatibility only. The command gate at `c5195f3` used neither override.

**Published pins.** CAT `7a95078` changed the two dependency pins to the published
TLS `5427985` and ML-DSA `eac8947`, keeping HTTP/1.1 at `035478d`. The command
gate passed again on 23 December (local archive `2026-12-23T061253Z`), this time
with both proofs in the build.
The Verify result covers the primitive. The link from the shared wrappers to the
primitive and the reading of the twin against FIPS 204 still rely on review.
This run predates TLS `0d2f9d0`, HTTP/1.1 `4f92740` and ML-DSA `4bba3e0`.
The later contracts leave the gate's emitted assumptions and implication labels unchanged.

**Integrated proofs.** The [09:32 UTC gate](https://github.com/mikekelly/rattle-cat/blob/0acbd2ca2434a641944081a0e81ca3e8ae558b2f/docs/HANDOFF.md)
at `99b1144` used all three newer providers. CAT's input wrappers preserve the
TLS action order and split admitted plaintext from omitted chunks. For connected
read intervals with the stated routing, HTTP invariants, successful encodings
and peer prefix delivery, a completed exchange leaves no pending, skipped or
missing bytes. The two opened streams are the serialized request and response.
The driver must still establish those premises. The gate passed again at
`0acbd2c` with identical executable hashes and counts. All six evidence
records passed v3 validation.

**Owned histories and exact signing.** The [14:04 UTC run](https://github.com/mikekelly/rattle-cat/blob/41515eba242293ef4f282b914906dfc4054cb799/docs/HANDOFF.md)
at `b16d102` and the 14:06 UTC rerun at `41515eb` used TLS `567e629`,
HTTP/1.1 `4f92740` and ML-DSA `5e0d88b`. Both runs passed with identical
hashes and case counts. All six v3 records validated. These proofs preserve
the emitted assumptions and implication labels.

On authenticated routes the [dispatcher](https://github.com/mikekelly/rattle-cat/blob/7bac3af29dd147206498ecc2ccd4d36a6764db5d/app/dispatch/src/lib.rt#L1564-L1569)
now sends a noncanonical target to the 404 handler before authentication. Routing itself
is tested. The canonical-target check is proved.

### Open across repositories

- **R-TLS-HIST** still needs an exact twin of `step`. TLS `c80d9e9` proves
  outbound queue correspondence under the run conditions above. Both CAT
  owners now prove one call history. Its completion must be running with
  writes open to use the flight result.
- **R-APP** needs the driver's actual event order in `app/https/src/conn.rs`. The
  driver must preserve the read and write invariants, account for TLS deliveries
  before submit and those admitted or ignored afterwards, establish matched
  epochs and framed ciphertext delivery on that connection and link the
  chosen response to dispatch.
- **R-POLICY** holds at the dispatcher. The driver's use of the same bootstrapped CA
  throughout its loop is still by inspection.
- **Dispatcher history** still needs to associate each request with the dispatch that
  authenticated it and account for clock samples and issued nonces. To equate
  acknowledgements and sign actions at each dispatch boundary, rule out an operation
  left at `Signing` and account for transition-counter saturation at `u64::MAX`.
- **T5 (3)** still needs the CA's new-account row tied to the rendered `Location` and the
  enrolling client's received reply tied to that request. The two sides' local account-key
  facts are proved separately.
- A change of pins needs a new build and acceptance run. The review dispositions,
  frozen theorem and emitted claims must be read at their own revisions.

## Work left off main on 21 December

The 21 December merge published [rattle-crypto `8b8fcf9`](https://github.com/mikekelly/rattle-crypto/blob/8b8fcf9092ea540a9a393321814043a8d1351d9a/README.md).
Four local `roadmap-wip` branches were excluded from publication. The tables above cite the later proof revisions separately.

| Repository | Work left off `main` on 21 December |
|---|---|
| rattle-mldsa | `56d32f1` left two return goals in `verify_internal` and did not build. |
| rattle-composite-mldsa | `b6f66de` added the `scalar` converse locally. Its planted-bug result was unrecorded. |
| rattle-tls | `ead1c8c` left the handshake input proof incomplete and did not build. |
| rattle-cat | `4d9a46e` held draft R-APP specifications that had not been built. |
