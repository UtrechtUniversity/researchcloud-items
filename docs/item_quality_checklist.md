# Item Quality Checklist

Below list can be used to check the quality of your ResearchCloud-items software and documentation.

## Components

### In the portal

Components in the ResearchCloud catalog should contain a brief description:

- name and contact information for the author/maintainer of the item or component
  - For production items, use "UU Research Engineering" and our common email address.
  - For development/debugging items, prefix with `[DEV]`.
- link to developer documentation (e.g. to this repository). 

### Testing

See [TESTING.md](../TESTING.md) for more information on testing.

- Playbooks should ideally have a playbook test in `extensions/molecule/playbook-<your_playbook>`.
  - This can be skipped if your playbook does nothing other than include a number of roles.
  - If a Playbook's behaviour is substantially different depending on some parameter (e.g., functins as a head node or worker), you can create multipl scenarios inside `playbook-<your_playbook`>.
- Roles used by your playbook should have their own `molecule` tests.

### Documentation

See [here](./development.md#documentation). A production-ready playbook or role should be listed in the [index](./index.md).

## Catalog Items

Catalog items should be described in the ResearchCloud catalog itself, including:

- name and contact information for the author/maintainer of the item or component   
- link to enduser documentation. For UU Catalog Items, this documentation can be found at https://utrechtuniversity.github.io/vre-docs/docs/workspace-catalogue.html
- a brief description

## Support and Maintenance

Supported catalog items and components:

- are expected to be actively maintained and proactively checked for any defects, for instance through automated testing.
- they have been tested in use case workspace compositions.
- they must be fully documented according to the [specifictions](./development.md#documentation).
- supported catalog items may not comprise of any catalog components that are experimental.

Components should be set to *Public* (usable by all Collaborative Organisations) only if they meet the above criteria.

Unsupported items/components should include a disclaimer to indicate their experimental status. This alerts end users to double-check
compliance with policies.
