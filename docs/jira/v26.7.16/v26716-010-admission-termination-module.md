# v26716-010 — Admission & Termination Module: prolog8, Pack Admission, Hash Chains

**Version:** v26.7.16 | **Type:** theorem batch (new module) | **Status:** OPEN
**Subject standing:** ASSERTED-ONLY (termination) / TESTED (admission, chains)

## Context

Three admission-and-evidence laws recur across the ecosystem and none is machine-proven:

1. **prolog8 termination.** wasm4pm's byte-capped Horn engine claims decidability:
   doctrine "The byte is the governor. Arity ≤ 8, body atoms ≤ 8, variables ≤ 8, binding
   patterns ≤ 256" (`/Users/sac/wasm4pm/crates/prolog8/src/lib.rs:10-11`), depth guard
   `const MAX_DERIVE_DEPTH: u32 = 32;`
   (`/Users/sac/wasm4pm/crates/prolog8/src/kernel.rs:30`). Its thesis labels the
   termination bound "Theorem (informal)"
   (`/Users/sac/wasm4pm/docs/thesis/prolog8-mcp-agents.md`) — the ecosystem's most-cited
   unproven claim.
2. **Pack admission.** dteam's conjunction gate
   (`/Users/sac/dteam/src/pack_admission.rs:46-57`):

   ```rust
   /// Accept_pack(x, O*) = ⋀_i Breed_i(x, O*). Short-circuits on first refusal.
   pub fn accept_pack(&self, ev: &AutonomicEvent, st: &AutonomicState) -> AdmissibilityVerdict {
       for breed in self.breeds {
           if !breed.admit(ev, st) {
               return AdmissibilityVerdict::Refused {
                   failing_breed: breed.kind(),
                   reason: reason_for(breed.kind()),
               };
           }
       }
       AdmissibilityVerdict::Admitted
   }
   ```

3. **Hash-chain tamper-evidence.** unibit dual receipt chains (FNV fast + BLAKE3 causal),
   dteam provenance chains, wasm4pm receipt DAGs — all assert "any mutation changes the
   head," none proves it even under an idealized hash.

## Proposed Work

New module `procint/ProcInt/MFW/AdmissionTermination.lean`:

1. **Bounded-SLD termination.** Model the derivation system abstractly: finitely many
   rules, atoms with arity ≤ A, bodies ≤ B, variables ≤ V, and a depth budget d. Prove
   the search relation is well-founded via a lexicographic measure
   `(depth remaining, unsolved body atoms, open variables)` and conclude every query
   terminates (`WellFounded.fix` / `Prod.Lex`). State the count bound `O(F^B · R · B!)`
   as a cardinality lemma over the finite pattern space if it lands cleanly; otherwise
   leave it a named Conjecture.
2. **Pack admission.** `theorem acceptPack_eq_conjunction` — the short-circuit fold over
   breed gates equals the full conjunction; `refusal_sound` — a refusal names a gate that
   genuinely rejects; `monotone_in_gates` — adding a gate never admits more.
3. **Hash-chain tamper-evidence.** Under an assumption bundle `Injective H` (idealized
   collision-free hash, honestly labeled an assumption, not an axiom — carried as a
   hypothesis, never asserted), prove by induction: two chains with equal heads and equal
   lengths have equal event lists; hence any prefix mutation changes the head. Determinism
   (same tape ⇒ same head) is assumption-free.
4. Witness pairs: a cyclic rule set that would loop unboundedly *without* the depth cap
   (negative model motivating the measure); an admitted event under all gates and a
   refused one naming its gate; two one-event chains with different payloads and distinct
   heads (under the injectivity hypothesis).

## Acceptance Criteria

- Items 1–3 compile, zero `sorry`/`axiom`/`opaque`/`native_decide`/`bv_decide`; the hash
  assumption appears only as a hypothesis on the theorems that need it.
- Module docstring cites the Rust paths and the honest scope (models, not binaries).
- Fresh Notation Authority tags; standard gates (see `v26716-000`).

## Verification

- Module-scoped build green; full `lake build` + `lint-style --procint` exit 0; receipt
  under `.verif-toolchain/receipts/`.

## See Also

- `v26716-009-bit-substrate-module.md` — sibling substrate module.
- `/Users/sac/mfw/docs/chatman-ecosystem/wasm4pm/README.md` and `dteam/README.md` —
  source surveys.
