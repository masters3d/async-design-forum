---
id: SEE-0001
title: "Design process: Search, Drive, Renew"
status: proposed
owners: ["@masters3d"]
authors: ["@masters3d", "Copilot"]
repos: ["masters3d/async-design-forum", "masters3d/SoftwareEE", "masters3d/masters3d.github.io", "masters3d/ingenio", "masters3d/dactyl-cc"]
created: 2026-12-05
decided:
supersedes:
superseded_by:
---

# SEE-0001: Design process: Search, Drive, Renew

Design issue: [#7](https://github.com/masters3d/async-design-forum/issues/7), moved from [masters3d/SoftwareEE#1](https://github.com/masters3d/SoftwareEE/issues/1)

> [!NOTE]
> **Proposed, not accepted.** This design began in SoftwareEE ([SoftwareEE#2]) and moved here with its history in [#8]. It was then amended to match the gallery that [SoftwareEE#6] built. The amendment drops hand-written Library cards, crawlability levels, and the rolling Renew PR. The earlier text is in this file's history.
>
> The requirements behind this forum are in [What are the requirements for a design process?](https://github.com/masters3d/async-design-forum/discussions/4) (2022).

## Summary

Designs across my repositories are written, decided, implemented, and kept true on GitHub using three modes:

- **Search** turns a problem into an accepted design.
- **Drive** turns an accepted design into owned, tracked work in the repositories that implement it.
- **Renew** compares what was released with what was intended, and sends the differences back to Search or Drive.

Designs live in this repository, the **workshop**. Reality lives in [SoftwareEE](https://github.com/masters3d/SoftwareEE), the **gallery**: a crawler reads each participating repository from GitHub every week and records what is released, what is waiting, and how the work got there. Any author, human or agent, starts from those facts instead of rediscovering them.

## Problem

1. **Designs have no common shape or home.** Ideas live in notes, issues, or one repository's docs. There is no consistent template, decider, or status.
2. **Context is rediscovered, not shared.** Every new design, and every agent session, re-reads code across repositories to learn what exists. Nothing durable holds that knowledge.
3. **Designs rot after merge.** The implementation moves on and the document doesn't. The [Rust RFC process][rust] says it plainly: "we cannot expect every merged RFC to actually reflect what the end result will be". A stale design misleads more than a missing one.
4. **The loop is invisible.** Nothing shows whether a repository's recent work was exploring, building, or maintaining, or how much of it agents did. So nobody can see where Search was skipped or where Renew is missing.

An earlier attempt to automate design generation, ingenio's INGENIO-1 cognitive CI (see [Context](#context)), showed that producing documents is easy and producing signal is not.

## What better looks like

Goals:

- A problem becomes a reviewable design from one issue form, drafted by a person or an agent.
- Every design has one hub, its issue. The hub shows the discussion, the design PR, implementation work in any repository, and any drift.
- Every participating repository appears in [the state of the world](https://github.com/masters3d/SoftwareEE/blob/main/library/state.md): what it released, whether checks pass, what has landed but isn't released, and what is open. Every fact links to its source.
- The loop is visible. Anyone can see how each participating repository's recent changes split across Search, Drive, and Renew, who made them (a person, an agent, or both), and which ones trace to a design.
- When design and implementation disagree, exactly one issue says so, and a person resolves it.
- Agents take on more of each mode over time through explicit grants written into this design.

Non-goals:

- Replacing code review, issue tracking, or project management.
- Making this process about Quest Engine. Search, Drive, and Renew are borrowed vocabulary.
- Unattended autonomy. People own decisions.
- Describing private repositories in a public gallery.
- Describing how to work in a repository. Its own README and `AGENTS.md` do that.

## Context

**Lineage.** In [ingenio](https://github.com/masters3d/ingenio), the Objective Function has three sub-pillars, each with a guiding question. This design gives each one a GitHub workflow.

| ingenio sub-pillar | Guiding question | Here |
|---|---|---|
| Search (prospective) | What does better look like, together? | Proposing and deciding designs |
| Drive (actuation) | What can we each control, and how do we share it? | Owning and implementing designs, with an explicit agent action space |
| Renew (retrospective) | Are we still aligned? | Detecting and resolving drift between design and reality |

This design also borrows from other ingenio pillars:

- trust gradients: agents first suggest, then open PRs, then merge
- crawl, index, and refresh with staleness detection, from Contextual Awareness
- "never automate inefficiency" and Jidoka, from Systematic Improvement

**Lessons from INGENIO-1 cognitive CI** (ingenio, September 2025). INGENIO-1 was an automated issue → spec → PR pipeline.

| What happened | Rule here |
|---|---|
| 28 of the 37 `VISION.md` files in `specs/` are the same generated text with only the issue title changed | A person reviews generated designs; leftover template text blocks review |
| An hourly cron produced 31 "Process issues and update cognitive context" commits | Write only when facts change |
| `git add .` committed session metadata; [ingenio#44](https://github.com/masters3d/ingenio/pull/44) contained only `SESSION_CONTEXT.yml` | Commit deliverables only |
| Overlapping triggers raced and opened duplicate PRs | One concurrency group per workflow; idempotent outputs |
| Fix and analysis notes piled up at the repository root | Working notes live in the PR or issue that needed them |

**Prior art.** These processes share a pattern: numbered documents, a template, an explicit status, a named decider, and asynchronous review.

- [Swift Evolution][swift]
- [Rust RFCs][rust]
- [Oxide RFDs][oxide]
- [Go proposals][go]
- [Google design docs][google]
- [ADRs][adr]
- [design reviews in Microsoft's engineering playbook][ms]

None of them mechanically checks that an accepted design is still true. The gallery supplies the facts for that check. A person makes the comparison until it is worth automating.

## Proposal

### Principles

1. **Intent and reality are separate artifacts.** Designs, in the workshop, record intent. Exhibits, in the gallery, record reality. Renew compares them, and neither silently overwrites the other.
2. **People own decisions; automation owns facts.** Automation proposes, and a human owner decides.
3. **Pull, don't push.** A central crawler reads participating repositories. A repository joins with one registry entry and installs nothing.
4. **Signal over volume.** If nothing changed, nothing is written. Each drift gets exactly one issue.
5. **Everything is a GitHub artifact.** Issues, PRs, files, labels, and Actions. No side database, no wiki.
6. **Earn automation.** Do a step by hand until it is clearly useful, then automate it: question, delete, simplify, accelerate, automate.
7. **Trust is explicit and grows.** Each mode states what agents may do unattended. Grants expand only by amending this design.
8. **Respect visibility.** The public gallery describes public repositories only.

### The loop

```mermaid
flowchart LR
  Q([Design issue]) --> S
  S["Search<br/>design PR in designs/"] -->|"merge = accepted"| D["Drive<br/>sub-issues in target repos<br/>PRs say Implements: SEE-NNNN"]
  D -->|"code lands"| R["Renew<br/>crawl into the gallery,<br/>check verification signals"]
  R -->|"the state of the world grounds new designs"| S
  R -->|"drift: amend or supersede"| S
  R -->|"drift: fix implementation"| D
```

### Design identity

- Every design starts as an issue in this repository, opened with the [Design request][form] form. This is the **design issue**.
- The issue number is the design ID. For example, issue #12 is `SEE-0012`, stored at `designs/SEE-0012-<slug>.md`.
- IDs never collide and need no coordination. Go proposals (issue numbers) and Rust RFCs (PR numbers) work the same way.
- The design issue stays the hub for the design's whole life:
  - discussion during Search
  - implementation sub-issues during Drive
  - drift sub-issues during Renew

### Search

*What does better look like?*

1. **Request.** Open a design issue with the [Design request][form] form. It gets the labels `design` and `mode:search`.
2. **Draft.** A person, or Copilot coding agent assigned to the issue, copies [TEMPLATE.md](TEMPLATE.md) to `designs/SEE-NNNN-<slug>.md`. Before writing, the drafter reads [the state of the world](https://github.com/masters3d/SoftwareEE/blob/main/library/state.md) for the affected repositories and any related designs, and links to them rather than restating them.
3. **Open the PR.** The PR body starts with `Proposes: SEE-NNNN` and mentions the design issue. A draft PR is still being written. Ready for review means the author wants a decision.
4. **Exit criteria**, checked in review:
   - The problem and goals are agreed.
   - There are at least two alternatives, one of them "do nothing".
   - Every affected repository is listed in `repos:`.
   - Every Verification signal is something a script could check.
   - No template text is left over.
5. **Decision.**
   - To accept, the owner approves, the last commit sets `status: accepted` and `decided:`, and the PR is merged.
   - To reject, the owner closes the PR with a short reason and closes the design issue as not planned.
   - Rejected designs stay findable through the `design` label.

### Drive

*Who does what, with what authority?*

1. **Mark the mode.** On acceptance, the design issue's label changes from `mode:search` to `mode:drive`. In v1 this is done by hand.
2. **Break down the work.** Each step of the design's Drive plan becomes a sub-issue in the repository where the work happens; GitHub supports cross-repository sub-issues. Each sub-issue is assigned to a person or to Copilot coding agent.
3. **Reference the design.** Every implementing PR, in any repository, has a line in its body that starts with `Implements:` and names the design. See [PR reference lines](#pr-reference-lines). This is the one convention a target repository needs for traceability, and it is what the crawler reads.
4. **Agent action space (v1).** Agents may create branches, open PRs, and comment. People review and merge.
5. **Close the hub.** When every sub-issue is closed and every Verification signal that is due passes, the owner closes the design issue as completed.

### Renew

*Are we still building what we intended?*

Renew has an automated half and a manual half. The crawler records reality. A person compares it with the design.

1. **Crawl.** Every Monday, and on demand, SoftwareEE's [Gallery workflow](https://github.com/masters3d/SoftwareEE/blob/main/.github/workflows/gallery.yml) reads every repository in [`library/registry.yml`](https://github.com/masters3d/SoftwareEE/blob/main/library/registry.yml) from GitHub.
2. **Record.** The crawler writes two exhibits and commits them to `main` only when reality changed. Nobody edits them by hand, and SoftwareEE's checks fail if an exhibit doesn't match what the crawler wrote.
3. **Look at the findings.** The state of the world lists what needs a person: changes waiting for a release, releases that aren't on the default branch, failing checks, and failed deployments.
4. **Compare.** After a design ships, a person checks its Verification signals and records the result in its As-built section, in a `Renews:` PR. The result is a fact, not a design status:
   - **verified**: every signal that is due passes
   - **drifted**: at least one signal that is due fails
   - **stale**: a signal that is due could not be evaluated

   A signal that isn't due yet doesn't count. A drifted design gets one issue, `Drift: SEE-NNNN`, with the labels `mode:renew` and `drift`, as a sub-issue of the design issue.
5. **Resolve.** A person picks one of three outcomes:

   | Resolution | Change | Back to |
   |---|---|---|
   | Amend the design to match reality | PR with `Renews: SEE-NNNN` | Search |
   | Fix the implementation | PR with `Implements: SEE-NNNN` in the target repository | Drive |
   | Replace the design | New design issue; the new design sets `supersedes: SEE-NNNN` | Search |

### Status

The `status` field in front matter records **decisions only**, so it changes only through reviewed PRs.

```mermaid
stateDiagram-v2
  [*] --> proposed: design PR opened
  proposed --> accepted: owner merges
  proposed --> [*]: PR closed, rejected
  accepted --> superseded: newer design accepted
  accepted --> withdrawn: owner withdraws
```

Progress and verification are facts, so they stay out of `status`:

- **Progress** is shown by the design issue's sub-issues, which GitHub tracks natively.
- **Verification** (verified, drifted, or stale) lives in the design's As-built section.

### PR reference lines

A PR body names each design it touches on its own line, at the start of the line.

| Line | Mode | Meaning |
|---|---|---|
| `Proposes: SEE-NNNN` | Search | A new design, or a change of intent to an existing one |
| `Implements: SEE-NNNN` | Drive | Implements all or part of an accepted design |
| `Renews: SEE-NNNN` | Renew | Brings an accepted design in line with reality |
| `Design: none` | — | No design applies (most small changes) |

Outside this repository, link to the design or its issue instead of using the bare ID, for example `Implements: https://github.com/masters3d/async-design-forum/issues/7`. The crawler ignores HTML comments and accepts either form. A PR with no reference line needs no change; the crawler infers its mode and doesn't count it as traced.

### The gallery

[SoftwareEE](https://github.com/masters3d/SoftwareEE) holds no designs, plans, or hand-written descriptions, and its checks reject them. It has two exhibits:

- [`library/state.md`](https://github.com/masters3d/SoftwareEE/blob/main/library/state.md), the state of the world, shows what each repository released, what is unreleased or open, whether checks pass, and the findings.
- [`library/loop.md`](https://github.com/masters3d/SoftwareEE/blob/main/library/loop.md) sorts each repository's changes from the last year into Search, Drive, and Renew, with the evidence for each. A change with a reference line is traced. Any other mode is a best guess from labels, files, commit type, or title.

To add a public repository, open a PR that adds it to [`library/registry.yml`](https://github.com/masters3d/SoftwareEE/blob/main/library/registry.yml).

### Roles

| Role | Who | Does |
|---|---|---|
| Owner | @masters3d, via [CODEOWNERS](../.github/CODEOWNERS) | Accepts or rejects designs; resolves drift |
| Author | Person or agent | Drafts and revises designs |
| Implementer | Person or agent | Works Drive sub-issues |
| Crawler | SoftwareEE's Gallery workflow | Records facts; never decides |

### GitHub mapping

| Concept | GitHub primitive |
|---|---|
| Design hub | Issue from the [Design request][form] form; labels `design` and `mode:*` |
| Design document | `designs/SEE-NNNN-<slug>.md` with YAML front matter |
| Review and decision | PR; CODEOWNERS requests the owner's review; merge accepts, close rejects |
| Implementation work | Cross-repository sub-issues of the design issue |
| Traceability | PR reference lines |
| Agent instructions | [`AGENTS.md`](../AGENTS.md), read by Copilot coding agent and other agents |
| Gallery | `library/state.md` and `library/loop.md` in SoftwareEE, for the repositories in `library/registry.yml` |
| Crawler | GitHub Actions workflow in SoftwareEE: weekly and `workflow_dispatch` triggers |
| Drift | One issue per design; `drift` label; sub-issue of the design issue |
| Propagation (later) | Default PR template in `masters3d/.github`; autolink `SEE-` to this repository's issues |

Copilot Automations are scoped to one repository, so they can't crawl across repositories. They do fit in-repository steps later, such as drafting a design when a request arrives.

## Alternatives considered

1. **Do nothing.** It costs nothing, and every problem above remains.
2. **Central designs, no crawler.** Designs live here and reality is described by hand. This is simple, but it relies on discipline, which is exactly what decays.
3. **Repository-local designs only.** Each repository keeps its own `designs/`. Context stays siloed, cross-repository designs have no home, and nothing shows the whole system.
4. **Wiki or external tool.** It isn't versioned with code, isn't reviewed in PRs, and is invisible to agents working in a repository.
5. **Fully autonomous pipeline** (issue → generated design → auto-merged PR), as in INGENIO-1. This was already tried, with the results listed in [Context](#context). It stays the far end of the trust gradient, approached one explicit grant at a time.

6. **Library cards.** The first version of this design gave each repository a card with its purpose, build steps, and crawlability level, starting with hand-written ones. Cards repeat each repository's README and `AGENTS.md`, and hand-written ones go stale. Releases, checks, and open work can be read from GitHub instead.
7. **Designs and gallery in one repository.** The first version did this too. It mixes what someone wanted with what is true, which is the confusion this process is meant to remove.

**Chosen: a workshop and a gallery.**

- Designs that span projects live here. A project's own designs can live in its repository.
- The crawler and its exhibits live in SoftwareEE.
- Implementation lives in the target repositories.
- PR reference lines connect them.

## Drive plan

| Phase | Deliverable | Where | Agent may |
|---|---|---|---|
| 0. Bootstrap | This design, the template, issue form, PR template, CODEOWNERS, and AGENTS.md | async-design-forum | Draft; a person merges |
| 1. Gallery | The registry, the crawler, both exhibits, the gallery checks, and the weekly crawl | SoftwareEE | Draft; a person merges. The weekly crawl commits exhibits on its own. |
| 2. Use it | Reference lines in every registry repository; a second design through the form | All registry repositories | Draft designs and open PRs; a person merges |
| 3. Automate the comparison | A new design, if comparing by hand proves useful: a machine-readable form for signals, and drift issues | Decided by that design | Decided by that design |
| 4. Propagate | Default PR template in `masters3d/.github`, `SEE-` autolinks | All participating repositories | Decided by amendment |

Phase 3 waits until people have compared a few designs by hand (principle 6).

## Verification

Each signal is written so a script can check it. A signal counts only once it is due.

| Signal | Due | Check |
|---|---|---|
| Search entry point | On acceptance | `.github/ISSUE_TEMPLATE/design-request.yml` exists |
| Template | On acceptance | `designs/TEMPLATE.md` exists and contains the headings Problem, Alternatives considered, Verification, and As-built |
| Decision authority | On acceptance | `.github/CODEOWNERS` assigns an owner to `*` or `designs/` |
| Reference lines | On acceptance | `.github/pull_request_template.md` contains `Proposes:`, `Implements:`, and `Renews:` |
| Gallery is complete | On acceptance | `library/state.md` and `library/loop.md` have a section for every repository in `registry.yml` |
| Gallery is current | On acceptance | A scheduled Gallery run succeeded within the last 8 days |
| Traceability in use | 90 days after acceptance | Each registry repository has at least one merged PR with a reference line |
| Process is used | 90 days after acceptance | At least one design other than SEE-0001 was accepted through the Design request form |

## Open questions

1. **Testbed.** Resolved: a few repositories that together show the whole loop. They are masters3d.github.io (the blog), ingenio (where the vocabulary started), dactyl-cc (a recent rewrite), SoftwareEE itself, and this forum. Other repositories, such as the ZMK keyboard configs, join through a registry PR when they're active.
2. **Repository-local designs.** They're allowed. How should they be identified, so that they don't collide with `SEE-` IDs?
3. **Private repositories.** Resolved by [SoftwareEE#6]: excluded, because the exhibits are public.
4. **Cross-repository identity.** Reading public repositories needs only `GITHUB_TOKEN`. The weekly crawl needs nothing more. Creating drift issues in other repositories would need a GitHub App or a fine-grained token. Decide in Phase 3.
5. **Copilot Automations.** They aren't enabled on this repository today. Should they be enabled for in-repository steps?
6. **Publishing.** Is `library/` on GitHub enough, or should the gallery also be published with GitHub Pages?
7. **Design IDs here.** A design's ID is its issue's number, but this design's hub moved to [#7](https://github.com/masters3d/async-design-forum/issues/7). Resolved 2026-12-26: it keeps SEE-0001, as the one exception.
8. **This forum's site.** GitHub Pages published this forum from `async_v1`, a 2022 design dashboard that `main` doesn't have. Resolved 2026-12-26: publish from `main`, so the site shows the README and the designs.

## As-built

*Maintained in `Renews:` PRs after acceptance.*

Last checked 2026-12-27, before acceptance, so no signal is due and there is no result yet.

| Signal | Today | Evidence |
|---|---|---|
| Search entry point | Passes | `.github/ISSUE_TEMPLATE/design-request.yml` exists |
| Template | Passes | `designs/TEMPLATE.md` has all four headings |
| Decision authority | Passes | `.github/CODEOWNERS` assigns `*` to @masters3d |
| Reference lines | Passes | `.github/pull_request_template.md` names all three lines |
| Gallery is complete | Passes | Both exhibits have a section for each of the 5 registry entries |
| Gallery is current | Not yet | No scheduled run has happened since [SoftwareEE#6] merged on 2026-12-26 |
| Traceability in use | 2 of 5 repositories | [SoftwareEE#6] and [#8] |
| Process is used | Not yet | SEE-0001 is the only design |

Phases 0 and 1 are built, in [#8] and [SoftwareEE#6]. Phase 2 has started.

[#8]: https://github.com/masters3d/async-design-forum/pull/8
[SoftwareEE#2]: https://github.com/masters3d/SoftwareEE/pull/2
[SoftwareEE#6]: https://github.com/masters3d/SoftwareEE/pull/6

[form]: https://github.com/masters3d/async-design-forum/issues/new?template=design-request.yml
[swift]: https://github.com/apple/swift-evolution/blob/main/process.md
[rust]: https://github.com/rust-lang/rfcs#readme
[oxide]: https://oxide.computer/blog/rfd-1-requests-for-discussion
[go]: https://github.com/golang/proposal#readme
[google]: https://www.industrialempathy.com/posts/design-docs-at-google/
[adr]: https://github.com/joelparkerhenderson/architecture-decision-record
[ms]: https://github.com/microsoft/code-with-engineering-playbook/tree/main/docs/design/design-reviews
