# Role modelship
[back to index](../index.md#Roles)

## Summary

Installs Modelship and configures it to run on a Ray cluster. The role supports a cluster head with SURF ResearchCloud autoscaling, as well as worker nodes that join an existing head.

## Requires

- Ubuntu 24.04 (Noble)
- `uv` available on the target system

## Description

The role installs `mship` for the configured user (`modelship` by default), bootstraps a Modelship virtual environment, and configures Ray through the [Ray role](./ray.md). On a head node, it also installs the SURF ResearchCloud Ray provider and configures a separate autoscaler systemd service. On a worker node, Modelship joins the configured Ray head.

In production, Modelship and autoscaler output is sent to journald. Each service is limited to 100 log messages per 30 seconds to prevent excessive journal growth, and Ray logs are directed to standard error. The Ray autoscaler also requires an internal log directory; production uses a runtime directory and rotates its log at 10 MiB with two backups. Journald is enabled by default through `modelship_journald_enabled`. Disable it only in environments where journald is unavailable; the role then writes service and autoscaler logs under `/var/log/modelship` and enables log rotation.

The role derives the Modelship variant from the node type and GPU availability: head nodes use the `thin` variant, while workers use `cuda` when a GPU is detected and `cpu` otherwise.

The environment passed to Modelship includes the configured trusted-identity header (`REMOTE_USER` for SRAM), Ray authentication settings, and state-store settings.

On GPU workspaces, the `nvidia_driver` role installs Ubuntu's recommended GPU driver, loads the NVIDIA kernel module, and verifies GPU access with `nvidia-smi`. GPU workers bootstrap Modelship's `cuda` variant with the `vllm` extra loader by default; `modelship_extra_loaders` controls the comma-separated loader list. The role passes loader selection through `MSHIP_EXTRA_LOADERS`, which the current `mship` bootstrap supports. When vLLM or Diffusers is enabled, Modelship installs their documented CUDA compiler and library prerequisites (`nvcc`, `cuobjdump`, and `libcurand`) directly, without installing the full `cuda-toolkit` meta-package. 

The head node uses Modelship's `thin` variant and does not install these CUDA build dependencies. On the head node, the role installs Valkey and uses it as the state store via loopback; workers connect to the head's private address. Valkey AOF persistence is enabled with `appendfsync everysec`, but the data remains on the workspace disk under `/var/lib/valkey`. It survives service or workspace restarts only if that disk is retained. The role reuses `modelship_ray_auth_token` as the Valkey password by default. Use `modelship_env` to add or override environment values. Keep `modelship_ray_auth_token`, `modelship_src_token`, and `modelship_redis_password` secret.

### Example usage

```yaml
- hosts: all
  roles:
    - role: modelship
      vars:
        modelship_head_node: true
        modelship_src_token: "{{ vault_src_token }}"
```

For a worker, set `modelship_head_node: false`, configure `modelship_head_node_address`, and use the same `modelship_ray_auth_token` as the head when Ray authentication is enabled.

## Variables

| Variable | Default | Description |
|---|---|---|
| `modelship_user` | `modelship` | Account used to install and run Modelship. |
| `modelship_home` | `/home/{{ modelship_user }}` | Home directory for the Modelship account. |
| `modelship_journald_enabled` | `true` | Send Modelship and autoscaler service logs to journald with per-service rate limiting. Set to `false` only where journald is unavailable; file logging and log rotation are enabled instead. |
| `modelship_admin_group` | `""` | Optional group granted passwordless access to the `mship_deploy` command. |
| `modelship_ray_auth_token` | `""` | Optional Ray authentication token. Treat it as a secret and configure the same value on all cluster nodes. |
| `modelship_service_name` | `modelship` | Name used for the Modelship Ray systemd service. |
| `modelship_src_token` | `""` | SURF ResearchCloud API token used by the Ray provider autoscaler. Treat it as a secret. |
| `modelship_config_path` | `""` | Reserved input; currently not consumed by the role. |
| `modelship_auth_header` | `REMOTE_USER` | Trusted identity header passed to Modelship as `MSHIP_TRUSTED_IDENTITY_HEADER`. |
| `modelship_config_storage` | Redis URI at localhost on head and `modelship_head_node_address` on workers | State-store URI passed as `MSHIP_STATE_STORE`. The head uses `redis://127.0.0.1:6379/0`; manually configured workers use `redis://<modelship_head_node_address>:6379/0`. Autoscaler-created workers replace the default loopback URI with the head address from Ray's runtime `RAY_HEAD_IP` during setup and startup. Valkey is installed on the head by default. Set this to a remote Redis-compatible URI when using an external store. |
| `modelship_redis_password` | `{{ modelship_ray_auth_token }}` | Password passed as `MSHIP_REDIS_PASSWORD` and used to configure Valkey. Treat it as a secret. |
| `modelship_valkey_enabled` | `true` | Install and configure Valkey on the head node. Disable when using an external state store or managing Valkey separately. |
| `modelship_valkey_bind` | Ray private IP | Additional address on which the head's Valkey instance listens, so workers can reach it. Valkey also listens on loopback. Restrict network access to trusted cluster nodes. |
| `modelship_valkey_disable_memory_deny_write_execute` | `false` | Disable the Valkey systemd `MemoryDenyWriteExecute` restriction. Intended only for containerized test environments where the packaged restriction prevents Valkey from starting. |
| `modelship_env` | `{}` | Additional Modelship environment values; these override the role's default environment values when keys overlap. |
| `modelship_head_node` | `true` | Whether this node is the Ray head or a worker. |
| `modelship_do_setup` | `true` | Run the Modelship installation and bootstrap steps, and configure/start the Modelship Ray service. Set to `false` when service startup is managed externally. |
| `modelship_max_workers` | `"6"` | Maximum number of worker nodes in the provider-managed Ray cluster. |
| `modelship_extra_loaders` | `vllm` | Comma-separated Modelship extra loaders bootstrapped on CUDA workers, such as `vllm` or `vllm,diffusers`. |
| `modelship_cuda_build_version` | `13-0` | CUDA package version suffix for the build tools needed by CUDA extra loaders. |
| `modelship_head_node_address` | `""` | Ray head address to use on a manually configured worker node. For the default state-store URI, this must be the head's private IP address or a hostname reachable by workers. Autoscaler-created workers discover the address at runtime. The playbook maps its `ray_address` input to this variable. |
| `modelship_autocaler_env_file` | `{{ modelship_home }}/modelship.env` | Environment file used by the autoscaler service. The variable is spelled `autocaler` in the role. |
| `modelship_version` | `""` | Optional `mship` version to install. Empty installs the latest available version. |
| `modelship_python_version` | `""` | Optional Python version used to install `mship`. |
| `modelship_public_key` | `""` | Public SSH key to use to login to the node. |

The role computes `modelship_variant` and `modelship_venv` from the node type and GPU availability. For the other available Ray and provider settings, see the [Ray role variables](./ray.md#variables).

## See also

- [Playbook modelship](../playbooks/modelship.md) for the SURF ResearchCloud component playbook
- [Role ray](./ray.md) for Ray cluster and provider settings
- [Modelship package](https://pypi.org/project/mship/)

## History
2026 Written by Dawa Ometto (Utrecht University)

[back to index](../index.md#Roles)
