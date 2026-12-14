# Role nvidia_driver
[back to index](../index.md#Roles)

## Summary

Installs and verifies the NVIDIA GPU driver on GPU-enabled Ubuntu workspaces.

## Description

Installs `ubuntu-drivers-common`, selects Ubuntu's recommended headless NVIDIA driver, loads the `nvidia` kernel module, and verifies that the GPU is available with `nvidia-smi -L`. Callers are responsible for detecting GPUs and including this role only when GPU driver provisioning is needed. It is used by the Ray and Modelship roles.

## Requirements

- Ubuntu 22.04 (Jammy) or Ubuntu 24.04 (Noble)
- An NVIDIA GPU

## See also

- [Role nvidia_cuda_toolkit](./nvidia_cuda_toolkit.md)
- [Role ray](./ray.md)

## History
2026 Written by Utrecht University

[back to index](../index.md#Roles)
