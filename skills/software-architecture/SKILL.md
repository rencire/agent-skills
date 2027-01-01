---
name: software-architecture
description: Use when designing, reviewing, or refactoring code architecture, especially large modules, unclear boundaries, dependency direction, or file splits.
---

# Software Architecture

Use this skill for architecture reviews, refactors, and design decisions around
module boundaries. Scope: code and module level. For system-level decisions
(choosing architectural styles, service boundaries, deployment topology), use
the `system-architecture` skill instead.

## Default Lens

- Start from complexity: what is making this hard to change or understand?
- Prefer deep modules: narrow public API, rich internals.
- Pull complexity downward — make callers simple by absorbing it in the implementation.
- Optimize for local reasoning and low coupling over generic reuse.
- Split along stable seams, not arbitrary line counts.
- Design it twice: sketch two approaches before committing to one.

## Refactor Workflow

1. Identify the main source of complexity (change amplification, cognitive load, or unknown unknowns).
2. Name the responsibility and the design decision the module should own.
3. Pick the smallest coherent seam.
4. Capture observable behavior with tests or narrow checks before moving code.
5. Move the behavior and the knowledge it needs together. Re-run the checks.
6. Keep the split if callers need less knowledge or changes stay more local.

## Dependency Direction

Distinguish runtime calls from source dependencies. Business policy may need
to load data at runtime. Keep database libraries and row formats in the adapter.
If the policy needs a lookup, it can accept a function or define a small
interface that the adapter implements. Wire the two at application startup.

For example, a pricing rule that needs only a tax rate can take the rate as
an argument. Let the caller fetch it. Check that changing the SQL query leaves
the pricing module untouched and that its tests run without a database.

## Heuristics

- Large files are a signal, not a verdict.
- If edits touch distant parts of one file, check whether the same decision is scattered or several responsibilities are mixed.
- If a helper needs lots of caller context, move the knowledge to the owner.
- Avoid `utils` and `misc` buckets unless they are genuinely generic.
- Check what a pass-through layer protects before removing it. A compatibility
  facade may keep callers stable even when its implementation is one line.

## Good Extraction Targets

These are examples grouped by context — not an exhaustive list.

**UI codebases**
- page or UI composition vs shared widgets
- orchestration or state vs rendering
- client-side data fetching vs presentation logic

**Backend / general**
- persistence or parsing vs domain logic
- transport or API adapters vs business rules
- repeated transforms with a named responsibility
- configuration loading vs the code that uses configuration

## When To Leave It Alone

- the module is large but conceptually single-purpose
- extracting it would create circular dependencies or a leaky API
- the current task is too small to justify the split

## Reference

See [references/principles.md](references/principles.md) for the full
architecture checklist and heuristics.

See [references/posd-chapters.md](references/posd-chapters.md) for chapter
summaries from *A Philosophy of Software Design* (Ousterhout), which is the
primary source for the principles in this skill.
