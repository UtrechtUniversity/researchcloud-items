# Role vllm
[back to index](../index.md#Roles)

## Summary

This role runs [vLLM](https://docs.vllm.ai/) from the official Docker image as an OpenAI-compatible systemd service.

## Requires

* Debian-based system with Docker installed by the preceding Docker component
* A model supported by vLLM
* On GPU workspaces, the NVIDIA Container Toolkit must be available from the
  configured package repositories

## Variables

* `vllm_model`: model identifier; defaults to `Qwen/Qwen4-35B-A3B-FP8`
* `vllm_image`: Docker image; defaults to `vllm/vllm-openai:qwen4`
* `vllm_host`: listen address; defaults to `0.0.0.0`
* `vllm_port`: listen port, default `8000`
* `vllm_extra_args`: additional arguments passed to `vllm serve`
* `vllm_docker_extra_args`: additional arguments passed to `docker run`
* `vllm_environment`: environment variables passed to the container
* `vllm_enabled`: install and run the service, default `true`

The role is independent of Goose and JupyterHub and can be included directly in another playbook.

## History
2026 Written by Jelle Treep (Utrecht University)

[back to index](../index.md#Roles)
