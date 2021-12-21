## Terraform Command Line

**Init** 

Initialise a working directory be that new code or cloned code from version control e.g. Github.

** You can show verbose logging by setting the TF_LOG flag **

```PowerShell
$env:TF_LOG="TRACE"
```

```terraform
terraform init
```

**Plan** 

Dry run, what is Terrform code going to create, delete, or modify. 

```terraform
terraform -chdir='.\some path to the terraform root directory\' plan

terraform plan
```

**Plan -out** 

Output a deployment plan e.g. 

```terraform
terraform -chdir='.\some path to the terraform root directory\' plan -out planName

terraform plan -out planName
```

![Terraform Plan](http://github.infratechy.co.uk/images/terraform_plan.gif)


**Plan -destroy**

Dry run of destroy

```terraform
terraform plan -destroy
```

**Apply**

```terraform
terraform apply
```

**Apply {Plan Name}**

```terraform
terraform apply deployment_infra_date
```

**Apply -target={Resource Name}**

Apply -var variableName={variableValue}

Destroy - remove the resources created by Terraform. 

Providers - shows all providers being used witin the configuration.

Terraform can be coded using native syntax

```terraform
resource "terraform_resource_type" "name" {
    name = "resource_name"
}
```
or
```json
{
    "resource": {
        "terraform_resource_type": {
            "name": {
                "name": "resource_name"
            }
        }
    }
}
```

The resource type and name together form a identifier and these must be unique within the module.

Providers are plugins which offer a collection of resource types.

### Meta-Arguments

**Depends_On** 

Used to specify dependencies which Terraform cannot## Terraform Command Line

**Init** 

Initialise a working directory be that new code or cloned code from version control e.g. Github.

```terraform
terraform init
```

**Plan** 

Dry run, what is Terrform code going to create, delete, or modify

```terraform
terraform plan
```

**Plan -out** 

Output a deployment plan e.g. 

```terraform 
terraform plan -out deployment_infra_date
```

**Plan -destroy**

Dry run of destroy

```terraform
terraform plan -destroy
```

**Apply**

```terraform
terraform apply
```

**Apply {Plan Name}**

```terraform
terraform apply deployment_infra_date
```

**Apply -target={Resource Name}**

Apply -var variable={variable}

Destroy - remove the resources created by Terraform. 

Providers - shows all providers being used witin the configuration.

Terraform can be coded using native syntax

```terraform
resource "terraform_resource_type" "name" {
    name = "resource_name"
}
```
or
```json
{
    "resource": {
        "terraform_resource_type": {
            "name": {
                "name": "resource_name"
            }
        }
    }
}
```

The resource type and name together form a identifier and these must be unique within the module.

Providers are plugins which offer a collection of resource types.

### Meta-Arguments

**Depends_On** 

Used to specify dependencies which Terraform cannot automatically infer.

**Count**

Used to create multiple resources using an integer - like the copy element in ARM.

**For_each**

Used to create multiple resources using a map or set of strings.

**Provider**

Which resource provider to use for resource types overiding what Terraform my select by default.

**Lifecycle**

Customisations for resource types...

**Provisioner and connection**

Additional configuration after the resource creation.


Operational timeout blocks can be specified within the resource type - the resource type documentation will determine what is supported. 



 automatically infer.

**Count**

Used to create multiple resources using an integer - like the copy element in ARM.

**For_each**

Used to create multiple resources using a map or set of strings.

**Provider**

Providers are defined within the terraform .tf file. These are downloaded by Terraform when you run 
```terraform
terraform init
```
The providers are stored in a hidden .terraform directory within the working directory.

The Azure provider supports Azure Cli for interactive logons and either a Service Principal or Managed Service Identity for CI.

Authentication guidance can be found [here](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs#authenticating-to-azure)

**Workspaces**

The default workspace is 'default' - this is created when terraform init is run and holds the terraform.tfstate. Additional workspaces can be created which have distinct state files associated with the same terraform code. 

**State**

Terraform state can show you what Terraform is tracking - each workspace has its own state file, which is listed under terraform.tfstate.d.

**Lifecycle**

Customisations for resource types...

**Provisioner and connection**

Additional configuration after the resource creation.


Operational timeout blocks can be specified within the resource type - the resource type documentation will determine what is supported. 



