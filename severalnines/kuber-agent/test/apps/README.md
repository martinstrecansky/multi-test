# GitOps Root Bootstrap

This directory is managed by the Severalnines AppBundle controller for `severalnines-system/apps-root`.

Before Argo or Flux can reconcile resources from this root, merge the accompanying PR to accept the bootstrap contents.

## Context

- Repository path: `severalnines/kuber-agent/test/apps`
- Provider: `argo`
- Target namespace: `severalnines-system`

After merging, the AppBundle controller will populate this directory with GitOps-managed artifacts.
Do not remove this README unless you intend to manage the directory manually.
