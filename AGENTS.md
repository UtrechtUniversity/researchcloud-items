# Repository contents

This repo contains an Ansible collection of playbooks and roles, defined in `galaxy.yml`.

- `./playbooks/*.yml`: ansible playbooks
- `./playbooks/roles/*`: ansible roles
- `./docs/`: documentation, see below
- `./extensions/molecule`: playbook tests, see below
- `./playbooks/roles/*/molecule`: molecule tests, see below

# Linting

- This repository uses ansible-lint for linting.
- Use the `ansible-lint playbooks/` command (from the root of the repo) to ensure your changes conform to the linter (only fix errors, ignore warnings). Only when actually changing Ansible files!

# Documentation

Documentation for the roles and playbooks in this repisitory is contained in the `docs/` folder:

- `docs/roles`: documentation for the roles in `playbooks/roles`
- `docs/playbooks`: documentation for the playbooks in `playbooks/`.
- `docs/index.md`: contains links to all playbook and role docs.
- the docs contain templates for new playbook and role docs.

# Developing

When developing roles or playbooks, keep in mind the guidelines in docs/design_principles.md

# Testing

- Ensure `molecule` is available. Use the requirements file in `molecule/ext/molecule-src/requirements.txt` to install it if not.
- Playbook tests are located in the root `molecule/` directory. See "Playbook tests" section in `TESTING.md`.
- Role tests are located in the `molecule/` directory inside each role's directory. See "Role tests" in `TESTING.md`.
- Only run tests as part of your development flow if explicitly requested, as molecule tests are expensive. Ask if necessary and if in an interactive chat session.
- When running `molecule` tests, prefer this workflow:
    - first run the linter
    - use `molecule converge` first to deploy playbook or role and ensure it works
    - if not, diagnose (use `docker exec` or `podman exec` to get debug info from the container), make changes and `converge` again, without re-creating the container.
    - after `converge` succeeds, try `molecule verify`; iterate until succeeds.
    - run `molecule destroy` when done, or when a fresh container is necessary.
