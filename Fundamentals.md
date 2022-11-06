# Terraform Commands

## Init

Initialise a working directory be that new code or cloned code from version control e.g. Github. Also downloads the providers and creates a **.terraform.lock.hcl**, this file should be included in version control. 

**NOTE: You can show verbose logging by setting the TF_LOG flag**

PowerShell
```PowerShell
$env:TF_LOG="TRACE"
```

Bash
```shell
export TF_LOG="TRACE"
```

```shell
terraform init
```

## Validate

Validate syntax of Terraform configuration files and ensures the configuration is consistent. 

```shell
terraform validate
```

## Plan

Dry run, what is Terrform code going to create, delete, or modify.

```shell
terraform -chdir='.\some path to the terraform root directory\' plan

terraform plan
```

### Plan -out

Output a deployment plan for later use e.g. 

```shell
terraform -chdir='.\some path to the terraform root directory\' plan -out planName -var-file='.\test.tfvars' -var='subscriptionId=000...'

terraform plan -out planName
```

![Terraform Plan](http://github.infratechy.co.uk/images/terraform_plan.gif)


### Plan -state
 
Use a state file outside of the root directory e.g.

```shell
terraform -chdir='.\some path to the terraform root directory\' plan -out 'Env/planName' -var-file='.\test.tfvars' -var='subscriptionId=000...' -state='Env/terraform.tfstate'
```

### Plan -destroy

Dry run of destroy

```shell
terraform plan -destroy
```

You would them use `Terraform apply 'plan'` as per this [example](https://github.com/heathen1878/Terraform/wiki/Fundamentals#apply--state-plan-name) to destroy the resources.

## Apply

Applies changes to ensure the a 'desired state'.

```shell
terraform apply
```

### Apply {Plan Name}

```shell
terraform apply deployment_infra_date
```

### Apply -state {Plan Name} 

```shell
terraform apply -state='Env/terraform.tfstate' 'Env/planName'
```

### Apply -target={Resource Name}

Apply -var variableName={variableValue}

## Destroy

Remove the resources created by Terraform. 

# Blocks

## Terraform

The Terraform settings block for your root module...

The backend block within the Terraform settings block can be used to define where the state file should be located...

```go
terraform {
    backend "azurerm" {}
}


```

## Providers

Terraform relies on providers to manage resources; a provider is a logical abstraction of the upstream API e.g. Azure Resource Manager. Providers can be found [here](https://registry.terraform.io/browse/providers?tier=official%2Cpartner).

## Resources

```go
resource "resource_type" "resource_type_name" {
    argument_name = argument_value
}

// for example
resource "azurerm_resource_group" "my_resource_group" {
    name = "rg-1" // mandatory
    location = "northeurope" // mandatory
    tags = { // optional
        environment = "prod"
    }
}
```

### Meta-Arguments

#### Depends_On

Used to specify dependencies which Terraform cannot automatically resolve.

#### Count

Used to create multiple resources using an integer - like the copy element in ARM.

#### For_each

Used to create multiple resources using a map or set of strings.

#### Provider

Providers are defined within the terraform .tf file. These are downloaded by Terraform when you run terraform init. The providers are stored in a hidden .terraform directory within the working directory.

#### Lifecycle

Customisations for resource types...

# Terraform types
[Maps and Object Patterns and Usage](https://yellowdesert.consulting/2021/05/31/terraform-map-and-object-patterns/#:~:text=Terraform%20variables%20implement%20both%20a%20map%20and%20an,some%20automatic%20conversion%20back%20and%20forth%20between%20them.)