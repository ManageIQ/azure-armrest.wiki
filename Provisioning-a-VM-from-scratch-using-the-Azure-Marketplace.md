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

### Step 2: Create a Public IP Address

Presumably you will want to access your VM externally, so you'll need to create a public IP address for it. For our purposes, we'll create a typical dynamic IPv4 resource. Note that this resource isn't available until it's actually attached to a NIC, and that NIC is attached to a VM. More on that later.

```
ips = Azure::Armrest::Network::IpAddressService.new(conf)

options = {
  :location => location,
  :properties => {
    :publicIPAddressVersion   => 'IPv4',
    :publicIPAllocationMethod => 'Dynamic',
    :idleTimeoutInMinutes     => 4,
    :dnsSettings => {
      :domainNameLabel => 'your_domain',
      :fqdn            => 'whatever.centralus.cloudapp.azure.com'
    }
  }
}

ips.create('your_public_ip', resource_group, options)
```
#### Additional information on creating a public IP resource

https://msdn.microsoft.com/en-us/library/azure/mt163590.aspx

### Step 3: Create a Virtual Network

Before we can create a NIC and attach our public IP address to it, we'll need a Virtual Network. You can use an existing one or create a new one:

```
vns = Azure::Armrest::Network::VirtualNetworkService.new(conf)

# Get an existing virtual network
vnet = vns.get('your_network', resource_group)

# Create a new virtual network
# TODO: Add this
```
#### Additional information on creating virtual networks

https://msdn.microsoft.com/en-us/library/azure/mt163661.aspx

### Step 4: Create a NIC

Now that you have a public IP and a virtual network, we need to create a NIC with the associated public IP, and attach it to the virtual network's subnet.
```
ip     = ips.get('your_public_ip', resource_group)
vnet   = vns.get('your_virtual_network', resource_group)
subnet = vnet.properties.subnets.first

options = {
  :name       => name,
  :location   => location,
  :properties => {
    :ipConfigurations => [
      {
        :name => name,
        :properties => {
          :subnet          => {:id => subnet.id},
          :publicIPAddress => {:id => ip.id}
        }
      }
    ]
  }
}

nis.create(name, group, options)
```

#### Additional information on creating network interface cards.

https://msdn.microsoft.com/en-us/library/azure/mt163668.aspx

### Step 5: Find out what's on the Marketplace

Before you can provision a VM you need to know what's available to you. For our purposes we'll need publisher information, their offers, the skus, and their versions. You can get at that information like so:

```
vmis = Azure::Armrest::VirtualMachineImageService.new(conf)

# Get a list of publisher objects, e.g. 'Canonical', 'MicrosoftWindowsServer'
p vmis.publishers(location).map(&:name)

# Get a list of offers from that publisher, e.g. 'WindowsServer', 'UbuntuServer'
p vmis.offers(location, 'MicrosoftWindowsServer').map(&:name)

# Get a list of SKU's for that offer, e.g. '2008-R2-SP1', '16.04.0-LTS'
p vmis.skus(offer, location, publisher)

# Get a list of versions for that SKU, e.g. '16.04.201604203'
p vmis.versions(sku, offer, location, publisher)