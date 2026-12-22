# Playbook jupyter-ai
[back to index](../index.md#Playbooks)

## Summary

This playbook installs [Jupyter AI](https://jupyter-ai.readthedocs.io/en/stable/) into the JupyterHub virtual environment.

## Requires

* Debian-based system
* JupyterHub installed by the preceding JupyterHub playbook
* Goose installed by the preceding Goose playbook

## Description

The playbook installs Jupyter AI after JupyterHub and Goose. The execution order is managed explicitly by the Research Cloud portal.

## Variables

* `jupyter_ai_package`: Jupyter AI package name
* `jupyter_ai_version`: Jupyter AI package version, or `*` for the latest version
* `jupyter_ai_user`: user owning the JupyterHub virtual environment
* `jupyter_ai_venv`: JupyterHub virtual environment path

## See also

* playbook [jupyterhub](jupyterhub.md)
* playbook [goose](goose.md)

## History
2026 Written by Jelle Treep (Utrecht University)

[back to index](../index.md#Playbooks)
