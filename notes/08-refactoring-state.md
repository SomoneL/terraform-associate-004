# 08 — Refactoring Terraform State

Covers: State Refactoring, moved block, removed block, import block

## The problem

Reorganizing how Terraform **tracks** infrastructure without changing the
infrastructure itself. Common scenarios:

- Renamed a resource in code
- Reorganizing into modules
- Adopting existing infrastructure
- Wanting to stop managing something but keep it running

Without refactoring blocks, renaming `aws_vpc.vpc` to `aws_vpc.prd_vpc` gives
you:

```
Plan: 1 to add, 0 to change, 1 to destroy.
```

Terraform sees a resource missing from config (destroy) and a new one (create).
It doesn't know it's the same thing.

## Old way vs new way

| Old | New |
|---|---|
| CLI commands: `state mv`, `state rm`, `terraform import` | Config blocks: `moved`, `removed`, `import` |
| Run outside your configuration | Declared in your `.tf` files |
| Not version-controlled | Version-controlled with the infrastructure |
| Hard to review in PRs | Reviewable in PRs |
| One wrong command permanently modifies state | Part of the standard plan/apply workflow, testable first |

## moved block

Tells Terraform you renamed or relocated a resource. Updates **state only** —
no infrastructure changes.

```hcl
moved {
  from = aws_instance.server
  to   = aws_instance.web_server
}

# moving a resource into a module
moved {
  from = aws_s3_bucket.data
  to   = module.storage.aws_s3_bucket.data
}

# moving an entire module
moved {
  from = module.old_app
  to   = module.new_app
}
```

Two arguments: `from` (original address) and `to` (new address).

**You must write the new `resource` block before adding the moved block.**

### Workflow

```
1. Write    — add the new resource blocks (renamed)
2. Write    — add the moved blocks
3. Plan     — validate; should show no destroy
4. Apply    — updates state
5. Delete   — remove the moved blocks once applied
```

Step 5 matters: moved blocks are temporary scaffolding, not permanent config.

## removed block

Stop managing a resource but keep it running.

```hcl
removed {
  from = google_sql_database_instance.prd_db_1

  lifecycle {
    destroy = false
  }
}
```

- `from` — the resource address to drop from state
- `lifecycle { destroy = false }` — **critical**. Without it, Terraform removes
  it from state *and destroys the real resource.*
- Removes from state only; the infrastructure keeps running

**You must also delete the resource block from your config.** Deleting the
resource block alone (without a removed block) destroys the resource.

### Workflow

```
1. Write    — add the removed block(s)
2. Delete   — remove the resource blocks from config
3. Plan     — validate
4. Apply    — updates state
5. Delete   — remove the removed blocks
```

Note the order differs from `moved`: with `moved` you add the new resource block
first; with `removed` you delete the old resource block.

## moved vs removed

> **moved** = "I'm reorganizing my code, update state to match new addresses"
> **removed** = "I'm done managing this with Terraform, remove it from state"

| Need | Block |
|---|---|
| Renaming resources | `moved` |
| Reorganizing into modules | `moved` |
| Stopping Terraform management | `removed` |
| Handing off to another team | `removed` |
| Splitting configurations | `removed` |

## import block

Bring existing infrastructure under Terraform management.

```hcl
import {
  to = github_repository.prd-app-repo
  id = "my-org/production"
}

import {
  to = azurerm_resource_group.prd-rg
  id = "/subscriptions/1234/rg/my-rg"
}

import {
  to = vault_kv_secret_v2.my-secret
  id = "secret/data/my-secret"
}
```

- `to` — which resource block in your config this maps to
- `id` — the provider's real-world identifier for the resource (format varies
  by provider)

### Requirement

**You must create the resource block first**, before importing. Write it by hand
or generate it:

```bash
terraform plan -generate-config-out=PATH
```

That flag is worth remembering — it writes the config for you from the existing
resource.

### Legacy: terraform import command

```bash
terraform import aws_instance.web i-12367890abcdef0
```

- Resource added to state immediately, **no plan step** — direct state
  modification
- Still required writing the configuration manually

**For the exam: know `terraform import` exists, but focus on the `import` block.**

## Gotchas / exam bait

- `removed` without `lifecycle { destroy = false }` **destroys the resource**
- Deleting a resource block with no `removed` block destroys the resource
- `moved` and `import` both require the target resource block to exist first
- `moved` updates state only, never infrastructure
- Delete `moved`/`removed` blocks after applying
- `terraform import` (CLI) has no plan step; the `import` block goes through
  plan/apply
- `terraform plan -generate-config-out=PATH` generates config for an import

## Open questions

- (nothing yet)
