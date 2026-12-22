---
# isaac-hpnz
title: 'isaac-vault: script packaging (pinned jars, root-owned install and wrapper)'
status: draft
type: task
tags:
    - needs-review
created_at: 2026-12-22T17:27:34Z
updated_at: 2026-12-22T17:27:34Z
parent: isaac-9dqz
---

From isaac-nuww review (2026-12-22): packaging is manual and the step most likely to be skipped. Script it. Must never run from an agent checkout.

## Proposed acceptance (Zane, 2026-12-22) — NOT yet approved by Micah

- One script in isaac-vault (`bin/package`), run as root, taking a full 40-hex commit SHA. Branches, tags and short SHAs are refused.
- It is run from a root-owned copy fetched by SHA, never from a checkout: it refuses if its own path or any parent is not root-owned or is group/other-writable.
- It fetches the source itself from GitHub at that SHA into a root-owned directory. It takes no source path from the caller.
- Dependency resolution and jar building run as an unprivileged build user that is not the agent user. Root never runs the Clojure CLI or npm.
- Installs jars (src + resources as one jar), Node sidecar with `npm ci --ignore-scripts`, and the `isaac-vault` wrapper (fixed paths, `ulimit -c 0`): root-owned, no group/other write, no ACLs.
- Refuses a Java, Node or Tailscale path that fails the same trust check setup applies.
- Installs into a per-SHA directory; an existing one is never overwritten. A failed run leaves no wrapper pointing at a partial install.
- Prints the `:java` and `:classpath` values for the setup config. Does not run setup or touch tokens, users or launchd.

Observed on the host 2026-12-22: Temurin 21 java is root-owned; node and tailscale resolve to Homebrew under /opt/homebrew (owned by zane), so setup preflight would refuse them.

Decision (2026-12-22, Micah): 7-scenario plan approved ("sounds good"), features/packaging/packaging.feature. Scenarios are reviewed one at a time.
