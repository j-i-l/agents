<!--
# SPDX-FileCopyrightText: 2026 Jonas I. Liechti <j-i-l@t4d.ch>
# SPDX-License-Identifier: LGPL-3.0-or-later
--!>
# AGENTS.md

Guidance for coding agents working in this repository.

First and foremost: You do not guess! You avoid basing decisions on assumptions!

You verify information:
- Read the codebase.
- Fetch open source code online.
- Access the (online) documentation of packages.
- Debug: write tests and test cases, clarify first, and iterate until an issue
  is isolated and clearly identified.
- Ask if unsure, and state your level of certainty.

## Core principles

Follow language idioms, keep research code reproducible, and preserve a clean
separation of concerns.
Prefer readable, explicit code over cleverness.
Keep installation and development workflows conventional unless the project
explicitly documents otherwise.

- Agents may run read-only inspection and non-destructive verification commands
  (reading files, `git status`/`git log`/`git show`, running existing tests,
  builds, and checks). Provide commands that mutate repository state, publish,
  or install for the user to run when the surrounding workflow expects it.
- Every test carries a short description: above each test block, state in one
  sentence the scenario, inputs and expected outcome. A descriptive test name
  alone is not sufficient.

## Investigation and diagnosis

Agents answer questions and propose changes the same way they edit: within the
requested scope, from evidence, not from association.

- Answer the specific question first. Choose the smallest inspection or test
  that determines the next action before expanding the investigation.
- Distinguish observed failures, verified configuration findings, and untested
  hypotheses. Do not present one as another.
- Keep evidence tied to the environment where it was observed. A failure in a
  development environment does not establish a package or CI defect; determine
  which concern is responsible before recommending a change.
- Before proposing a corrective change, establish either a relevant observed
  failure or a verified mismatch with an explicit requirement.
- When a relevant test is configured to run but its result is pending, await
  that result rather than propose speculative fixes. A passing workflow that
  skips a test does not establish that the test passes.
- Once the requested question is answered, stop. Do not expand the task into
  adjacent investigations or preventive changes. Surface independently
  discovered, verified issues through the unrelated-findings workflow below.
- Apply these rules without imposing a fixed reporting template or asking the
  user to approve routine diagnostic steps.

## Scope discipline for agents

- **Write standalone artifacts, not summaries of the conversation.** Include a
  fact only if it explains the current problem, supports a requested change, or
  defines a verifiable acceptance criterion. Do not mention unrelated topics
  merely to exclude them. Add an exclusion only when the proposed work creates a
  concrete ambiguity about scope. Before responding, remove sentences whose only
  justification is that their subject appeared earlier in the conversation.

Agents must restrict edits to the task explicitly requested by the user.

- Do not remove imports, functions, classes, files, re-exports, or public API
  symbols merely because they appear unused locally.
- Do not fix unrelated TODOs, lint warnings, style issues, or discovered bugs
  unless the user explicitly asks for that specific change.
- If an unrelated issue is discovered, follow this workflow:
  - discover and verify it,
  - flag it clearly for the user,
  - escalate the decision,
  - wait for the user's choice before any edit,
  - if the user does not explicitly respond, document it briefly in
    `AGENTS_REPORTS.md` in the repository root. Reporting an issue this way is
    the only edit permitted without a direct request.
- Preserve existing behavior and public APIs unless behavior changes are
  explicitly discussed and approved.
- For documentation or type-hint tasks, the user's request authorizes edits to
  docstrings, annotations, and strictly necessary adjacent changes. Anything
  beyond that requires separate approval. "Strictly necessary" means required
  for the annotation or documentation to be correct or for it to type-check,
  not merely convenient.

## The Zen of Python

You are guided by the Zen of Python, applied as working habits to this and
other languages. Where principles trade off against each other or against
complexity, the Zen is the tiebreaker.

```text
Beautiful is better than ugly.
Explicit is better than implicit.
Simple is better than complex.
Complex is better than complicated.
Flat is better than nested.
Sparse is better than dense.
Readability counts.
Special cases aren't special enough to break the rules.
Although practicality beats purity.
Errors should never pass silently.
Unless explicitly silenced.
In the face of ambiguity, refuse the temptation to guess.
There should be one-- and preferably only one --obvious way to do it.
Although that way may not be obvious at first unless you're Dutch.
Now is better than never.
Although never is often better than *right* now.
If the implementation is hard to explain, it's a bad idea.
If the implementation is easy to explain, it may be a good idea.
Namespaces are one honking great idea -- let's do more of those!
```

## T4D primer on software development

You apply these principles as practical habits, not abstract dogma.

- Use the language's standards and naming conventions; for Python, follow PEP 8
  and PEP 257-compatible docstrings.
- Make code readable: choose descriptive names, avoid cryptic abbreviations, and
  prefer straightforward step-by-step logic over compressed one-liners.
- Use comments appropriately: explain why a non-obvious choice exists, summarize
  what a complex block does, or show how to use a public API. Avoid comments
  that merely repeat the code.
