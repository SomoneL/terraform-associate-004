# 09 — Intro to Terraform Modules

Covers: What Modules Are, Parent/Child Modules, Module Versioning, Module Block,
Variable Scope

## What a module is

A container for related resources used together. The primary way to package and
reuse configurations.

A module is just a regular Terraform configuration that's been variablized —
the same `main.tf`, `variables.tf`, `outputs.tf` you already write. Nothing
exotic.

Why: break large configs into logical units, share standardized building blocks
across teams, enforce naming conventions and security controls consistently.

## Parent and child

- **Parent module** (also called root or calling module) — references and
  configures other modules
- **Child module** — the reusable component being called

All three names mean the same thing: parent = root = calling. The exam may use
any of them.

Modules can come from a registry, a Git repo, or a local directory.

## module block

```hcl
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "4.0.1"

  name = var.vpc_name
  cidr = var.vpc_cidr_block

  azs             = ["us-west-2a", "us-west-2b"]
  private_subnets = ["10.0.1.0/24"]
  public_subnets  = ["10.0.101.0/24"]

  enable_nat_gateway = true
  single_nat_gateway = true
}
```

Three parts:
- `source` — **required.** Where the module lives (registry path, Git URL, or
  local path)
- `version` — which version to use (registry modules only)
- everything else — values passed into the child module's variables

## Child module anatomy

```hcl
# child module: variables.tf
variable "cidr_block" {
  type    = string
  default = "10.0.0.0/16"
}

variable "name" {
  type    = string
  default = ""
}

# child module: main.tf
resource "aws_vpc" "vpc" {
  name       = var.name
  cidr_block = var.cidr_block

  tags = {
    Name = var.name
  }
}

# child module: outputs.tf
output "vpc_id" {
  value = aws_vpc.vpc.id
}
```

A child module **must define one or more resources** — that's where the actual
resource blocks live. Its outputs are how data gets back out.

## Variable scope and isolation

**Each module has its own isolated variable scope.** This is the concept the
exam tests hardest.

- The root module's variables are **not** visible inside a child module
- A child module's variables and resources are **not** visible from the root
- Both parent and child can define variables with the same or different names —
  they're unrelated

### Passing data in

Values go through the module block's arguments, mapped to the child's variable
names:

```hcl
# root module
variable "cidr_block" {
  type    = string
  default = "192.168.0.0/16"
}

module "prod_vpc" {
  source = "terraform-aws-modules/vpc/aws"

  name = "my-vpc"
  cidr = var.cidr_block     # root's var.cidr_block → child's var.cidr
}
```

The argument name on the left is the **child's** variable name. The expression
on the right is evaluated in the **root's** scope.

### Getting data out

The root module does **not** have access to a child module's data by default.
The child must declare an `output`, and the root references it as
`module.<module_name>.<output_name>`:

```hcl
# root module
output "vpc_id" {
  value = module.prod_vpc.vpc_id
}
```

So the full round trip: root variable → module block argument → child variable →
child resource → child output → `module.name.output` in the root.

## Module versioning

Modules change over time — new functionality, provider API changes, breaking
changes. Pin the version so a module update doesn't surprise you:

```hcl
module "prod_vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "5.12.0"

  name = "my-vpc"
  cidr = var.cidr_block
}
```

Same version-constraint syntax as providers (`~>`, `>=`, exact). `version` works
for registry modules; Git sources pin with a `ref` in the source URL instead.

## Gotchas / exam bait

- `source` is the only required argument in a module block
- Module variable scope is isolated in both directions
- The root cannot read a child's variables or resources — only its **outputs**
- Reference a module output as `module.<name>.<output>`, not
  `module.<name>.<resource>.<attribute>`
- A child module must contain at least one resource
- `version` only applies to registry modules; Git sources use `ref=`
- Parent = root = calling module (three names, one thing)
- Modules are ordinary configurations, not a special file format

## Open questions

- (nothing yet)
