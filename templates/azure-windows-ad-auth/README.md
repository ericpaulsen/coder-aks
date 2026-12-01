---
display_name: Azure Windows VM (Entra ID)
description: Windows Server VM in Azure with Microsoft Entra ID sign-in over RDP
icon: /icon/azure.png
tags: [vm, windows, azure]
---

# Azure Windows VM with Entra ID sign-in

This template creates a Windows Server 2022 VM in Azure and joins it to
Microsoft Entra ID with the `AADLoginForWindows` extension. Users connect to
the desktop over RDP with their Entra ID credentials.

## Prerequisites

- Terraform authenticates to Azure with the Coder pod's workload identity, so
  `ARM_SUBSCRIPTION_ID` must be set on the Coder deployment (see
  [`helm/values.yaml`](../../helm/values.yaml)).
- The Coder image must include the `az` CLI. The template uses it to install
  the Entra ID extension and to start, stop, and deallocate the VM, and logs
  it in with the workload identity before each command.
- Set these template variables when you push the template:
  - `resource_group_name`: an existing resource group for the VMs
  - `subnet_id`: an existing subnet the VMs attach to, such as the AKS node subnet
  - `location`: the Azure region (defaults to `eastus2`)

## Notes

- Workspace names must be shorter than 32 characters.
- Stopping the workspace deallocates the VM so it isn't billed for compute.

## Connect

1. Install the Coder CLI: download it from
   [GitHub releases](https://github.com/coder/coder/releases/latest) on
   Windows, or run this on Linux or macOS:

   ```sh
   curl -fsSL https://coder.com/install.sh | sh
   ```

1. Log in:

   ```sh
   coder login <url>
   ```

1. Forward a local port to RDP (3389) on the workspace:

   ```sh
   coder port-forward <workspace-name> --tcp 8080:3389
   ```

1. Open your Remote Desktop client and connect to `localhost:8080` with your
   Entra ID user name (for example `user@example.com`) and password.
