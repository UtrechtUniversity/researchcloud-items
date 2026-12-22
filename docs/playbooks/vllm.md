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

The playbook installs vLLM independently of JupyterHub and Goose on GPU
workspaces. CPU workspaces should use the Ollama component instead. Goose can
be configured to use the resulting local OpenAI-compatible endpoint.

## Variables

See the [vLLM role documentation](../roles/vllm.md) for available variables,
including `vllm_model`, `vllm_host`, `vllm_port`, and `vllm_enabled`.
`model_id` selects one of the model profiles provided by the vLLM role:
`qwen4`, `apertus1p5-70b`, or `gpt-oss-120b`.

For example, set the ResearchCloud component parameter or pass the playbook
variable `model_profile: gpt-oss-120b`. When using the role directly, set
`vllm_model_profile` instead.

## See also

* playbook [goose](goose.md)

## History
2026 Written by Jelle Treep (Utrecht University)

[back to index](../index.md#Playbooks)
