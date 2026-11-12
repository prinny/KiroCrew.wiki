# Development Environment

The shared development environment for this fork: a sized Kubernetes dev pod in which several agent sessions can work in parallel on the same checkout. This page records how the environment is created, inspected, and torn down (Issue #7).

## As built

- Requests: 500m CPU / 2 Gi memory.
- Limits: 4 CPU / 8 Gi memory.
- A persistent workspace volume is attached: 10 Gi as built. The workspace persists on the volume across pod restarts.
- Toolchain verified inside the pod: Python 3.12.16, Node v22.23.5, git 2.39.5.

The sizing follows from a read-only capacity assessment: the requests and limits are the approved envelope for parallel install, build, and test work, and the volume is sized for one repository clone plus its dependency trees and package caches.

## Creation

The pod and its workspace volume are defined declaratively and applied with `kubectl`. Applying the definitions creates the volume first and then the pod, which mounts the volume as its workspace. A new pod created from the same definitions reattaches the same volume, so the workspace survives replacement of the pod itself.

## Inspection

Pod status and logs are read with `kubectl`: the pod's phase and readiness from its status, and its startup and toolchain output from its logs. The resource caps in force are the requests and limits recorded above, readable from the applied pod definition.

## Teardown

Delete the pod with `kubectl` when the environment is not needed. Delete the workspace volume only when the workspace itself is no longer needed — deleting the volume deletes the only copy of the workspace.

## Recorded deviation

The pod runs in a different namespace than first proposed, because the proposed namespace's resource quota could not admit the approved limits. Every approved figure above is unchanged — only the placement moved.
