### Introduction

This explains the multi-step process of provisioning a VM from the Azure Marketplace from scratch. In all code examples I assume that you have required the azure-armrest gem and have previously stored your configuration object in the variable `conf`. I will also use the variables `resource_group` and `location`, and assume that all of your resources will be in the same resource group and the same location.

    require 'azure-armrest'
    conf = Azure::Armrest::ArmrestService.configure(<credentials>)

    resource_group = 'your_resource_group'
    location = 'centralus'

While not all resources necessarily need to reside in the same location, I have done so for ease of demonstration, as well as sanity.

Also keep in mind that I do not cover every possible option for all of the resources I generate here - there are just too many. The goal is to provide you with the basics. I will link to the full documentation where appropriate, and you can adjust as needed.

### Step 1: Create Storage

In order to create a VM, you will need a storage account. You can use an existing one or create a new one. Keep in mind that multiple VM's can share a storage account. You do not need to create one for every VM. But I show both for our purposes:

```
sas = Azure::Armrest::StorageService.new(conf)

# Use an existing storage account
storage = sas.get('your_storage', resource_group)

# Create a new storage account

# Current version
options = {
  :location => 'Central US',
  :tags     => {:your_company => true},
  :sku      => {:name => 'Standard_LRS'},
  :kind     => 'Storage'
}

# Old version
sas.api_version = '2015-06-15'

options = {
  :location   => 'Central US',
  :tags       => {:your_company => true},
  :properties => {:accountType => 'Standard_LRS'}
}

sas.create('your_storage', resource_group, options)
storage = sas.get('your_storage', resource_group)
```

#### Additional information on creating a storage accounts

https://msdn.microsoft.com/en-us/library/azure/mt163564.aspx