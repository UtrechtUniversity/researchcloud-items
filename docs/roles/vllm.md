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

* `vllm_model`: model identifier
* `vllm_image`: Docker image; defaults to `vllm/vllm-openai:latest`
* `vllm_host`: listen address; defaults to `0.0.0.0`
* `vllm_port`: listen port, default `8000`
* `vllm_extra_args`: additional arguments passed to `vllm serve`
* `vllm_docker_extra_args`: additional arguments passed to `docker run`
* `vllm_environment`: environment variables passed to the container
* `vllm_enabled`: install and run the service, default `true`

The role is independent of Goose and JupyterHub and can be included directly in another playbook.

The role provides `qwen4`, `apertus1p5-70b`, and `gpt-oss-120b` model
profiles. Select one by setting `vllm_model_profile`, for example
`vllm_model_profile: apertus1p5-70b`. The selected profile supplies
`vllm_image`, `vllm_model_option`, `vllm_model`, and `vllm_extra_args`. The Apertus profile uses the third-party NVFP4 image and mounts its model
files from `/opt/apertus-v1.5-70b-nvfp4`.
The role installs the Hugging Face CLI and downloads this model before
starting the service.

## History
2026 Written by Jelle Treep (Utrecht University)

[back to index](../index.md#Roles)
