# Terraform Commands

## Init

Initialise a working directory be that new code or cloned code from version control e.g. Github. Also downloads the providers and creates a **.terraform.lock.hcl**, this file should be included in version control. 

**NOTE: You can show verbose logging by setting the TF_LOG flag**

```PowerShell
$env:TF_LOG="TRACE"
```

```terraform
terraform init
```

## Validate

Validate syntax of Terraform configuration files and ensures the configuration is consistent. 

```terraform
terraform validate
```

## Plan

Dry run, what is Terrform code going to create, delete, or modify.

```terraform
terraform -chdir='.\some path to the terraform root directory\' plan

terraform plan
```

### Plan -out

Output a deployment plan for later use e.g. 

```terraform
terraform -chdir='.\some path to the terraform root directory\' plan -out planName -var-file='.\test.tfvars' -var='subscriptionId=000...'

terraform plan -out planName
```

![Terraform Plan](http://github.infratechy.co.uk/images/terraform_plan.gif)


### Plan -destroy

Dry run of destroy

```terraform
terraform plan -destroy
```

## Apply

Applies changes to ensure the a 'desired state'.

```terraform
terraform apply
```

### Apply {Plan Name}

```terraform
terraform apply deployment_infra_date
```

### Apply -target={Resource Name}

Apply -var variableName={variableValue}

## Destroy

Remove the resources created by Terraform. 

# Providers

Terraform relies on providers to manage resources; a provider is a logical abstraction of the upstream API e.g. Azure Resource Manager. Providers can be found [here.](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs)


