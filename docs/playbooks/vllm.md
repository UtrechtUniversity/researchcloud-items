# Playbook vllm
[back to index](../index.md#Playbooks)

## Summary

This playbook runs [vLLM](https://docs.vllm.ai/) from a Docker image as an OpenAI-compatible systemd service on GPU workspaces.

## Requires

* Debian-based system with rootful Docker installed by the preceding Docker component
* A GPU workspace with a model supported by vLLM
* On GPU workspaces, the NVIDIA Container Toolkit must be available from the
  configured package repositories

## Description

The playbook installs vLLM independently of JupyterHub and Goose. On CPU workspaces it disables and removes the vLLM service; CPU workspaces should use the Ollama component instead. Goose can be configured to use the resulting local OpenAI-compatible endpoint on GPU workspaces.

## Variables

See the [vLLM role documentation](../roles/vllm.md) for available variables, including `vllm_model`, `vllm_host`, `vllm_port`, and `vllm_enabled`.

## See also

* playbook [goose](goose.md)

## History
2026 Written by Jelle Treep (Utrecht University)

[back to index](../index.md#Playbooks)
