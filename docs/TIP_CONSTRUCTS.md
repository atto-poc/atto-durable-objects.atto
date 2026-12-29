# Tip-of-spec Atto source: construct traceability

Status: **TARGET SOURCE, NOT_EXECUTED.** Written on 2026-12-25 against
[atto-spec](https://github.com/atto-lang/atto-spec) `main` @ `79303cef` and
[atto-platform-conformance](https://github.com/atto-lang/atto-platform-conformance)
`main` @ `98f24aa6e`.

The Atto files under `src/` and `tests/scenarios/` deliberately use the newest
ratified **and** TARGET constructs, including ones no backend accepts yet. Their
job is to give the `atto-source.*` compilers a real, coherent program to
converge on. Nothing here is a claim of compiler support or guest execution. The
executed legacy lanes are `guest/durable_counter.atto` and
`guest/durable_counter_actor.atto`. On 2026-12-26 they were restored to the
exact bytes of their last green guest run; the unverified modernized copies
are in `guest/tip/` (see `guest/tip/README.md`).

| File | Role |
| --- | --- |
| `src/durable/ids.atto` | Identity newtypes, value-class ids, tenant authority capability |
| `src/durable/storage.atto` | Event journal contract, hash chain, declarative schema, SQLite provider |
| `src/durable/counter.atto` | Event-sourced `serial durable actor Counter`: pure decide/apply, receipts, outbox |
| `src/durable/lock_queue.atto` | Tenant FIFO lock queues (`queue-v1.json`) with ticket typestate |
| `src/durable/directory.atto` | Supervisor directory: activation, fencing, alarms, idle passivation, stub |
| `src/durable/wire.atto` | Binary gateway frames decoded with `bytes[...]` and `packet { }` patterns |
| `src/main.atto` | Service entry point |
| `tests/scenarios/durable_tip_self_test.atto` | Executable self-test (must run, exit 0) |

## Owner rules applied (2026-12-26)

These three rules come from the language owner. They are enforced with
`tools/lint_atto_owner_rules.py` (in the session workspace) and take precedence
over older spec examples that differ:

1. **Explicit returns.** A value-producing `{ ... }` block (a match arm block, a
   lambda body such as a `handle_state` callback, a `maybe ... else` arm) ends
   with `^ value`. Implicit results are allowed only in
   `if x then y else z fi` and in `::` callable bodies.
2. **`using ... as @name`.** A `using` scope binds a const alias with `@`, or a
   const-mut alias with `mut @` when the scope mutates the resource (writes,
   commits, accepts, sets span attributes).
3. **Ownership sigils at call sites only.** `take!`, `share!` and `copy!`
   appear on arguments, never in parameter, field or return types. Signatures
   use `mut` and `rebind`. `borrow!` is not written; borrowing is implicit,
   and a writable loan is `mut x`.

## Constructs used, and where they are specified

| Construct | Spec source | Used in |
| --- | --- | --- |
| `import x from std.y;`, `import ns x from ...;`, project-root `+src/...` sources | `language/static-imports-v2.md` (namespace default, 2026-12-17) | all |
| `define newtype T(U) where ... end` | `language/opaque-newtypes-bounds-const-generics-v1.md` | ids |
| `define value class` and `eq` value equality | `language/value-classes-v1.md` | ids |
| `define capability ... for ... as resource/scope/delegable/revocable end`, `using` capability params | `language/capability-declarations-v1.md` | ids, main, tests |
| Out-of-line receivers `mtd (self: T) name()` | `language/callable-body-styles-v1.md` | ids, counter |
| Return-first headers `fnc T <- name(...)`, `::` bodies, `^` return | `language/return-first-and-begin-callables-v1.md`, `language/return-shorthand-and-sequences-v1.md` | ids, storage, counter |
| `requires` / `ensures` / class `invariant` | `language/design-by-contract-v1.md` | counter, lock_queue |
| Pattern enums `Name -> on < 0` with full-domain coverage | `language/pattern-enums-v1.md` | counter |
| Typed match arms `on P : T ->`, `when` guards, `switch ... case/default` | `language/typed-match-switch-arms-v1.md` | counter, ids, tests |
| ADT payload discard `Err()` | `language/adt-payload-discard-patterns-v1.md` | counter, main |
| Pipeline subject patterns `x \|> match \|s\| over ... end` | `language/pipeline-control-subject-patterns-v1.md` | counter, main |
| `maybe ... ?= ... else ... end` | `language/maybe-else-defer-v1.md` | counter, directory |
| `unless cond { }`, value `if ... then ... else ... fi` | `spec/ifnot-unless.md`, `spec/27-value-conditionals-and-do-if.md` | counter, storage, directory |
| `guard cond { ... }` (must exit scope) | `spec/29-guard.md` | storage, lock_queue, counter |
| `define schema ... implements ... extends ... conforms ...` | `language/schema-contracts-migrations-v1.md` | storage |
| Checked template literals `sql<Schema>"..."` | `language/checked-template-literals-v1.md` | storage, directory |
| Constructor overloading **by arity** (`self(...)` chaining) | `spec/27-aot-overloads-nested-and-binary-patterns.md` §1 | storage |
| `define serial durable actor ... receives ... emits ...` | `spec/05-actors-and-state.md`, `language/actor-persistence-v1.md`, `language/declared-actor-pipe-signatures-v1.md` | counter |
| Sealed state: `handle_state(critical-read \| critical-write ...)` only | `decisions/2026-12-22-actor-hop-fences.md` rule 1 | counter, lock_queue, directory |
| No sync ActorRef calls: `request` / `send` only | `decisions/2026-12-22-actor-hop-fences.md` rule 4 | directory, main |
| `init { }` blocks + `self.take_init()` + `spawn ... with { schedule resources init }` | `language/actor-spawn-options-v1.md` | counter, directory, main |
| Event sourcing: decide, append (CAS + receipt + outbox), apply, hash chain, bounded replay | `architecture/event-sourced-actors-v1.md` | counter, storage |
| `define state container` | `spec/state-containers-and-virtual-actors.md` | lock_queue |
| Resource typestate `Ticket<Waiting>` / `Ticket<Claimed>` with `take!`-consuming transitions | `language/resource-typestate-v1.md` | lock_queue |
| `define protocol ... initial/state/terminal state` | `language/actor-protocol-typestate-v1.md` | lock_queue |
| `take!`, `copy!`, `drop!` ownership | `spec/04-ownership-and-memory.md`, `decisions/2026-12-22-drop-cleanup-ordering.md` | lock_queue, wire, directory |
| Entry/Map literals `{}`, `k => v` upserts | `language/inline-collection-literals-v1.md` | lock_queue, directory |
| `with { field: v }` copy-update | `language/with-copy-update-v1.md` | lock_queue, directory, tests |
| Omittable formals `T name?` and `??` defaulting | `spec/27-optional-and-named-arguments.md` | lock_queue |
| Head/tail list patterns `[head \| tail]`, spread `[...tail, head]` | `spec/27-aot-overloads-nested-and-binary-patterns.md` §2, `language/collection-slice-spread-v1.md` | lock_queue |
| Binary patterns `packet { f: u16be, b: bytes[f], ..rest }`, `bits[n]`, sequence patterns `bytes[65, 68 \| tail]` | `spec/27-aot-overloads-nested-and-binary-patterns.md` §3, §3.1 | wire |
| `define supervisor`, `on_start`, `on_panic`, `#permanent` / `#transient` | `spec/13-supervisor-hierarchies.md` | directory |
| `VirtualActor.get<T>(namespace:, key:)` | `spec/20-virtual-actors-directory-inspection.md` | directory |
| Select arm policies `once`, `ready<rl=, per=, burst=>`, `case` | `language/select-arm-policies-v1.md` | directory |
| Lifecycle bangs `hibernate!`, `terminate!` | `language/actor-lifecycle-bang-v1.md` | directory, counter, main |
| `do nb task { }`, `susp` / `await` (never `_blocking`) | `decisions/2026-12-22-suspension.md` | directory, main |
| Duration literals, `time.sleep`, `time.after` | `language/timers-and-sleep-v1.md` | directory |
| `using telemetry.span(...) as mut @span`, `using conn as mut @stream`, `with timeout(...)` | `spec/27-telemetry-source-identity-and-tracing.md`, `language/scoped-resource-timeout-v1.md` | counter, main |
| `trap!` caller-side Result | `language/trap-result-v1.md` | main, tests |
| `<<` / `>>` directional I/O, postfix read `(c >>)` | `language/io-direction-shorthand-v1.md`, `language/postfix-channel-read-expression-v1.md` | directory, main |
| `#![permissions(...)]`, `#[test]` attributes | `language/unified-annotations-attributes-v1.md`, `language/host-permissions-v1.md` | main, tests |
| `*gen` generators, `yield` | `language/iterator-stream-lazy-v1.md` | tests |
| Brace-bar Records `{\|k=v\|}` | `language/unit-tuple-record-v3.md` | tests |
| `import assert from std.assert;` | `language/standard-assert-module-v1.md` | tests |
| Checked integer arithmetic (overflow is a guest error) | `decisions/2026-12-22-arithmetic.md` | counter, tests |

## Not used, on purpose

- **`overload`** is not a keyword. Overloads are repeated `fnc` / `constructor`
  declarations discriminated by source arity, or by nominal enum identity at the
  same arity (`spec/27-aot-overloads-nested-and-binary-patterns.md` §1).
- **`_blocking` helpers** (for example `sleep_blocking`) are rejected by
  `decisions/2026-12-22-suspension.md`, even though `timers-and-sleep-v1.md`
  still shows one.
- **Hex and binary integer literals** (`0x..`, `0b..`) are not in the portable
  lexer (spec/27 §3.1). Decimal only.

## What a compiler needs to admit this

Admitting these files means the parser, checker and lowering accept every
construct above and that `tests/scenarios/durable_tip_self_test.atto` really
executes and returns 0. A backend that rejects a construct must fail with a
diagnostic, never silently approximate it (`grammar/README.md`).
