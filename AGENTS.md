# remote-pihole

Template skeleton only: `ansible.cfg`, `.github/workflows/ping.yml`, empty-shell `inventory/`, `group_vars/`, `host_vars/` submodule mounts, README stub. No playbooks, no roles, nothing to deploy. Workspace doc: `~/Projects/espresso-software/AGENTS.md`.

- `ping.yml` is `workflow_dispatch` only (push trigger commented out); a push or PR deploys nothing.
- Identical to `ansible-template` (`diff -rq --exclude=.git . ../ansible-template` run on 2026-12-20 reported only `AGENTS.md` differing; `README.md`, `ansible.cfg`, `.gitmodules`, `ping.yml`, `.gitignore` also match by `cmp`; submodule contents not compared). Despite the name, no Pi-hole code lives here: Pi-hole is deployed from `../homelab-cluster-setup/roles/pihole` (primary only; orbital-sync overwrites the secondary).
- Nothing to validate; `ansible` is not installed locally.
