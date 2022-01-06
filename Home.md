## Fundamentals
[Terraform Commands](./fundamentals)

### Authentication

#### Local Development
[Local authentication](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/guides/azure_cli)

```shell
# Login using Azure CLI
az login

# What is the default subscription?
az account show -o table

# List Subscriptions
az account list -o table

# Set subscription
az account set --subscription="SubscriptionId"
```

[MSI authentication](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/guides/managed_service_identity)

[SP authentication](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/guides/service_principal_client_certificate)

## Terraform state
Lab / dev - local state is fine whereas in production environments state should be stored remotely.