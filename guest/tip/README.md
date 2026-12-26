# Unverified modernized guest copies

These two files are the versions of `guest/durable_counter.atto` and
`guest/durable_counter_actor.atto` from the 2026-12-24 modernize series
(`9815d3d` .. `fb590ef`). That series rewrote the executed guest files into
syntax (`if ... do ... fi`, `set x <- y`, the bounded actor receive) that the
pinned Rust compiler (`atto-source.rs` `96664d3`) rejects, so the
`Durable counter guest and host seam` workflow failed on every run after it.

`guest/durable_counter.atto` and `guest/durable_counter_actor.atto` are back to
their exact bytes from `74baac2`, which are also the bytes of the last green
guest run (`0863325`, 2026-12-24). The workflow compiles and executes those.

Nothing reads this folder. Its files are kept so the modernize work is not
lost. The tip-of-spec counter that supersedes them is `src/durable/counter.atto`.
It also carries the fail-closed delta bounds the modernized actor added,
`0 < delta <= 1_000_000_000` with no overflow past the maximum.

When the pinned compiler is bumped to one that accepts this syntax, move these
files back over `guest/`, re-run the workflow, and delete this folder.
