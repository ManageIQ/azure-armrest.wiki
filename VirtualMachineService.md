The VirtualMachineService class is likely to be used extensively, and it contains additional methods not inherited from ResourceBaseServiceClass, so we cover it in some detail here.

#### Getting Started

```
# Get your VirtualMachineService instance
vms = Azure::Armrest::VirtualMachineService.new(conf)
```

#### Common Methods

The VirtualMachineService class supports the common methods available to all ResourceBaseGroupService subclasses.

```
rg = 'some_resource_group'

vm = vms.get('some_vm', rg)
vms.list(rg).each{ |vm| p vm.name }
vms.list_all(rg).each{ |vm| p vm.name }
vms.delete('some_vm', rg)
```

#### Additional Methods

```
# Returns a list of VirtualMachineSize objects that contain information about available
# VM sizes that can be provisioned.
series = vms.series.first
p series.name
p series.number_of_cores
p series.os_disk_size_in_mb
```

#### Instance View vs Model View