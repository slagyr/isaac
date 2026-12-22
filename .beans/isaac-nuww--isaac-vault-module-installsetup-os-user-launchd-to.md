---
# isaac-nuww
title: 'isaac-vault: module install/setup (OS user, launchd, token handoff)'
status: in-progress
type: feature
priority: normal
tags:
    - needs-review
created_at: 2026-12-18T23:12:16Z
updated_at: 2026-12-22T17:28:54Z
parent: isaac-9dqz
blocked_by:
    - isaac-ajhc
    - isaac-j3c1
---

isaac modules setup vault-broker: create broker user, launchd daemon, read service-account token from tty into broker-owned Keychain/file, then purge token from Isaac env and ~/.config/op. Micah runs sudo once. Passkey registration at a local prompt.

## Requirements from isaac-ajhc review (Micah, 2026-12-21)
- Audit witness: install wires the broker's stdout checkpoints (seq + digest) to a separately owned append-only collector, with an alert on missing checkpoints. Without it the audit chain cannot prove it was not truncated.
- The approval page is served on its own tailnet-only port, never under the Funnel host path. The configured approval origin is that exact origin, port included.
- Token handoff moves the 1Password service-account token to the broker OS user (mode 600), and removes it from the agent user's reach.

## Scope (isaac-vault)
- `isaac-vault setup`, run once by Micah with sudo. Behind a host seam (users, files, launchd, terminal) so tests use a fake host; the real adapter shells out to `dscl`/`launchctl`/`chown`.
- Creates the broker OS user (no login shell) and a launchd daemon running as that user. No token in argv, env or the plist.
- Reads the 1Password service-account token from a terminal only; writes it to a broker-owned mode-600 file in a mode-700 broker home (what `config/load!` already requires).
- After writing, scans every place the agent user can read (its env as launched by Isaac, `~/.config/op`, `~/.config/isaac/op-token`, `~/.isaac/config/**`) and fails naming each place the token still sits. Setup does not delete Micah's files; it tells him.
- Refuses an approval origin equal to the Funnel origin: the approval page must have its own tailnet-only port (j3c1 decision 1 condition).
- Audit witness: a separate `_isaacwitness` user collects the daemon's `audit/checkpoint` stdout lines into an append-only file it owns; `isaac-vault witness check` reports gaps and logs `:witness/missing-seq`.
- First passkey registration with a one-time code printed at the terminal; registration closes after one key. `isaac-vault revoke-key <id>` from a root terminal.

## Acceptance
- The 11 `@wip` scenarios in isaac-vault `features/setup/setup.feature` pass with `@wip` removed. No other .feature changes.
- `bb ci` green, gitleaks clean.

## Review checklist (Micah)
- j3c1 items 3, 9, 10, 12; the token never appears in argv/env/logs/output.
- Run the real `sudo isaac-vault setup` yourself; the machine never runs sudo.

## Leftovers
- Dropping the 1Password desktop-app CLI integration for the agent user (j3c1 decision 3) is a manual step in 1Password settings; setup can only detect it. Documented in README, not automated.
- Approver passphrase for terminal approve is set by isaac-mr6o.
- The real launchd/dscl adapter is exercised by Micah's own setup run, not by CI.

feature-baseline: isaac-vault 7dbcfbe60a61a293a1cf77bd74c9f02c0617dee8
feature-blob: isaac-vault features/setup/setup.feature 3d7ea8b55af1bc295fe66dc354183af711e8f03d


## Worker checkpoint

Initial setup and witness core pushed to `isaac-vault:bean/isaac-nuww` (`6081288`). Focused specs: 9 examples, 21 assertions; Gitleaks clean. Next: macOS host adapter, passkey enrollment and revocation, then the 11 frozen scenarios and gate. The parent and threat model require Micah’s review before merging token handling and the OS-user boundary. No sudo, service changes, or live credentials used.


## Worker checkpoint

Implementation pushed to \`isaac-vault:bean/isaac-nuww\` at \`8a6e4a7e2c4ce6bd900f8f74cb858296602c33f4\`. Includes the macOS host adapter and isolated launchd jobs, terminal-only token staging and reachability checks for known locations, dedicated tailnet Serve verification, the independently owned append-only witness with periodic checks, first-passkey enrollment, and root-terminal revocation. The only feature-file change was removing the 11 frozen setup \`@wip\` tags.

Java 21 \`bb ci\` passed: 63 specs and 29 scenarios (11 setup), zero failures, Gitleaks clean. \`bb bean-gate verify isaac-nuww --ref isaac-vault=origin/bean/isaac-nuww\` passed on the pushed candidate. [GitHub branch CI](https://github.com/slagyr/isaac-vault/actions/runs/50858706172) also passed. No sudo, live credentials, service changes, or live browser/vault validation were used. The installer entry point is standalone \`isaac-vault setup CONFIG\`; the current Isaac modules CLI has no setup hook. Keep registry/approval-source glue separate (see isaac-mr6o).

## Held (awaiting human, 2026-12-21)

Escalated to human by **scrapper**@bean-isaac-nuww. Blocking: the parent requires Micah’s explicit security review of token handling and the OS-user boundary before merge. [PR #2](https://github.com/slagyr/isaac-vault/pull/2) is open with Micah requested as reviewer. Review the deployment permissions and the live macOS/Tailscale checks described in the README; only Micah runs the real sudo setup. Resume only on explicit approval; then rebase, rerun CI and the bean gate, and land. The bean remains in-progress with needs-review.

## Review outcome 2026-12-22 (Micah)
PR #2 approved ("Okay, I approve"), taken with the picks put to him. Resume: rebase, rerun CI and the bean gate, land.
- Setup runs from Micah's own terminal with sudo, never through Isaac (replaces the 12-18 Isaac CLI install decision).
- Service users `_isaacvault` and `_isaacwitness`, each with its own launchd job; one host.
- Micah builds and installs pinned root-owned jars and wrapper; script it in a follow-up bean.
- Required before going live: rotate the current token and turn off 1Password desktop CLI integration for `zane`.
- One passkey at enrollment; a second backup key is a follow-up bean.
- Tailscale Serve on its own HTTPS port.


## Landing resumed (2026-12-22)

Scrapper resumed from Micah’s recorded approval to rebase and rerun CI and the bean gate. Deployment remains Micah’s responsibility; this turn will not run sudo or touch live services or credentials.


## Landed on main (2026-12-22)

main-sha: isaac-vault c10676f6d34a53f30d3d9a399427c0bc5b2dcbdd

After Micah’s approval, Java 21 `bb ci` passed (63 specs, 29 scenarios including all 11 setup scenarios, zero failures; Gitleaks clean). The bean gate passed on both the branch and the identical squashed tree on main. No sudo or live setup was run. Before going live, Micah must rotate the service-account token, disable 1Password desktop CLI integration for zane, and run setup from his own terminal.
