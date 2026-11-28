# Structure and Refactoring

**Rule ID:** `QUALITY-STRUCTURE-REFACTORING`  
**Status:** Active.  
**Applies when:** A file or function grows materially, structural extraction is implemented, planned, reviewed, or diagnosed, or the task is a refactor.  
**Required pages:** `CORE-OPERATING-CONTRACT`, `CORE-CHANGE-SAFETY`, `DOC-COMMENTS-DOCSTRINGS`  
**Overrides:** None.  
**Ruleset version:** `2.10.0`.  
**Updated:** `2026-11-28`.  
**Root router:** [../../ai-agent-dev-rules.md](../../ai-agent-dev-rules.md).

## Size metrics

- **Effective code lines:** Non-empty source lines excluding comments, docstrings, and blank lines.
- **Physical lines:** All lines.

| File type | Target effective | Hard effective | Target physical | Hard physical |
| --- | ---: | ---: | ---: | ---: |
| Python | 350 | 500 | 700 | 950 |
| JavaScript / TypeScript | 350 | 500 | 750 | 1000 |
| React / UI component | 300 | 450 | 800 | 1050 |
| Java / C# | 400 | 600 | 850 | 1100 |
| Commentable configuration | 160 | 280 | 350 | 550 |
| Non-commentable data | 160 | 280 | 250 | 400 |

A target threshold triggers a structural review. A hard threshold prohibits adding further unrelated complexity without a documented extraction approach. The approach MAY be concise task notes; the core planning risk criteria determine whether a durable plan and operator approval are required. An existing oversized file does not authorize broad refactoring during an unrelated task.

Generated files, migrations, schemas, fixtures, translations, snapshots, declarative mappings, and tool-owned outputs require explicit repository-specific interpretation. Never delete useful documentation to reduce physical line count.

## Functions and nesting

- Target one responsibility per function.
- More than 50 effective code lines or more than three nested control levels triggers extraction review.
- Framework-required declarative structures, state machines, and cohesive mappings MAY justify an exception when splitting would reduce clarity.
- Extracted helpers MUST be named by responsibility and documented.

## Extraction order

For tightly coupled code, prefer:

1. Improve names and documentation.
2. Extract large inline logic or JSX into named internal helpers, components, classes, or objects in the same file.
3. Extract shared file-local configuration in the same file.
4. Create a separate file only when reuse, size, independent responsibility, tests, state, data contracts, or dependency boundaries justify it.

Do not create many tiny files for fragments meaningful only inside one parent. Navigation cost is a design cost.

## Reusable capability interfaces

When multiple apps, packages, platforms, or interchangeable providers use the same capability, SHOULD define a small typed interface or protocol in the package that owns its semantics. Consumers depend on that contract; concrete implementations are injected at the composition boundary. Prefer this pattern for AI-chat history and provider transport, durable storage, remote data access, notifications, and similarly reusable external capabilities. Supply a test implementation or fake and contract tests when practical.

An interface MUST describe domain operations, ownership, failure behavior, and relevant lifecycle guarantees rather than merely rename SDK methods. Reuse an existing suitable contract before adding another. Do not force unrelated key-value, binary, transactional, and change-feed behavior into one generic CRUD interface, or add an interface for a one-off internal helper with no meaningful boundary. For persisted data, follow [Persistence ownership and synchronization](persistence-and-sync.md), which sets the stronger storage boundary.

## Assistants for multiple audiences

- Derive the current audience and permitted actions from trusted capabilities.
  Use the application's shared typed boundaries for navigation, scoped data
  access, and conversation storage. Keep private context inside the
  authorized session and discard it on identity or scope changes.
- Keep reviewed how-to content and translations with the workflow they
  describe. Resolve actions through the workflow's normal guards.
- Test allowed and denied journeys after authentication, role, and scope
  changes. Carry these contracts into reusable provisioning and verify that
  an explicitly disabled assistant stays off.

## Lifecycle coordination

- A lifecycle action with multiple coupled effects, such as cancelling
  scheduling, persisted state, background work, and visible platform state,
  SHOULD expose one named orchestration boundary used by every entry point.
- The orchestration boundary SHOULD be idempotent and MUST define whether
  cleanup is sequential, concurrent, best-effort, or fail-fast.
- Keep platform, persistence, and UI cleanup primitives separate and
  independently testable; the coordinator owns completeness and ordering, not
  their internal implementation.
- Do not introduce a generic lifecycle helper when the operations do not form
  one cohesive state transition. Local, explicit code remains preferable for a
  one-off sequence with no omission or reuse risk.

## Refactoring protocol

1. Identify the behavior and public boundaries that must remain stable.
2. Run a useful baseline when available.
3. Make one coherent structural step at a time.
4. Preserve imports, API contracts, side effects, ordering, accessibility, and error behavior.
5. Update tests and documentation with the new structure.
6. Check circular dependencies and configuration references.
7. Validate after the refactor.

Refactoring MUST NOT silently change behavior unless the task explicitly combines a refactor with a behavior change and tests document that change.
