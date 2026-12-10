# Playbook goose
[back to index](../index.md#Playbooks)

## Summary
This playbook installs [goose](https://goose-docs.ai/), an open source AI agent. It uses SURF's AI hub when configured and otherwise connects to a local vLLM server.

## Requires

* Debian-based system
* SRC Component: [SRC-Nginx Component](https://gitlab.com/rsc-surf-nl/plugins/plugin-nginx) must be executed prior to this component.
* A JupyterHub installation if Goose is deployed with JupyterHub integration

## Description

The playbook:

- Creates config files for all users based on templates
- Installs goose
- Installs goose desktop for desktop workspaces
- Uses a component secret in Research Cloud to establish the optional AI hub connection
- Configures Goose to use vLLM when the AI hub is unavailable or disabled

## Variables

- `WILLMA_API_KEY`: AI hub API key
- `goose_use_willma`: explicitly enable or disable the AI hub provider
- `goose_vllm_model`: model exposed by a separately installed vLLM server; defaults to `vllm_model` when that variable is supplied

## See also

- role [jupyterhub](../roles/jupyterhub.md)
- playbook [jupyter-ai](jupyter-ai.md)
- playbook [vllm](vllm.md)

## History
2026 Written by Jelle Treep (Utrecht University)

[back to index](../index.md#Playbooks)
