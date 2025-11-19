# terraform-azure-resource-group

A basic Terraform module that creates a single Azure resource group.

## Usage

```hcl
module "resource_group" {
  source   = "github.com/fourcee/terraform-azure-resource-group"
  name     = "my-resource-group"
  location = "eastus"
  tags = {
    Environment = "Production"
    ManagedBy   = "Terraform"
  }
}
```

## Requirements

| Name | Version |
|------|---------|
| terraform | >= 1.0 |
| azurerm | >= 3.0 |

## Providers

| Name | Version |
|------|---------|
| azurerm | >= 3.0 |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| name | The name of the resource group | `string` | n/a | yes |
| location | The Azure region where the resource group will be created | `string` | n/a | yes |
| tags | A mapping of tags to assign to the resource group | `map(string)` | `{}` | no |

## Outputs

| Name | Description |
|------|-------------|
| id | The ID of the resource group |
| name | The name of the resource group |
| location | The location of the resource group |
| tags | The tags assigned to the resource group |

## Example

```hcl
module "resource_group" {
  source   = "github.com/fourcee/terraform-azure-resource-group"
  name     = "rg-myapp-prod"
  location = "eastus"
  tags = {
    Environment = "Production"
    Application = "MyApp"
    ManagedBy   = "Terraform"
  }
}

output "resource_group_id" {
  value = module.resource_group.id
}
```