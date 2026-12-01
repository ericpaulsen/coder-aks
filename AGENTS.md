# AGENTS.md

A reference deployment of Coder on AKS: Helm values in `helm/`, a Coder
server image in `image/`, Coder templates in `templates/`, and GitHub Actions
that push them in `.github/workflows/`. See `README.md` for the deployment
itself.

## Rules

- Keep the repo generic. Use placeholders such as `coder.example.com`,
  `<tenant-id>`, and `<registry>`. Never add real domains, tenant,
  subscription, or resource IDs, hostnames, or secrets.
- Keep the Coder version in sync in `helm/values.yaml` (`coder.image.tag`),
  the `CODER_VERSION` default in `image/Dockerfile`, and the examples in
  `README.md` and `image/Dockerfile`.
- In Terraform provisioners, reference the enclosing resource as `self`, not
  by its name. Destroy-time provisioners can only use `self`, not locals or
  variables.
- In `templates/azure-windows-ad-auth`, each `az` command logs in again with
  the workload identity first, because the login done when the Coder pod
  starts expires after about an hour. Do the same for any new `az` call.

## Checking changes

There are no tests. In each template you change, run:

```sh
terraform fmt -check
terraform init -backend=false && terraform validate
```

Delete the `.terraform` directory and `.terraform.lock.hcl` afterwards. Also
check that any YAML you edit still parses.

## Adding a template

- Add `templates/<name>/main.tf` and a `README.md` with `display_name`,
  `description`, `icon`, and `tags` frontmatter.
- Add `.github/workflows/<name>.yml` modeled on `kubernetes.yml`: manual
  `workflow_dispatch` trigger, and any template variables passed from
  repository variables through `env:`.
- List the template in the Templates section of `README.md`.
