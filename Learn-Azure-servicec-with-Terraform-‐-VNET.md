![image](https://github.com/user-attachments/assets/da317d73-a473-4e3c-8811-9923e9e37bcf)

https://learn.microsoft.com/en-us/azure/virtual-network/quick-create-terraform?tabs=azure-cli

![image](https://github.com/user-attachments/assets/2afe9da9-fe10-4bda-8e0a-dc1ab0ec7159)

# Resource Group
      resource "azurerm_resource_group" "rg" {
         location = var.resource_group_location
         name     = "${random_pet.prefix.id}-rg"
      }

# Virtual Network
      resource "azurerm_virtual_network" "my_terraform_network" {
        name                = "${random_pet.prefix.id}-vnet"
        address_space       = ["10.0.0.0/16"]
        location            = azurerm_resource_group.rg.location
        resource_group_name = azurerm_resource_group.rg.name
      }

# Subnet 1
      resource "azurerm_subnet" "my_terraform_subnet_1" {
        name                 = "subnet-1"
        resource_group_name  = azurerm_resource_group.rg.name
        virtual_network_name = azurerm_virtual_network.my_terraform_network.name
        address_prefixes     = ["10.0.0.0/24"]
      }

# Subnet 2
      resource "azurerm_subnet" "my_terraform_subnet_2" {
        name                 = "subnet-2"
        resource_group_name  = azurerm_resource_group.rg.name
        virtual_network_name = azurerm_virtual_network.my_terraform_network.name
        address_prefixes     = ["10.0.1.0/24"]
      }

      resource "random_pet" "prefix" {
        prefix = var.resource_group_name_prefix
        length = 1
      }