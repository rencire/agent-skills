---
name: rust
description: Use when designing or reviewing Rust crates, modules, ownership, traits, errors, async tasks or tests, choosing Cargo features and dependencies, checking toolchain compatibility, or synchronizing Cargo and Nix versions.
---

# Rust

Use this skill for Rust-specific structural decisions: crate and module layout,
ownership-aware API design, and idiomatic organization. For language-agnostic
module design principles, use the `software-architecture` skill. For system-level
decisions, use `system-architecture`. Use the versioning guidance below for
Cargo package releases and Nix version synchronization.

## Package Versioning

Keep `Cargo.toml` as the source of truth for the package version; `Cargo.lock`
is generated metadata. For workspace-inherited versions (`version.workspace = true`),
edit `[workspace.package].version` in the workspace root instead.

1. Update the manifest version for the requested release, for example
   `0.1.0` to `0.1.1` for a patch bump.
2. Run `cargo check` to refresh `Cargo.lock` and check the project.
3. Review the manifest and lockfile diff, verify the intended version, and
   include both files in the release commit when the lockfile is tracked.
   Run any additional checks required by the repository's release workflow.

| Task | Command |
| --- | --- |
| Refresh lockfile after a manual version bump and check compilation | `cargo check` |
| Bump patch version with optional `cargo-edit` installed | `cargo set-version --bump patch` |
| Update dependency resolutions, not the package's own version | `cargo update` |

`cargo set-version` is not built into Cargo; use the manual workflow when
`cargo-edit` is unavailable. Follow repo approval rules before adding tools.
For workspaces, select the intended package or shared workspace version rather
than assuming every member should receive the same bump.

Common mistakes: using `cargo update` to bump the package itself, or running
`cargo check --locked` before allowing Cargo to refresh a stale lockfile.

## Nix-Managed Projects

This section applies only to Rust projects managed with Nix. Use the `nix-repo`
skill for environment guidance and prefix Cargo commands with `nix develop -c`.
For example, after editing the Cargo version:

```sh
nix develop -c cargo check
```

### Nix Version From Cargo

For a package definition at `nix/package.nix` and a manifest at `Cargo.toml`,
derive the version instead of maintaining a second literal:

```nix
version = (builtins.fromTOML (builtins.readFile ../Cargo.toml)).package.version;
```

Adjust the path relative to the Nix file. If the crate inherits its version,
read the workspace root manifest's `.workspace.package.version` instead.
Verify the evaluated Nix package version matches the manifest.

Avoid manually maintaining a duplicate version in Nix.

## Toolchain and Dependencies

- Check `edition`, `rust-version` (minimum supported Rust version, MSRV),
  workspace inheritance, toolchain pins and CI. The edition alone does not
  specify the project's MSRV. Test the declared minimum before adopting new
  language features or raising dependency requirements.
- Check existing crates and workspace dependencies first. Enable the features
  the project needs. Cargo generally combines features requested by dependents;
  `default-features = false` on one edge cannot guarantee defaults stay off.
  Inspect unexpected features with `cargo tree -e features -i <crate>`.

## Crate vs Module Boundaries

Split into separate **crates** when:
- the code has an independently useful public API
- build times justify parallel compilation
- a separate dependency graph or compilation boundary enforces a useful constraint
- the piece will be published separately or versioned independently

Keep as **modules** within a crate when:
- the split would be purely organizational
- the pieces share internal types that would require re-exporting
- the boundary is not stable enough to warrant a versioned API

## Module Layout Heuristics

- A small binary can start in `main.rs`. Extract modules as responsibilities
  diverge. Add `lib.rs` when other binaries or integration tests need to call
  the logic directly.
- Group code around the decisions and data it owns. Follow existing conventions
  where they keep related changes together.
- Start private. Use `pub(super)` for the parent and its descendants,
  `pub(crate)` for crate-wide access, and `pub` on reachable paths for
  external callers. Re-export selected items to keep public paths stable.

## Ownership-Aware API Design

- Design for the common ownership pattern first: who creates the value, who uses it, who drops it
- Borrow for temporary access. Take ownership when storing data or moving it
  into an independent task. Clone deliberately when callers need separate
  values; check the cost of copying a buffer versus cloning a shared handle.
