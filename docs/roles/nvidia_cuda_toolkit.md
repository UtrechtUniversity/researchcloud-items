# Role nvidia_cuda_toolkit
[back to index](../index.md#Roles)

## Summary

Installs the NVIDIA CUDA toolkit using a repository URL assembled from the target system's distribution, release, and architecture facts.

## Description

Downloads and installs NVIDIA's CUDA repository keyring, then installs the `cuda-toolkit` package. The Modelship role includes this role only when a GPU is detected.

## Requirements

- Ubuntu 24.04 (Noble)
- An NVIDIA GPU and driver

## See also

- [Role modelship](./modelship.md)

## History
2026 Written by Utrecht University
