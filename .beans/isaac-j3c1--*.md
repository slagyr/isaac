
## Decision 2026-12-20 (Micah): public repo, hardened by design
slagyr/isaac-vault is public on purpose. Assume the attacker has read all source, docs and beans (Kerckhoffs's principle): security rests only on secrets and keys, never on obscurity. No secrets, tokens or machine-specific values (tailnet hostnames, ports, paths) in the repo; they live in config outside it. Run a committed-secrets scan before every push. The needs-review gate on isaac-ajhc, isaac-nuww and isaac-mr6o checks each against this assumption.
