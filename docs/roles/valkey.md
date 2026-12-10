# Role valkey
[back to index](../index.md#Roles)

## Summary

Installs and configures the Valkey server on Ubuntu 24.04.

## Requires

- Ubuntu 24.04 (Noble)

## Description

The role installs the `valkey-server` package, enables its system service, configures optional password authentication and bind addresses, and enables the append-only file (AOF) with `appendfsync everysec`. This is a practical balance between durability and performance: Valkey replays writes after restart and a sudden crash may lose up to about one second of recent writes. AOF files are stored under the package's `/var/lib/valkey` data directory. This protects against service or workspace restarts only if the workspace's disk is retained; it does not protect against workspace deletion or disk loss. Put the data directory on persistent storage or use an external Redis-compatible service if data must survive those events.

By default the role preserves the package unit's systemd hardening settings. Set `valkey_disable_memory_deny_write_execute` only in container environments where `MemoryDenyWriteExecute` prevents Valkey from starting. By default Valkey listens only on localhost and does not require a password. If exposing Valkey to other hosts, configure a strong password and restrict network access to trusted clients.

### Example usage

```yaml
- hosts: all
  roles:
    - role: valkey
      vars:
        valkey_password: "{{ vault_valkey_password }}"
        valkey_bind: "127.0.0.1 10.0.0.5"
```

## Variables

| Variable | Default | Description |
|---|---|---|
| `valkey_password` | `""` | Optional password required from Valkey clients. Treat it as a secret. |
| `valkey_bind` | `"127.0.0.1"` | Space-separated addresses on which Valkey listens. |
| `valkey_disable_memory_deny_write_execute` | `false` | Disable the service's `MemoryDenyWriteExecute` systemd restriction. Use only when required by the container runtime. |

## See also

- [Role modelship](./modelship.md) for using Valkey as Modelship's state store
- [Valkey documentation](https://valkey.io/)

## History
2026 Written by Utrecht University

[back to index](../index.md#Roles)
