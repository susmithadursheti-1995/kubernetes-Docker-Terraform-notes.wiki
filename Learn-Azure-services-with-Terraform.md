
***
https://learn.microsoft.com/en-us/azure/key-vault/keys/quick-create-terraform?tabs=azure-cli

Azure Key Vault is a cloud service that provides a secure store for secrets, such as keys, passwords, and certificate. 
This article focuses on the process of deploying a Terraform file to create a key vault and a key.

![image](https://github.com/user-attachments/assets/56bd5d67-9916-47fd-a69f-a8383e941454)
![image](https://github.com/user-attachments/assets/3f8573d8-1b17-4def-9933-6b10e842b6ea)

Terraform enables the definition, preview, and deployment of cloud infrastructure. Using Terraform, you create configuration files using HCL syntax. 
The HCL syntax allows you to specify the cloud provider - such as Azure - and the elements that make up your cloud infrastructure. 
After you create your configuration files, you create an execution plan that allows you to preview your infrastructure changes before they're deployed.
Once you verify the changes, you apply the execution plan to deploy the infrastructure.

In this article, you learn how to:

Create a random value for the Azure resource group name using random_pet
Create an Azure resource group using azurerm_resource_group
Create a random value using random_string
Create an Azure key vault using azurerm_key_vault
Create an Azure key vault key using azurerm_key_vault_key

Create a directory in which to test and run the sample Terraform code and make it the current directory.


     provider "azurerm" {

        features {

          key_vault {

            purge_soft_delete_on_destroy    = true

            recover_soft_deleted_key_vaults = true

           }

        }

      }





![image](https://github.com/user-attachments/assets/9b6e7264-a83e-4fed-b58b-14b975df75cb)
![image](https://github.com/user-attachments/assets/0d16a41b-2329-4e95-8540-4beddef57278)





     data "azurerm_client_config" "current" {}

![image](https://github.com/user-attachments/assets/7a4b0f12-c966-472f-96bf-8b2b96495e7e)



     resource "azurerm_resource_group" "example" {

        name     = "example-resources"

        location = "West Europe"

     }

![image](https://github.com/user-attachments/assets/2e0b2cca-0e45-432b-817c-b32db7defc02)


       resource "azurerm_key_vault" "example" {

          name                        = "examplekeyvault"

          location                    = azurerm_resource_group.example.location

          resource_group_name         = azurerm_resource_group.example.name

          enabled_for_disk_encryption = true

          tenant_id                   = data.azurerm_client_config.current.tenant_id

          soft_delete_retention_days  = 7

          purge_protection_enabled    = false


          sku_name = "standard"

![image](https://github.com/user-attachments/assets/b0be1ffc-ac85-445a-b7bf-7c4fec52628f)


        access_policy {

           tenant_id = data.azurerm_client_config.current.tenant_id

            object_id = data.azurerm_client_config.current.object_id


    key_permissions = [

      "Get",

    ]


    secret_permissions = [

      "Get",

    ]


    storage_permissions = [

      "Get",

    ]

   }

 }
![image](https://github.com/user-attachments/assets/0d1565bd-39bd-43d1-b051-b7f0989dbbb5)


***