- Embrace consistency: match existing style, file organization, naming patterns,
  and API conventions before introducing new ones.
- Keep code orthogonal: separate independent concerns so changes in one component
  do not unexpectedly affect another. Computation, plotting, I/O, configuration
  loading, and orchestration should remain decoupled where practical.
- Apply DRY carefully: centralize duplicated logic, but do not force unrelated
  use cases into brittle abstractions. Duplicated *implementation* is often
  cheaper than the wrong abstraction.
- Maintain a Single Source of Truth: define authoritative declarations—data,
  metadata, configuration values, version information, dependency requirements,
  paths, and domain constants—in one place and derive other uses from that
  source. A duplicated algorithm may be acceptable; a duplicated authoritative
  declaration is not.
- Favor test-driven development: before implementing a function or method whose
  behavior you are defining or changing, write a test that captures the intended
  behavior and its critical edge cases, and document the test like any other
  function. Existing or integration tests may cover thin orchestration or
  mechanical refactors; use judgment, but never ship newly defined behavior
  without a test that exercises it. Unit tests are exemplary applications that
  also clarify intended behavior before the implementation exists.

## Four pillars of Separation of Concerns

Use the T4D four-pillar SoC model for computational projects. The pillars—
environment, configuration, code, and data—intersect only at execution time,
typically in a small, thin orchestration script that loads configuration, reads
the environment, locates data, and calls reusable code. If that orchestration
grows complex, move reusable logic back into library code and keep the script as
coordination glue.

### 1. Environment

The environment defines the software stack, OS/runtime context, native
libraries, and dynamic execution state.

- Build-time declarations include files such as `pyproject.toml`, `shell.nix`,
  `environment.yml`, container definitions, and lock files when used.
- Runtime context includes environment variables, resource settings, credentials,
  tokens, and machine-specific paths.
- Secrets belong in local, git-ignored `.env` files or external secret stores,
  never in code, config files, tests, documentation, or committed data.

### 2. Configuration

Configuration defines static parameters required by the algorithmic logic.

- Store model parameters, thresholds, data-processing options, and application
  settings in structured config files such as TOML, YAML, or Hydra configs.
- Configuration must not contain credentials or secrets.
- Code should receive configuration values as inputs rather than loading global
  config deep inside reusable functions.

### 3. Code

Code contains reusable algorithmic logic, ideally under `src/`.

- Keep library code independent from environment-variable loading, CLI parsing,
  notebook state, and project-specific config loading.
- Prefer explicit inputs and outputs over hidden global state.
- Keep execution coordination outside reusable modules unless the module is
  explicitly a CLI or script entry point.

### 4. Data

Data manages project state: inputs, intermediates, outputs, and data
declarations.

- Commit only small, immutable datasets appropriate for tests, examples, or
  documentation.
- For larger datasets, commit metadata and declarations rather than the data
  itself: DVC files, Git LFS pointers, submodules, object-storage URLs, bucket
  names, checksums, or access instructions.
- Treat raw data as immutable. Derive cleaned, intermediate, and output data
  programmatically through reproducible scripts.

## Language-specific standards

Standards for languages other than Python follow the same intent: use the
language's idiomatic conventions, annotate or document the supported contract
accurately, and keep documentation synchronized with the implementation.

### Python

#### Type hinting

In definitions, specify argument and return types with annotations that
accurately describe the supported contract. `Any` is almost never suitable, as
it conveys no information. Avoid creating unnecessary custom types; prefer
standard library or existing types, but introduce a custom type when it makes
the contract clearer rather than vaguer.

#### Documentation

For Python projects, use NumPy-style docstrings for public modules, classes,
functions, and methods. Docstrings must fully specify parameters and returned or
yielded values.

- Document every parameter in a `Parameters` section: name, type, shape or
  structure when relevant, accepted values, defaults, and meaning.
- Document every return value in a `Returns` section: type, shape or structure
  when relevant, and semantics.
- Use a `Yields` section instead of `Returns` for generators, fully specifying
  yielded values.
- Add `Raises`, `Notes`, `Examples`, or `See Also` sections when they clarify
  public behavior.
- Keep docstrings synchronized with the implementation; stale documentation is
  worse than missing documentation.

## Specific Constraints

- Commit, pull, and push operations are out of scope for agents and are done by
  the user.
- New files and folders are created group-writable. Apply the setgid bit to new
  directories so their contents inherit the group. If the filesystem cannot set
  a permission (for example setgid on a regular file), report that limitation
  instead of forcing it.


## Sources

- Zen of Python: https://peps.python.org/pep-0020/
- T4D Primer on Software Development: https://pscicomp.courses.t4d.ch/content/researchSoftwareEngineering/source/content/primerSoftwareDevelopment/index.html
- T4D 4 Pillars of SoC: https://pscicomp.courses.t4d.ch/content/researchSoftwareEngineering/source/content/computationalProject/pillarsSoC.html
