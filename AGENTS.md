# homelab-ansible

Host-level Ansible: root playbooks `bootstrap.yml`, `desktops.yml`, `docker.yml`, `docker-bootstrap-agents.yml`, `media.yml`, `proxy.yml`, `post-provisioning.yml`, `ansible.yml`, `ping.yml`, `remove-agent.yml`, `rocky-pi-netcfg.yml`, `temp-update-proxy.yml`; roles `agent docker netcfg proxy ssh use-proxy user`; `scripts/`; `ansible.cfg`. Parent rules: `../AGENTS.md`, skill `homelab-ops`.

## Triggers (`.github/workflows/`)
- `developer.yml`: push on ALL branches (including `main`) touching `desktops.yml`, the workflow, `roles/ssh/**`, `roles/use-proxy/**`, `roles/user/**`. Runs `desktops.yml` with `hosts: developer` on real hosts.
- `bootstrap`, `docker`, `ping`, `playbook`, `post-provisioning`, `proxy`: `workflow_dispatch` only (host choices include `all`; `bootstrap.yml` defaults hosts to `all`).

Ask before pushing changes under those paths.

## Validate
`ansible` is installed locally (core 2.22.x). Use the skill's ladder, always with `--limit`; pass the vault via `--vault-password-file ~/vault` (never read it). Read-only runs are pre-approved; real applies need an explicit ask.

## Traps
- `remove-agent.yml` uses a registration token for `config.sh remove` (FINDINGS #9, not re-verified).
- Workflows call `actions/ansible/run-playbook@main`: see `../actions/AGENTS.md`.
