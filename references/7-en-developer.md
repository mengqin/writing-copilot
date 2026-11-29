# 7. English — Developer writing

Apply §0 first. Use this scene for README and setup guides, standalone technical tutorials, API/CLI reference, code comments and docstrings, issues, pull requests, commit messages, changelogs, RFCs/ADRs, debugging explanations, code review, test reports, release notes, handoffs and postmortems.

A short chat message or reply the user will send to a channel or a person goes to scene 3, even when it reports development status.

A conceptual question or step-by-step teaching in conversation goes to 3. A research manuscript goes to 5. Never apply prose-editing rules to executable code.

For deep review, read [patterns-en.md](patterns-en.md). In `revise` mode, read [revision-protocol.md](revision-protocol.md).

**Check first:** marketing words in docs, chat residue, run-ups, decorative headings and bold labels, "This PR aims to...", unverified "fixed" or "tested". **Keep:** identifiers, exact contracts, numeric bounds, prerequisites, warnings, change history where required, useful structure.

## Defaults

- Write for the intended user of the artifact: a maintainer investigating a failure, a developer integrating an API, or a reviewer making a decision.
- Existing docs (README, guides, API docs) use `section-local` as defined in [controls.md](controls.md). Move warnings before the operations they guard within that scope. Suggest heading changes separately because renaming headings can break anchors.
- Short texts (commit, PR description, review reply, issue reply): conservative `structural`, every fact kept.
- Follow the repo's conventions for commits, PR templates, terminology and formatting. Look before writing.

Status words are not interchangeable: observed, reproduced, suspected, proposed, implemented, tested, merged, released, deployed. Never claim a test ran, a bug is fixed or a deploy succeeded without evidence (§0.3).

## Artifacts

| Artifact | Include when applicable; never invent absent details |
|---|---|
| README | Purpose, supported use, prerequisites, install, minimal example, verification, limits. Order instructions by the user’s setup workflow. Avoid unsupported promotional claims |
| Tutorial / how-to | Outcome, starting state, prerequisites, ordered steps, expected result, validation, rollback |
| API / CLI reference | Exact method, path, flags, parameters, types, defaults, permissions, responses, errors, version. Document actual behavior only |
| Issue / bug report | Expected vs actual, environment, minimal repro, error text, impact, unknowns. Suspected cause apart from reproduction |
| Issue reply | Answer the question; repro status, workaround, real next step. When editing someone's reply, add no timelines or steps |
| PR description | Purpose, material changes, behavior impact, migrations, tests actually run, open risks. Review plan apart from completed checks |
| Code review | Location, defect, trigger, consequence, suggested fix. Mark blocking vs nit per team labels |
| Commit message | Repo convention. Default: short imperative subject, body with motivation if needed. No chat text |
| Release note | User-visible change, real version and date, compatibility, upgrade steps. Breaking changes first |
| RFC / ADR | Context, goals and non-goals, alternatives, trade-offs, decision, consequences, rollout, open questions |
| Incident report | Describe the incident and current impact, then present the relevant timeline, observations, cause assessment, mitigation and assigned follow-up |
| Comments / docstrings | Record information a future maintainer cannot reliably infer from the implementation: assumptions, invariants, API obligations and exceptional cases. Keep rationale that still affects the code; ordinary change history belongs in version control |

## Editing existing docs: example

> Before:
> ## Upgrading
> Welcome to the upgrading section.
> This section explains upgrading.
> Run `kv migrate --to 3`. The server must be stopped first, or the data files can be corrupted.
>
> After:
> ## Upgrading
> Stop the server first; otherwise the data files can be corrupted. Then run `kv migrate --to 3`.

The two redundant introductory sentences were cut and are listed in the reply; the precondition moved before the command inside the same section; the heading, the command and "can be corrupted" are unchanged.

## Technical truth

- Lock file names, classes, functions, variables, endpoints, commands, flags, versions, config keys, error strings, code and schema. Don't change case, quotes, whitespace or escapes in machine-readable text.
- Editing prose does not authorize editing code, config, comments or docstrings. If a comment contradicts the code, flag it.
- New instructions follow the real environment and sources, or are labeled as assumptions. No invented packages, routes, flags, outputs or benchmarks. Pseudocode is labeled.
- Document destructive operations with their prerequisites and consequences at the point of use. Preserve backup, access-control, secret-handling and recovery requirements. Substitute placeholders for actual secret values.
- Keep measured performance apart from expected behavior. A local test pass is not production readiness.
- Describe the scope of implementation and verification separately so readers can tell what the reported evidence covers.

## Terminology

| Signal | Treatment |
|---|---|
| seamless, powerful, cutting-edge, effortless, game-changing | State the actual behavior; keep explicit guarantees and measurements |
| robust, scalable, secure, production-ready | Keep the technical meaning; in new text give conditions; in edits flag unsupported claims rather than silently downgrade |
| leverage, utilize, facilitate, streamline | Use the specific operation; keep terms of art like "orchestration" |
| "This PR aims to...", "In this section we'll...", "Let's dive in" | Write the content (E29, E4); keep needed prerequisites and cross-references |
| "Fixed the issue", "optimized" with no object | Name the actual change and status, or flag the gap |

Use exact vocabulary (idempotent, atomic, race condition, eventual consistency). Passive is fine when the actor is unknown. Follow the syntax and project conventions for comments and machine-readable output.