- `Arc::clone` shares ownership of the same allocation. It provides no
  synchronization for mutations of the underlying data.
- Builder patterns are appropriate when constructing a value requires many optional fields; avoid when a struct literal is clear enough

## Trait-Based Abstraction

- Start with a concrete type. A trait can justify its cost with one implementation
  when it lets policy define a narrow interface for an external dependency.
  For example, a retry policy can accept a clock function for deterministic
  tests; introduce a `Clock` trait if callers need several related operations.
- `impl Trait` in return position hides implementation details; use it when the concrete type is an implementation choice
- `dyn Trait` is appropriate when the concrete type is determined at runtime and the overhead is acceptable
- Keep trait methods minimal: a trait with one or two methods is easier to implement and compose than a wide trait

## Error Handling

- Define error types at the module boundary, not inside individual functions
- Use typed errors when callers need to distinguish failures. `thiserror`
  derives `std::error::Error` and `Display`. Serialization requires separate
  support such as Serde. Map internal errors to explicit public codes and safe
  messages before returning them over an API.
- At application boundaries, add context with tools such as `anyhow` when
  callers only need a diagnostic. Preserve the source for troubleshooting.
- Avoid `unwrap` and `expect` outside of tests and `main` — handle or propagate
- Design APIs so that fewer error states are possible (encode invariants in the type system)

## Visibility and Encapsulation

- The `pub` surface of a module is its contract — keep it as small as the callers need
- Internal types shared across sibling modules use `pub(crate)` or `pub(super)`
- Prefer newtype wrappers over type aliases when the distinction matters at the call site
- Seal traits that are not intended for external implementation using a private supertrait

## Async Rust

Async introduces additional ownership and lifetime pressure at module boundaries.

- Follow the project's runtime and dependency requirements. Document any
  executor, timer or I/O runtime that library callers must provide.
- Rust 1.75 stabilized native `async fn` in traits for static dispatch.
  For a public API whose callers need a `Send` future, consider an explicit
  `fn fetch(&self) -> impl Future<Output = Item> + Send`. Check captures and
  values held across suspension points. A `Send` receiver alone is insufficient.
- Neither signature gives a method dispatchable through `dyn Trait`. For
  dynamic dispatch, use a dyn-compatible interface returning a boxed future
  (for example `Pin<Box<dyn Future<Output = Item> + Send + '_>>`) or an
  adapter such as `async-trait`. Consider allocation and dispatch costs.
- For brief, low-contention access, scope a `std::sync::Mutex` guard so it
  drops before `.await`. When exclusive access must span an await, an async
  mutex such as `tokio::sync::Mutex` permits that. Check for deadlocks and
  serialized I/O; a task owning the resource may be simpler.
- Move blocking calls off executor threads. Bound CPU parallelism. A started
  Tokio `spawn_blocking` closure keeps running even if its handle is aborted.

### Cancellation and shutdown

For a worker processing a queue, decide what happens if cancellation arrives
after a write but before acknowledgement. A timeout can leave the write
committed. Use an idempotency key or reconcile the result before retrying.
On shutdown, stop accepting work, signal workers, and wait for tracked tasks
up to a deadline. Define how unfinished work is recovered.

## Tests and Diagnostics

- Use unit tests for local invariants and `tests/` for public APIs or binary
  behavior. Exercise errors, timeouts and cancellation with controlled inputs
  or a test clock. Avoid tests that depend on wall-clock sleeps.
- Run the repository's checks. Cover default features and supported variants
  such as `cargo test --no-default-features`. Use `--all-features` only when
  the combination is supported. Check formatting and Clippy per CI policy.
- For concurrent operations, use structured events and spans (for example
  `tracing`) with operation IDs, outcomes and latency. Skip sensitive inputs
  and avoid holding a span's entered guard across `.await`.

## Practical Split Signals

- Testing a rule requires launching the whole application
- A module has more `pub` items than its callers actually use
- Two modules repeatedly copy large values because ownership is unclear
- A module's `use` imports span three or more unrelated domains
- A test requires constructing a complex internal type that is not part of the public API
