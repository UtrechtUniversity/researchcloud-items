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

* `vllm_model`: CPU-workspace model identifier; defaults to `Qwen/Qwen2.5-7B-Instruct`
* `vllm_image`: CPU-workspace Docker image; defaults to `vllm/vllm-openai-cpu:latest-x86_64`
* `vllm_gpu_model`: GPU-workspace model identifier; defaults to `Qwen/Qwen4-35B-A3B-FP8`
* `vllm_gpu_image`: GPU-workspace Docker image; defaults to `vllm/vllm-openai:qwen4`
* `vllm_gpu_host`: GPU-workspace listen address; defaults to `0.0.0.0`
* `vllm_host`: listen address, default `127.0.0.1`
* `vllm_port`: listen port, default `8000`
* `vllm_extra_args`: additional arguments passed to `vllm serve`
* `vllm_docker_extra_args`: additional arguments passed to `docker run`
* `vllm_environment`: environment variables passed to the container
* `vllm_enabled`: install and run the service, default `true`

On CPU workspaces, the role sets `VLLM_TARGET_DEVICE=cpu` in the vLLM
container environment. The configured CPU image must contain a CPU build of
vLLM; the default upstream `vllm/vllm-openai:latest` image is a CUDA image.

The role is independent of Goose and JupyterHub and can be included directly in another playbook.

## History
2026 Written by Jelle Treep (Utrecht University)

[back to index](../index.md#Roles)
