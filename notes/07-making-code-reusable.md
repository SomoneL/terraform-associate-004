# 07 — Making Code Reusable

Covers: Built-In Functions, Dynamic Values, Locals, count, for_each

## Built-in functions

Syntax: `function_name(argument1, argument2, ...)`

Terraform has no user-defined functions — only the built-in set.

```hcl
upper("hello")                        # "HELLO"
min(4, 7, 2, 9, 5)                    # 2
join("-", "hello", "terraform")       # "hello-terraform"
```

### Numeric

```hcl
max(10, 4, 7)          # 10
min(10, 4, 7)          # 4
max(10, 4, var.number) # works with variables
```

### String

```hcl
join("-", ["prod", "web", "us-west-1"])   # prod-web-us-west-1
upper("example")                          # EXAMPLE
lower("HELLO")                            # hello
replace("123-abc", "abc", "xyz")          # 123-xyz
base64encode("my-secret-data")            # bXktc2VjcmV0LWRhdGE=
```

### Network

```hcl
cidrsubnet(aws_vpc.main.cidr_block, 3, 0)   # first /19 out of a /16
cidrsubnet(aws_vpc.main.cidr_block, 3, 1)   # second
```

Arguments: base CIDR, how many bits to add to the prefix, which subnet index.

### Type conversion

```hcl
toset(var.availability_zones)   # list → set, drops duplicates
tolist(...)                     # → list
tomap(...)                      # → map
tostring(...)                   # → string
```

`toset` is the common one: a list with duplicates becomes a set of unique values,
then feeds `for_each`.

Test functions in `terraform console` before putting them in config.

## Interpolation

`${ ... }` evaluates the expression inside and inserts the result into a string.

```hcl
"Hello, ${var.name}!"                           # Hello, Bryan!
"server-${data.aws_region.current.name}-${var.environment}"
                                                # server-us-east-1-dev
"s3-${data.aws_caller_identity.current.account_id}-backups"
```

Only needed inside strings. A bare reference (`instance_type = var.type`) needs
no `${}`.

## Locals

Named values you define once and reference throughout a configuration.

```hcl
locals {
  environment = "dev"
  prefix      = "myorg"
}

resource "github_repository" "dev_repo" {
  name = "${local.prefix}-${local.environment}-repo"
}
```

Reference with `local.<name>` — **singular `local`, even though the block is
`locals`**. That's an easy exam miss.

Common pattern, shared tags:

```hcl
locals {
  common_tags = {
    Name      = "${var.app_name}-server"
    Owner     = var.owner
    ManagedBy = "Terraform"
  }
}

resource "aws_instance" "web_server" {
  tags = local.common_tags
}
```

### Locals vs variables

| | variable | local |
|---|---|---|
| Value set by | the caller (tfvars, CLI, env) | the config itself |
| Purpose | inputs that change per environment | avoid repeating a computed value |
| Reference | `var.name` | `local.name` |

Use locals when the same value or expression appears in several places, or when
combining variables and data sources into one computed value.

## count

```hcl
variable "vm_count" {
  type    = number
  default = 3
}

resource "azurerm_virtual_machine" "example" {
  count    = var.vm_count
  name     = "vm-${count.index}"
  location = "East US"
}
```

- Creates N identical resources from one block
- Index starts at **0**, available as `count.index`
- Reference: `azurerm_virtual_machine.example[0]`

## for_each

```hcl
variable "vms" {
  type = map(string)
  default = {
    "vm1" = "Standard_D2s_v3"
    "vm2" = "Standard_D4s_v3"
    "vm3" = "Standard_B2ms"
  }
}

resource "azurerm_virtual_machine" "example" {
  for_each = var.vms
  name     = each.key
  vm_size  = each.value
}
```

- Takes a **map or set**, not a number
- `each.key` and `each.value` inside the block
- Reference: `azurerm_virtual_machine.example["vm1"]`

## count vs for_each

This is the distinction the exam cares about.

| | count | for_each |
|---|---|---|
| Input | a number | a map or set |
| Identifier | positional index (0, 1, 2) | a unique key |
| Reference | `resource.name[0]` | `resource.name["key"]` |
| Inside the block | `count.index` | `each.key`, `each.value` |
| Removing the middle item | **re-indexes everything after it** — Terraform destroys and recreates | only that one is destroyed |

Use `count` for identical resources where order doesn't matter. Use `for_each`
when resources need different names, sizes, or tags, and when the set will
change over time. `for_each` is more stable.

## Gotchas / exam bait

- `local.<name>` is singular; the block is `locals`
- `count.index` starts at 0
- `for_each` takes a map or set, never a number — use `toset()` on a list first
- Removing an element from a `count` list re-indexes and destroys/recreates
- `each.key`/`each.value` only exist with `for_each`; `count.index` only with `count`
- Terraform has no user-defined functions
- `${}` is only needed inside strings

## Open questions

- (nothing yet)
