# Repository contents

This repo contains an Ansible collection of playbooks and roles, defined in `galaxy.yml`.

- `./playbooks/*.yml`: ansible playbooks
- `./playbooks/roles/*`: ansible roles
- `./docs/`: documentation, see below
- `./molecule`: playbook tests, see below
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

Read the [ResearchCloud Development Primer](docs/development.md) for general knowledge.

By default, target Ubuntu only. However, write tasks in a way that makes it easy to add support for other OS's in the future -- e.g. add `when` clause targeting Ubuntu os family to Ubuntu-specific tasks.

Be aware that components on ResearchCloud are run ansible-in-ansible: Ansible on an SRC controller `ssh`s into the workspace and executes the SRC-External component, which itself runs *our* playbooks using ansible on the workspace. The molecule config in `extensions/molecule/ext/molecule-src` mimics this for playbook tests (not for roles).

### Testing and development flow

- Locally, use `.venv` if it exists; otherwise ask the user for venv. On GitHub, create a venv yourself. Use the requirements file in `extensions/molecule/ext/molecule-src/requirements.txt` to install dependencies.
- Read [TESTING.md](./TESTING.md) for general understanding of testing. However, settings below for 'Roles' and 'Playbooks' override instructions from that document.

#### Roles

OVERRIDES INSTRUCTIONS FROM TESTING.MD WHEN THERE IS A CONFLICT

Role tests are located in the `molecule/` directory inside each role's directory. See "Role tests" in `TESTING.md`.
When creating a new role, also create a default molecule scenario for it.

Test/development flow:

1. first run the linter
2. use `molecule converge` first to deploy playbook or role and ensure it works
3. if not, diagnose (use `docker exec` or `podman exec` to get debug info from the container), make changes and `converge` again, without destroying the container.
4. after `converge` succeeds, try `molecule verify`; iterate until succeeds.
5. run `molecule destroy` when all done, or when a fresh container is strictly necessary.


#### Playbooks
Playbook tests are located in the root `extensions/molecule/` directory. See "Playbook tests" in `TESTING.md`.
When creating a new playbook, also create a molecule scenario for it.
When developing on existing playbooks or roles, use their molecule scenarios.

Test/development flow -- OVERRIDES INSTRUCTIONS FROM TESTING.MD WHEN THERE IS A CONFLICT:

1. first run the linter
2. use `molecule create` to create a container
3. DON'T use `molecule converge`; the ansible-in-ansible nature of components makes this too slow. Instead: 1) copy the repo to the container with `docker` or `podman cp` 2) use `ansible-playbook` with `docker` or `podman exec`, in the venv on the container `/etc/src/venv/src-venv/`.
    - only when satisfied, use `molecule` to test.
4. Run `molecule destroy` when all done, or when a fresh container is strictly necessary.
