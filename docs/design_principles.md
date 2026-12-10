### Design principles

In this document several ideas and design principles are explained that anyone working on this repository should keep in mind. These are more guidelines than strict rules, although they should only be deviated from for good reason.

#### Build small
There are many arguments in favor of building small: it allows for quick iteration, prevents complexity and allows others to quickly understand it.
It also inherently tends to help with the `Build reusable` and `Build sustainably` section of this document.
Building small specifically refers to the amount of logical steps and actions your roles/playbooks make.

#### Build little
In addition to building small, building little refers to the act of trying to solve the problem with as little steps as possible, and also as close to recommended as posible.
The reason is two-fold: when little happens it will be easier to understand in the future by yourself or others.
Additionally, if anything changes in the recommended way in official documentation, it should be easier to replace your existing code with this new way.

#### Build reusable
Reusable parts have their reason in their name: parts that can be reused need not be created.
Also reusability comes in different levels: because this software is (primarily) used in SURF Research Cloud, it should be taken into mind that different users have different needs, which can be served with different existing items.

#### Build modular
This point can be seen as a continuation of the `Build resusable` section.
When a role or playbook has variables, it helps in preventing continuously updating the code, for example with new software versions.
An update of the variable should be sufficient. 
And as described in the `Build reusable` section, different needs can be served through the same piece of code with changed variables.

#### Build sustainably
While no project advertises the building of unsustainable code, it is worth to keep thinking to yourself: "Is this code sustainable"?
Not only do new versions of technologies get released constantly, end-users change their requirements and new users can have very similar but slightly different demands.
It pays off in the long run to think about these scenario's and try to incorporate anything in your code that makes it more sustainable, which is likely to fit into any of the other sections in this document.

#### Build intentionally
Not all software is meant to be used by every user, not should every file be available to anyone.
When writing your code, keep this in mind and make things available on a limited basis.
Grant permissions only on those specific files needed, instead of entire directories.
Install software only for all users to be shared if it makes sense, else consider personal installations.

#### Test-driven development

While unit tests are not present in these components made for SURF Research Cloud, there are other tools that can help you:

- [Ansible Lint](https://ansible-lint.readthedocs.io/en/latest/)
- [Molecule tests](https://github.com/ansible/molecule). See [here](../TESTING.md)

Try to incorporate as much of TDD into developing playbooks and roles: first determine when your code is succesfull or when it should fail, and then code around those requirements.

CI pipelines for Ansible Lint and Molecule are essential to guarding against the introduction of bugs and maintaining code quality.

#### Testing changes locally

Using [Molecule tests], you can locally test whether changes to a role or playbook deploy correctly, and whether they function as you expected, using Docker or Podman containers. This can save a lot of time, as running a container is faster than deploying a VM on ResearchCloud.

There is a separate repository that contains Molecule boilerplate configuration tailored for use with ResearchCloud components. This is so that this configuration can easily be included in other repos. See [here](https://github.com/UtrechtUniversity/SRC-molecule) for more information.

Although local testing (and testing in CI) with Molecule is great for small changes, for bigger changesets it may be wise to also [test on ResearchCloud](#testing-changes-on-researchcloud). This is because the container deployment used with Molecule is [not fully identical to the ResearchCloud environment](https://github.com/UtrechtUniversity/SRC-test-workspace#limitations).

### Testing changes on ResearchCloud

For testing changes to a Catalog Item on ResearchCloud, best practice is to:

1. Create and push a new branch containing changes to your playbooks/roles to this repository.
  * Of course you can also open a PR for this branch so that the CI tests run.
  * Once CI passes on your feel you need to test on a VM on ResearchCloud, continue with the next steps.
1. Create [Development versions](https://servicedesk.surf.nl/wiki/pages/viewpage.action?pageId=102826582) for the components that you want to test, that reference the new branch you just pushed.
1. Clone the catalog item you want to test the components with. Give the cloned item the name `[DEV] My Catalog Item`.
  * Maybe a `[DEV] ...` version of the catalog item already exists! In that case, you may not need to clone a new version.
1. Deploy a workspace with `[DEV] My Catalog Item`. See if the deployment succeeds and everything works as expected.
1. If not, make changes to your playbooks and roles, push them to your branch, and deploy again.

However, note that instead of testing every change on ResearchCloud, you can also start by [running Molecule tests locally](#testing-changes-locally). This can save a lot of time!
