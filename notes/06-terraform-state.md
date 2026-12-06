# 06 — Understanding and Managing Terraform State

Covers: Intro to State, Remote State, Inspecting State, Drift Detection,
Workspaces

## What state is

A JSON file that maps the resources in your config to real-world resources.
Records IDs, attributes, relationships, and metadata (provider used, order of
operations, schema version).

- Single source of truth for what Terraform manages
- **Terraform cannot operate without state**
- Terraform refreshes state before any operation

Three jobs:
1. **Resource management** — diff desired state against current state
2. **Dependency management** — track relationships to order updates correctly
3. **Code collaboration** — remote state makes shared workflows possible

## Where state lives

Default: `terraform.tfstate` in the working directory, JSON formatted.

Terraform **locks** state during any operation that writes to it, to prevent
concurrent modification.

### Local vs remote

| | Local | Remote |
|---|---|---|
| Storage | `terraform.tfstate` in working dir | S3, Azure Blob, HCP Terraform, GCS |
| Collaboration | no | yes |
| Locking | no | yes |
| Security | plain text on disk | encrypted |
| Backups | no automatic | automatic versioning |

Rule: local for learning and solo experiments, remote with locking for anything
shared or production. That's the exam's expected answer too.

## Backend configuration

```hcl
terraform {
  backend "s3" {
    bucket       = "prd-terraform-state"
    key          = "prod/terraform.tfstate"
    region       = "us-east-1"
    use_lockfile = true
  }
}
```

Azure:

```hcl
terraform {
  backend "azurerm" {
    storage_account_name = "prod-terraform"
    container_name       = "tfstate"
    key                  = "prod.terraform.tfstate"
  }
}
```

Two rules that show up on the exam:
- Backend config goes in the **`terraform` block**, not a `provider` block
- You **must run `terraform init`** after adding or changing backend config

Never put credentials in the backend block — use roles or environment variables.

**S3 state locking is now `use_lockfile = true`. DynamoDB-based locking is
deprecated.** If a practice question offers a DynamoDB table for locking, that's
the old answer.

## Inspecting state

```bash
terraform state list                    # addresses of all managed resources
terraform show                          # full human-readable state or plan
terraform state show aws_vpc.vpc        # one resource's attributes
```

Workflow: `state list` to find the exact address, then `state show` to inspect it.

### Legacy state commands

```bash
terraform state mv      # → replaced by the moved block
terraform state rm      # → replaced by the removed block
terraform state pull    # manual, rare
terraform state push    # manual, rare
```

HashiCorp is moving to configuration-as-code for state operations, since config
blocks are version-controlled and reviewable. **For the 004 exam: know these
exist, but focus on the config-driven blocks.**

## State drift

Drift = someone changed infrastructure outside Terraform (console, CLI, another
tool). Two ways to resolve it:

**1. Revert** — your `.tf` files are the source of truth. Run a normal
`terraform apply` and Terraform pushes reality back to match config. Use when
the manual change was a mistake or unauthorized.

**2. Accept** — reality becomes the truth. Update state to match:

```bash
terraform plan -refresh-only     # preview: what WOULD change in state
terraform apply -refresh-only    # actually update the state file
```

Use when the change is valid and you want to keep it.

`plan -refresh-only` modifies nothing — it's the safe way to investigate drift
before committing.

## Workspaces (CLI)

A workspace is a named container for a separate instance of state. Same config,
same backend, different state per environment.

```bash
terraform workspace list          # show all; * marks the current one
terraform workspace new dev       # create and switch
terraform workspace select dev    # switch
terraform workspace show          # print the current one
terraform workspace delete dev    # delete
```

You're always in one already — `init` creates a workspace called `default`.

### How workspace state is stored

```
my-tf-project/
├── main.tf
├── providers.tf
├── terraform.tfstate            ← default workspace
└── terraform.tfstate.d/
    ├── dev/terraform.tfstate
    └── testing/terraform.tfstate
```

The **default workspace's state stays in the root directory**. Every other
workspace gets a subdirectory under `terraform.tfstate.d/`.

Switching to a fresh workspace and running `terraform state list` returns "No
state file was found" — that workspace hasn't created anything yet.

### CLI workspaces vs HCP Terraform workspaces

| CLI workspace | HCP Terraform workspace |
|---|---|
| Multiple state files for **one configuration** | A complete working directory in the cloud |
| Same code, same backend | Own configuration, variables, and state |
| Lives on your machine or remote backend | Can connect to different repositories |
| `terraform workspace select dev` | VCS integration, run history, team collaboration |
| | Managed via HCP Terraform UI or API |

Same word, different things. This is a classic exam trap.

## Gotchas / exam bait

- Backend config lives in the `terraform` block; `init` required after changing it
- S3 locking = `use_lockfile = true`; DynamoDB locking is deprecated
- `plan -refresh-only` previews, `apply -refresh-only` writes
- Revert drift with a plain `apply`; accept drift with `-refresh-only`
- Default workspace state stays in the root, not in `terraform.tfstate.d/`
- CLI workspace ≠ HCP Terraform workspace
- `state mv`/`state rm` still work but `moved`/`removed` blocks are the 004 answer
- Terraform refreshes state before operations — that's how it detects drift

## Open questions

- (nothing yet)
