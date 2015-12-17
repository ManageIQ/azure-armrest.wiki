Almost all Service classes return corresponding model objects for the returned results. For example, the various methods of the VirtualMachineService class return VirtualMachine objects. These are wrapper classes that convert the raw JSON into a bonafide Ruby object.

The JSON hash keys become available as methods, so you no longer need to use hash keys to reference the various properties.

```
Example:

# Assume we got our configuration object earlier
vms = Azure::Armrest::VirtualMachineService.new(conf)

vm = vms.get('some_vm', 'some_resource_group')

puts vm.name
puts vm.properties.storage_profile.os_disk.vhd.uri

# Versus

puts vm['name']
puts vm['properties']['storage_profile']['os_disk']['vhd']['uri']
```
Note that either approach may be used.

The properties/methods available on the object depend what the Azure API returns for that particular REST call. If you are unsure of the properties/methods available for the returned object, an easy way to inspect the object is to call either .to_json or .to_h on the object.

```
# Example:
require 'pp'
nis = Azure::Armrest::Network::NetworkInterfaceService.new(conf)
nic = nis.list(some_group).first

pp nic.to_json
pp nic.to_h

```

Note that StorageAccount model objects are special in that they have custom methods:

[StorageAccounts](https://github.com/ManageIQ/azure-armrest/wiki/Storage-Accounts)





