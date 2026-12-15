# ResearchCloud Development General Knowledge

## Workspaces

A workspace is a virtual machine that instantiates a [Catalog Item](#catalog-items). ResearchCloud workspaces belong to a Collaborative Organisation (CO) which contains many users. A CO is managed in SRAM (SURF Research Access Management), where different users can be added and added to SRAM groups.

The SRC-CO component ensures that SRAM users and groups are added as users/groups to the workspace. It also controls settings which determine, e.g., if all SRAM users can login (or only a specific group, or only the workspace owner), and who gets `sudo` rights.

### Security

The SRC-CO and SRC-Nginx components make it possible to use SRAM authentication in combination with Nginx; Nginx will set the `REMOTE_USER` header to the username of an authenticated user.

In the default case, workspaces are accessible to many users. Build components and catalog items in such a way that users cannot access secrets from each other's home directories:

- don't grant `sudo` access to all users -- when necessary, grant it only to specific SRAM groups (such as `src_co_admin`).
- when deploying a server, make sure that users on localhost cannot impersonate each other by hitting Nginx on localhost and faking the SRAM `REMOTE_USER` header. See [the JupyterHub role docs](./roles/jupyterhub.md) for an example of how to achieve this, by making servers listen on unix sockets.

## Catalog Items

ResearchCloud _catalog items_ are effectively compositions that reference various [components](#components), and allow overriding the default values for parameters set by a component.

Most catalog items inlclude special SURF components:

- SRC-OS (sets up mounts, other generic OS settings)
- SRC-CO (see [above](#workspaces))
- SRC-External (used to deploy external, i.e. non-special SURF, components -- this component is an Ansible script that itselfs executes external components in Ansible on the workspace. It also ensures that dependencies such as `uv` are available.)
- SRC-Nginx (optional; deploys Nginx with default SRAM authentication config)

### Security

Catalog item documentation should list the responsibilities of users with regard to security.  
As a rule of thumb, it should be clear to end users what level of responsibility they will assume when deploying a workspace.

A workspace composition should be compliant with applicable policies. When in doubt, limit the authorized use of a 
workspace type to a specified community/collaboration.

## Components

Components are effectively installation scripts/recipes defined in ResearchCloud by reference to an online repository and path to a script in that repository, as wel as parameters thta are passed on to these scripts with default values. Components can use different types of installation scripts (Ansible, Docker Compose, Powershell). This repository only contains Ansible components.

Components can target different operating system. Our default target is Ubuntu.

### Security

Preferably install sensitive software in a way that allows the OS to update it (using OS package manager). 

When installing externally managed software, keep in mind supply chain issues. Prefer keeping track of versions in e.g. a `requirements.txt` file in this repo, which can be tracked by `dependabot`. See the current `dependabot` config for how this is configured for roles/playbooks.

### Functionality Scope

Ansible Playbooks (ResearchCloud components) should be able to run independent of any other Playbooks. This guideline ensures that the Playbook can be reused within the context of different workspace compositions. Dependencies should be managed within, and hidden by, the Playbook. For instance a Role referenced in the Playbook could list the other Roles that it depends on.

Note that the installation script specified by a Playbook will run in isolation from other Playbook installation scripts. For instance Ansible variables are scoped to a single ResearchCloud component (Playbook) and their value will not be passed on to the next component Playbook script.

Components can have implicit dependencies on each other: for instance, the Jupyterhub component may expect the SRC-Nginx component to have run first. In this case, this should be clearly documented, and if possible the component should perform a rough check if the dependencies are met (e.g., if Nginx is available).

Ansible Roles should follow the principe "doing one thing well". See [Design Principles](#design-principles).

The roles in this repository contain many roles that faciliate best practices on ResearchCloud, for instance:

- Use [runonce](roles/runonce.md) to have a piece of code ran once the first time a user logs in.
- Use [desktop_file](roles/desktop_file.md) to create menu and desktop entries.
- Use [fact_regular_users](roles/fact_regular_users.md) to gather a list of all users on the system.
- Use [fact_workspace_info](roles/fact_workspace_info.md) to gather general facts about the workspace, including whether it is a desktop workspace and which [SRAM CO roles](https://utrechtuniversity.github.io/vre-docs/docs/glossary.html#collaboration) are defined.
- Use [nginx_reverse_proxy](roles/nginx_reverse_proxy.md) to easily define reverse proxies and other Nginx locations on top of the SURF Nginx component.

### Interoperability

Avoid the use of hardcoded constants or literals in installation scripts. 
Instead, always reference an Ansible variable and include a default value for such variable in the Role specification.

Parameters provided to Ansible Playbooks must follow the naming conventions for SURF ResearchCloud items (letters and underscores only).

### Be mindful of deployment times

When workspaces are created, each component is executed anew. Catalog items with many components, or components that perform a lot of work, can take a long time to create. Try to mimimize this (within reason) by looking for fast options: not a slow ansible service lookup, but a fast command, for example; use a fast alternative like `uv` where possible.

### Documentation

See [playbooks](./playbooks/) and [roles](./roles) directories for component documentation. New documentation should respect the templates found in those directories.