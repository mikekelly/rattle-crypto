# Published revisions and open work

[Back to the index](../README.md) · [Library claims](CLAIMS.md) · [Evidence terms](PROVED.md)

The 21 December 2026 snapshot covers the 17 repositories whose `roadmap` branches merged
into `main`. The links fix each claim to the revision that made it. A consumer's root
`MODULE.bazel` decides the revisions for its whole build, even where an intermediate
library pins a different version.

## Library revisions

| Claims at publication | What to carry forward |
|---|---|
| [rattle-sha3 `745f759`](https://github.com/mikekelly/rattle-sha3/blob/745f7592404bb44cf12e1ea9e576c299af7a7482/docs/CLAIMS.md) | The 23 known answers are now a Bazel target. All six crypto repositories that pin SHA-3 use `74185fa`, which already has the sponge proof. |
| [rattle-sha2 `70a0029`](https://github.com/mikekelly/rattle-sha2/blob/70a002959287cd83a1b39a1c555673dd54606d7e/docs/CLAIMS.md) | The one-shot SHA-256 length bound still applies. Consumers use `917a2f2`. Streaming SHA-256 and HMAC-SHA-256 are outside this port. |
| [rattle-x25519 `ea26aec`](https://github.com/mikekelly/rattle-x25519/blob/ea26aec2742b2e7912277d69ffac4de0197cc6a7/docs/CLAIMS.md) | The two specifications agree for every input. The hybrid pins `4999802`. Equality of the peers' secrets is a separate claim. |
| [rattle-mlkem `fbf0383`](https://github.com/mikekelly/rattle-mlkem/blob/fbf0383b2637807169bbbc6c19354f45c2ae088e/docs/CLAIMS.md) | Both hybrids use this total implementation. Keep the SampleNTT bound and stricter decapsulation-key import policy in downstream claims. |
| [rattle-x25519mlkem768 `c8c8d2d`](https://github.com/mikekelly/rattle-x25519mlkem768/blob/c8c8d2d246a15495bbecc78ee3558d9aa4800c10/docs/CLAIMS.md) | The three exchange functions use the ML-KEM twin. TLS still needs to take these contracts through its own build and history proofs. |
| [rattle-secp384r1mlkem1024 `38b849e`](https://github.com/mikekelly/rattle-secp384r1mlkem1024/blob/38b849e96c003a75b235b90b6e1a50139054af6a/docs/CLAIMS.md) | Move P-384 from [`86aa436`](https://github.com/mikekelly/rattle-p384/blob/86aa436ab98bb17e439175556b90ce2774a7024c/docs/CLAIMS.md) to the proved laws and use them in the affine clauses. Agreement remains conditional. |
| [rattle-p384 `32cf158`](https://github.com/mikekelly/rattle-p384/blob/32cf15836bdecb335224cd28ae69063468d3188a/docs/CLAIMS.md) | The order of G is proved. The group order remains open, as does proving that ECDH never reaches the point at infinity on valid inputs. |
| [rattle-ed448 `b549616`](https://github.com/mikekelly/rattle-ed448/blob/b54961643988ccb9aed80e916afd2c6ebfd58cb1/docs/CLAIMS.md) | The order of B is proved. The group order and the link between the two RFC verification equations remain open. |
| [rattle-mldsa `6982375`](https://github.com/mikekelly/rattle-mldsa/blob/69823756d10ff24c7a8e2e420477f68d9b54f634/docs/CLAIMS.md) | The next Verify goal is the composition in `verify_internal`, then the public wrappers for both levels. Verify, KeyGen and Sign as wholes are tested only. |
| [rattle-composite-mldsa `e268538`](https://github.com/mikekelly/rattle-composite-mldsa/blob/e268538c7ba495dc61510140a53f455a3eb8d9f3/docs/CLAIMS.md) | Both classical halves use the proved affine contracts. The converse of the ECPrivateKey round trip and the ML-DSA result and verdict are open. The ML-DSA pin is `f36032f`. |

## ACME revisions

| Record at publication | What is proved at that revision and where it stops |
|---|---|
| [rattle-http `db9a61c`](https://github.com/mikekelly/rattle-http/blob/db9a61c1eaf11a0dce33649e9496be0790ca571a/docs/STATUS.md) | The [shared crate](https://github.com/mikekelly/rattle-http/blob/db9a61c1eaf11a0dce33649e9496be0790ca571a/shared/README.md) proves the log equations for calls that return. The links to primitive calls are separate reviewed and tested assumptions. The KeyGen refactor has no recorded review verdict. Wrapper termination waits on ML-DSA. |
| [rattle-pki `c397699`](https://github.com/mikekelly/rattle-pki/blob/c397699e8e8e5fb0b684b622d5660b69b40fd33e/docs/CLAIMS.md) | `round-trip-producers` relates issuance to validation under the producers' contracts for calls that return. The result can still be `BadSignature`. The five wrapper callers remain partial. The I0 type migration is proposed, and the profile does not require the proposed anchor AKI check. |
| [rattle-jose `9c8db97`](https://github.com/mikekelly/rattle-jose/blob/9c8db978c969e6a30785cb92b8c6140b9b7dd19c/docs/CLAIMS.md) | The five `Checked` accessors have contracts. JWS signing and verification contracts apply to calls that return. The meaning of the recorded values relies on wrapper and ML-DSA assumptions. The proof catches the wrong-purpose plant M8d, whose log entry the tests cannot inspect. |
| [rattle-http1 `035478d`](https://github.com/mikekelly/rattle-http1/blob/035478dda4948a3703af4dfe3f744a85e7e7af43/docs/CLAIMS.md) | Server response completion, the adapter loop induction and the drained client case are proved. The date premise for direct `error_response` calls and the converse of the sendability conditions remain open. |
| [rattle-tls `d92678e`](https://github.com/mikekelly/rattle-tls/blob/d92678ebffc75171feda600599b1ddb3b0c05630/docs/CLAIMS.md) | Client and server histories cover one transcript and its keys over runs of the step contract. The client records validation time. Steps that call a provider have contracts for calls that return. Application delivery after completion and accepted sends are accounted for. The exact step twin, the handshake input bytes and the queued handshake flights remain open. |
| [rattle-cat `7bac3af`](https://github.com/mikekelly/rattle-cat/blob/7bac3af29dd147206498ecc2ccd4d36a6764db5d/docs/CLAIMS.md) | The dispatcher proves policy preservation, refusal isolation, the certificate response (I-5), the link to committed DER (I-6) and the refusal side of I-7 per dispatch. The model counts sign events exactly. The connection and dispatch obligations below still limit the end-to-end argument. |

### Reviews, pins and acceptance runs

The [review history](https://github.com/mikekelly/rattle-http/blob/db9a61c1eaf11a0dce33649e9496be0790ca571a/docs/STATUS.md) identifies the revisions Astra read.
The final reviews, re-review and final check returned “Does not conform”. The changes
after the last check and the later roadmap revisions had no recorded re-review at this
snapshot. The hub's [composition theorem](https://github.com/mikekelly/rattle-http/blob/db9a61c1eaf11a0dce33649e9496be0790ca571a/docs/THEOREM.md)
runs through CR-12. Its statuses and the claims emitted by the CA predate the later
dispatcher and adapter work.

The [gate record](https://github.com/mikekelly/rattle-cat/blob/7bac3af29dd147206498ecc2ccd4d36a6764db5d/docs/HANDOFF.md) gives two passing runs.
Each checked count below is followed by the number observed by the tested adapter.
All external checks also passed (5, 3 and 4 respectively).

| rattle-cat build | success | deny | lost_reply |
|---|---|---|---|
| [Earlier publication `c8eff20`](https://github.com/mikekelly/rattle-cat/blob/c8eff2046efee067195ae0aa06a0357c93ad6249/MODULE.bazel) | 24/24 + 6/6 | 17/17 + 4/4 | 20/20 + 4/4 |
| [Roadmap `4104c40`](https://github.com/mikekelly/rattle-cat/blob/4104c4095fab7d7ac1a542871b537671d584ccee/MODULE.bazel) | 28/28 + 2/2 | 19/19 + 2/2 | 22/22 + 2/2 |

The later run counted the four HTTPS observations as checked, leaving the two sockets
to the tested adapter. It used the failure origin where schema v3 can express it.
The adapter records call this CR-13. The hub had yet to record that ruling. Only the
README and handoff changed between that run and `7bac3af`. The gate did not run again
at the latter commit.

The later build took HTTP/1.1 at `035478d` and TLS at `d565eac` (M6, before the history
proofs). Both that build and [the TLS build at `d92678e`](https://github.com/mikekelly/rattle-tls/blob/d92678ebffc75171feda600599b1ddb3b0c05630/MODULE.bazel)
pin the hub at `bfbd2d4`, PKI at `3806e5d`, X25519MLKEM768 at `0d2f618`, ML-KEM at
`da3d2c7`, ML-DSA at `f36032f`, X25519 at `4999802`, SHA-3 at `74185fa` and SHA-2 at
`917a2f2`. The gate also pins JOSE at `eef5c6a`. In particular, the newer hybrid and
ML-KEM proofs do not discharge H-MLKEM in those builds.

On authenticated routes the [dispatcher](https://github.com/mikekelly/rattle-cat/blob/7bac3af29dd147206498ecc2ccd4d36a6764db5d/app/dispatch/src/lib.rt#L1564-L1569)
now sends a noncanonical target to the 404 handler before authentication. Routing itself
is tested. The canonical-target check is proved.

### Open across repositories

- **R-TLS-HIST and R-APP** need the TLS history contracts in rattle-cat's `ClientTls`
  fold (`app/https/specs/Run.antt`), the connection ordering in `app/https/src/conn.rs`
  and a proof that the authenticated bytes on that connection are the HTTP request and
  response bytes. The local HTTP loop theorems alone cannot identify the connection.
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

## Work outside the snapshot

The published index was [rattle-crypto `8b8fcf9`](https://github.com/mikekelly/rattle-crypto/blob/8b8fcf9092ea540a9a393321814043a8d1351d9a/README.md) before this refresh.
Four local `roadmap-wip` branches were excluded from publication. None of these attempts
counts as a published proof.

| Repository | Work left off `main` on 21 December |
|---|---|
| rattle-mldsa | `56d32f1` left two return goals in `verify_internal` and did not build. |
| rattle-composite-mldsa | `b6f66de` added the `scalar` converse locally. Its planted-bug result was unrecorded. |
| rattle-tls | `ead1c8c` left the handshake input proof incomplete and did not build. |
| rattle-cat | `4d9a46e` held draft R-APP specifications that had not been built. |
