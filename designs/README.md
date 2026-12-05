# Designs

This folder holds intent: what we decided to build, and why. The process that governs it is [SEE-0001](SEE-0001-design-process.md). A design is a snapshot of intent at one moment. What was actually released is in [SoftwareEE's state of the world](https://github.com/masters3d/SoftwareEE/blob/main/library/state.md), which a crawler keeps true.

A design's number is its design issue's number, so issue #12 is `SEE-0012`. SEE-0001 is the exception: it kept its number when it moved here from SoftwareEE.

| ID | Title | Status | Owners |
|---|---|---|---|
| [SEE-0001](SEE-0001-design-process.md) | Design process: Search, Drive, Renew | proposed | @masters3d |

Update this table in your design PR. Renew will generate it once it is automated.

## Propose a design

1. Open a [Design request](https://github.com/masters3d/async-design-forum/issues/new?template=design-request.yml). Its issue number is your design ID.
2. Copy [TEMPLATE.md](TEMPLATE.md) to `SEE-NNNN-<slug>.md`. Before filling it in, read [the state of the world](https://github.com/masters3d/SoftwareEE/blob/main/library/state.md) for the repositories it touches.
3. Open a PR whose body starts with `Proposes: SEE-NNNN` and mentions the design issue. Mark the PR ready for review when you want a decision.
4. The owner either accepts the design or closes the PR with a reason. To accept, the owner sets `status: accepted` and `decided:`, then merges.
