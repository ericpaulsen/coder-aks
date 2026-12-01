---
display_name: Kubernetes (AKS)
description: Develop in a container on the same AKS cluster as Coder
icon: /icon/k8s.png
tags: [kubernetes, container, azure]
---

# Kubernetes workspace on AKS

Each workspace is a Kubernetes Deployment with a persistent volume mounted at
`/home/coder`, created in the same AKS cluster as Coder. The Kubernetes
provider authenticates with the Coder pod's service account, so no kubeconfig
is needed.

## Prerequisites

- Coder installed with `coder.serviceAccount.workspacePerms: true` (the
  default), which lets Coder create workspaces in its own namespace.
- The `namespace` template variable set to the namespace Coder runs in
  (defaults to `coder`).

## Parameters

- CPU cores, memory, and home disk size
- Container image: one of the `codercom/enterprise-*` images
- Git repository to clone (optional)
- Dotfiles repository (optional, from the `dotfiles` module)

## Apps and modules

These come from the [Coder registry](https://registry.coder.com):

- [code-server](https://registry.coder.com/modules/coder/code-server): VS Code in the browser
- [git-clone](https://registry.coder.com/modules/coder/git-clone): clones the selected repository
- [dotfiles](https://registry.coder.com/modules/coder/dotfiles): applies the user's dotfiles
- [coder-login](https://registry.coder.com/modules/coder/coder-login): logs the Coder CLI in as the workspace owner

VS Code Desktop, SSH, port forwarding, and the web terminal are also enabled.

The [Coder registry](https://registry.coder.com/templates) has more templates
and modules to build on.
