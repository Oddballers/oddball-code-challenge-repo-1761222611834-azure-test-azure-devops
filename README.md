# oddball-code-challenge-repo-1761222611834-azure-test-azure-devops

# Coding Challenge

## Problem Description
Josh, this coding challenge is for the Azure Devops position you are applying for. The challenge is designed to test your skills at an intermediate level. You will be tasked with improving a CI/CD pipeline script and a Terraform configuration. 

## Requirements
1. Review and improve the provided Azure DevOps pipeline YAML file.
2. Identify and fix issues in the Terraform configuration that could lead to deployment failures.
3. Ensure that the pipeline and Terraform configurations are optimized for deployment efficiency.

## Technical Specifications  
- The pipeline should build a .NET application and deploy it to Azure App Service.
- The Terraform configuration should set up an Azure Resource Group and an App Service.
- You have 90 minutes to complete the challenge.

## Starter Files

### File 1: azure-pipeline.yml
```yaml
trigger:
- main

pool:
  vmImage: 'ubuntu-latest'

steps:
- task: DotNetCoreCLI@2
  displayName: 'Restore NuGet packages'
  inputs:
    command: 'restore'
    projects: '**/*.csproj'

- task: DotNetCoreCLI@2
  displayName: 'Build project'
  inputs:
    command: 'build'
    projects: '**/*.csproj'
    arguments: '--configuration Release'

- task: AzureWebApp@1
  displayName: 'Deploy Azure App Service'
  inputs:
    azureSubscription: 'YourAzureSubscription'
    appName: 'YourAppName'
    package: '$(System.DefaultWorkingDirectory)/**/*.zip'
```

### File 2: main.tf
```hcl
provider "azurerm" {
  features {}
}

resource "azurerm_resource_group" "example" {
  name     = "example-resources"
  location = "West US"
}

resource "azurerm_app_service_plan" "example" {
  name                = "example-appserviceplan"
  location            = azurerm_resource_group.example.location
  resource_group_name = azurerm_resource_group.example.name
  sku {
    tier     = "Basic"
    size     = "B1"
  }
}

resource "azurerm_app_service" "example" {
  name                = "example-app-service"
  location            = azurerm_resource_group.example.location
  resource_group_name = azurerm_resource_group.example.name
  app_service_plan_id = azurerm_app_service_plan.example.id

  app_settings = {
    "SOME_SETTING" = "SomeValue"
  }
}
```

### File 3: variables.tf
```hcl
variable "location" {
  description = "The Azure location to deploy resources"
  default     = "West US"
}

variable "resource_group_name" {
  description = "The name of the resource group"
  default     = "example-resources"
}

variable "app_service_plan_name" {
  description = "The name of the App Service Plan"
  default     = "example-appserviceplan"
}
```

## Sample Data (if applicable)
No additional sample data is required for this challenge.

## Evaluation Criteria
1. Successful identification and correction of errors in the YAML and Terraform files.
2. Quality and efficiency of the solutions provided.
3. Adherence to best practices in Azure DevOps and Terraform configurations.

## Submission Instructions
- Please zip your modified files and submit them in .zip format.
- Ensure that your changes are clearly documented in a README file included in the zip.