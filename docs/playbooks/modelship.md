# Playbook modelship
[back to index](../index.md#Playbooks)

## Summary

Installs Modelship on a SURF ResearchCloud workspace to serve models using Ray. The playbook configures a Ray head and autoscaler, and can optionally expose the Modelship API through the SRC Nginx environment with SRAM authentication.

## Properties

Status: Supported

## Requires

- SURF ResearchCloud workspace running Ubuntu 24.04 (Noble)
- `uv` available on the workspace
- The SRC Nginx component for the SRAM-protected Scalar UI and public API routes

## Description

The playbook installs the `mship` command and bootstraps Modelship in a dedicated `modelship` account. You can configure the playbook to create either a worker node or a head node. For head nodes, the playbook will installs a Ray cluster head and the SURF ResearchCloud Ray provider, which can create worker workspaces as needed.

The ModelShip API listens on port 8000. When Nginx is installed, the playbook adds an unauthenticated reverse proxy at `http://127.0.0.1:8080`, bound to localhost so it is not reachable over the network. With the SRC Nginx component, it also exposes a Scalar API reference at `/modelship-ui`, with the UI and Modelship gateway routes under `/modelship/` (including the OpenAPI document and API) protected by SRAM authentication. After deploying a model, Scalar loads the Modelship OpenAPI document from `/modelship/openapi.json`; its same-origin API requests use the browser's SRC session cookie. The Scalar UI bundle is loaded from jsDelivr with a pinned version and Subresource Integrity. Set `expose_api` to `true` to additionally expose the full API through SRC Nginx with SRAM authentication.

The playbook configures the Ray autoscaler on the head. To let it create worker workspaces, provide a ResearchCloud API token and the required provider settings. If you configure a Ray authentication token, use consistent settings for the head and workers. Store all tokens in a ResearchCloud secret or another secure secret store; do not commit secret values to source control. See the [Ray role documentation](../roles/ray.md#autoscaling) for additional information about the underlying Ray autoscaler.

On the head node, the Modelship role installs Valkey and uses it for Modelship's shared state via loopback. Manually configured workers use the head address configured through `ray_address` to connect to Valkey on port 6379; provide the head's private IP or a hostname reachable by workers. Autoscaler-created workers instead resolve the default Valkey address from Ray's runtime `RAY_HEAD_IP`. Workers authenticate using `modelship_redis_password` (which defaults to the Ray authentication token). Restrict network access to trusted cluster nodes. To use an external Redis-compatible service, set `modelship_config_storage` to its `redis://` URI and set `modelship_valkey_enabled` to `false`.

At the moment no models are deployed by default. After the head is working, users need to run `mship deploy`. The playbook optionally (if `admin_group` is set) installs an `mship_deploy` shim, which runs `mship deploy` as the Modelship user. Users in `admin_group` will have access to do this.

## Variables

| Variable | Default | Description |
|---|---|---|
| `expose_api` | `false` | Configure the SRC Nginx reverse proxy for the Modelship API, using SRAM authentication. |
| `base_path` | `/` | URL path at which the reverse proxy serves the API when `expose_api` is enabled. |
| `head_node` | `true` | Whether this should be a head or a worker node. |
| `admin_group` | `""` | Optional group granted access to the `mship_deploy` command, which runs `mship deploy` as the Modelship user without a password. |
| `auth_token` | `<random 64-char password>` | Should be set with a CO-secret; the random password is a fallback. Optional Ray cluster authentication token. Treat it as a secret and use consistent settings for the head and workers. |
| `ray_address` | `""` | Head address for manually configured workers to connect to. Set this to the head's private IP or a hostname reachable by workers; autoscaler-created workers discover the default Valkey address at runtime. |
| `config_path` | `""` | Path to a modelship model config yaml to be used at setup. <Currently not used>. |
| `src_token` | `""` | SURF ResearchCloud API token for the Ray provider autoscaler. Treat it as a secret. |
| `do_setup` | `true` | Run the Modelship installation and bootstrap steps, and configure/start the Modelship Ray service. Set to `false` when service startup is managed externally, such as for autoscaler-created workers. |
| `valkey_enabled` | `true` | Whether to store Modelship state in Valkey (redis). |
| `version` | `""` | Optional version of `mship` to install. Empty installs the latest available version. |
| `python_version` | `""` | Optional Python version used to install `mship`. |
| `modelship_max_workers` | `"6"` | Maximum number of worker nodes in the provider-managed Ray cluster. |
| `public_key` | `""` | Public SSH key to use to login to the node. |

## See also

- [Role modelship](../roles/modelship.md) for role variables and service details
- [Playbook ray](./ray.md) for a general-purpose Ray cluster
- [Ray documentation](https://docs.ray.io/)
- [SURF ResearchCloud Ray provider](https://github.com/UtrechtUniversity/src-ray-provider)

## History
2026 Written by Dawa Ometto (Utrecht University)

[back to index](../index.md#Playbooks)
