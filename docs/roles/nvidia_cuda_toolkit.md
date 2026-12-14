# Role nvidia_cuda_toolkit
[back to index](../index.md#Roles)

## Summary

Installs the NVIDIA CUDA toolkit.

## Description

Downloads and installs NVIDIA's CUDA repository keyring, then installs the `cuda-toolkit` package. This role does not install or verify the NVIDIA driver; callers that need GPU support should include [nvidia_driver](./nvidia_driver.md) separately and conditionally.

## Requirements

- Ubuntu 24.04 (Noble)

## See also

- [Role modelship](./modelship.md)
- [Role nvidia_driver](./nvidia_driver.md)

## History
2026 Written by Utrecht University
