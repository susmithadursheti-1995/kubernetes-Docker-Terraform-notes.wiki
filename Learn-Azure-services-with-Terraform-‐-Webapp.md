![image](https://github.com/user-attachments/assets/a519e3c9-35e2-42df-aab1-8b3591d4b3d3)

![image](https://github.com/user-attachments/assets/8feac0c9-e857-44aa-a7dd-fb6b4e78bfdc)

![image](https://github.com/user-attachments/assets/828ad0cc-866d-4325-9d72-e1d58f1379a4)

Review the template

The template used in this quickstart is shown below. It deploys an App Service plan and an App Service app on Linux and a sample Node.js "Hello World" app from the Azure Samples repo.

# Configure the Azure provider
   terraform {

      required_providers {

        azurerm = {

         source  = "hashicorp/azurerm"

         version = "~> 3.0.0"

      }

     }

     required_version = ">= 0.14.9"

    }

    provider "azurerm" {

      features {}

    }


# Generate a random integer to create a globally unique name
    resource "random_integer" "ri" {
      min = 10000
      max = 99999
    }

# Create the resource group
    resource "azurerm_resource_group" "rg" {
       name     = "myResourceGroup-${random_integer.ri.result}"
       location = "eastus"
    }

# Create the Linux App Service Plan
     resource "azurerm_service_plan" "appserviceplan" {
        name                = "webapp-asp-${random_integer.ri.result}"
        location            = azurerm_resource_group.rg.location
        resource_group_name = azurerm_resource_group.rg.name
        os_type             = "Linux"
        sku_name            = "B1"
      }

# Create the web app, pass in the App Service Plan ID
       resource "azurerm_linux_web_app" "webapp" {
          name                  = "webapp-${random_integer.ri.result}"
          location              = azurerm_resource_group.rg.location
          resource_group_name   = azurerm_resource_group.rg.name
          service_plan_id       = azurerm_service_plan.appserviceplan.id
          depends_on            = [azurerm_service_plan.appserviceplan]
          https_only            = true
        site_config { 
          minimum_tls_version = "1.2"
          application_stack {
          node_version = "16-lts"
         }
        }
       }

#  Deploy code from a public GitHub repo
       resource "azurerm_app_service_source_control" "sourcecontrol" {
          app_id             = azurerm_linux_web_app.webapp.id
          repo_url           = "https://github.com/Azure-Samples/nodejs-docs-hello-world"
          branch             = "main"
          use_manual_integration = true
          use_mercurial      = false
       }
