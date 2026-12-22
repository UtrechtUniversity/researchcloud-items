# Playbook goose
[back to index](../index.md#Playbooks)

## Summary
This playbook installs [goose](https://goose-docs.ai/), an open source AI agent. It uses SURF's AI hub when configured, vLLM on GPU workspaces, and Ollama on CPU workspaces.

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
- Configures Goose to use vLLM on GPU workspaces or Ollama on CPU workspaces when the AI hub is unavailable or disabled

## Variables

- `WILLMA_API_KEY`: AI hub API key
- `goose_use_willma`: explicitly enable or disable the AI hub provider
- `model_id`: vLLM model profile selected by the separately installed vLLM playbook
- `goose_vllm_model`: model exposed by the vLLM server; resolved from `model_id` by default
- `ollama_model`: model exposed by the separately installed Ollama component
- `goose_ollama_model`: model exposed by Ollama; defaults to `ollama_model`

## See also

- role [jupyterhub](../roles/jupyterhub.md)
- playbook [jupyter-ai](jupyter-ai.md)
- playbook [ollama](https://github.com/UtrechtUniversity/src-component-openwebui)
- playbook [vllm](vllm.md), for GPU workspaces

## History
2026 Written by Jelle Treep (Utrecht University)

[back to index](../index.md#Playbooks)
