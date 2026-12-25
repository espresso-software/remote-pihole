# remote-pihole

Template skeleton: `ansible.cfg`, `ping.yml` + `guard-target.yml` (fail-closed `target_hosts`), `.github/workflows/{ping,lint}.yml`, lint/secret baseline (#81), empty-shell `inventory/`, `group_vars/`, `host_vars/` submodule mounts, README stub. No roles; nothing deploys on push/PR. Workspace doc: `~/Projects/espresso-software/AGENTS.md`.

- `ping.yml` workflow is `workflow_dispatch` only: required `hosts` input, run through the hardened `run-playbook` action against `inventory/hosts.yml` with `target_hosts=<hosts>`. `lint.yml` (push non-`main`/PR) is GitHub-hosted, no secrets, contacts no hosts.
- Identical to `ansible-template` (`diff -rq --exclude=.git . ../ansible-template` run on 2026-12-20 reported only `AGENTS.md` differing; `README.md`, `ansible.cfg`, `.gitmodules`, `ping.yml`, `.gitignore` also match by `cmp`; submodule contents not compared). Despite the name, no Pi-hole code lives here: Pi-hole is deployed from `../homelab-cluster-setup/roles/pihole` (primary only; orbital-sync overwrites the secondary).
- Nothing to validate; `ansible` is not installed locally.
