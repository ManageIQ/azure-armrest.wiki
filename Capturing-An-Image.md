### Capturing An Image

If you want to capture an image that you can use for future provisioning, then you will need to capture it. This requires a series of steps.

For our example, we'll assume that you've provisioned a Windows VM and that it's currently running.

### Get the winrm gem

We'll need to run sysprep on the VM before we begin. Because this is a Windows VM, we'll need to use the winrm gem to run a command remotely. You could, of course, use Microsoft Remote Desktop instead and do this manually if you prefer.

    gem install winrm

With that installed, connect and run sysprep. This will automatically shutdown the VM upon completion, and may take a few minutes.

```
require 'winrm'

endpoint = 'http://1.2.3.4:5985/wsman' # Put actual IP here
username = 'foo\Administrator' # Or whomever
password = 'xxx' # Put real password here

# Your exact options may vary
winrm = WinRM::WinRMWebService.new(
  endpoint,
  :ssl,
  :user         => username,
  :pass         => password,
  :disable_sspi => true
)

winrm.set_timeout(1800) # YMMV
script = "$Env:SystemRoot\system32\sysprep\sysprep.exe /generalize /oobe /shutdown"

winrm.create_executor do |exec|
  results = exec.run_powershell_script(script)
  error = results.stderr
  puts "Error: #{error}" if error && error.size > 0
end
```

### Setup credentials

You'll need to setup your credentials with a tenant ID, client ID, and client key. If you have more than one subscription associated with your tenant, I recommend specifying the subscription ID as well.
```
require 'azure-armrest'

conf = Azure::Armrest::ArmrestService.configure(
  :client_id       => 'xxx',
  :client_key      => 'yyy',
  :tenant_id       => 'zzz',
  :subscription_id => 'xxx'
)
```

### Deallocate the VM

First we'll need to deallocate the virtual machine
```
vms = Azure::Armrest::VirtualMachineService.new(conf)

your_vm   = 'your-winimg'
res_group = 'your_resource_group'

vms.deallocate(windows_vm, res_group)
```

### Generalize and Capture the VM

Once the VM is deallocated, we need to first generalize it, i.e. make it suitable as an image that other VM's can then be provisioned from, then capture it.
```
vms.generalize(windows_vm, res_group)

options = {
  :vhdPrefix => "test-win2k12-img", # Or whatever
  :destinationContainerName => "your-test-container",
  :overwriteVhds => true
}

vms.capture(your_vm, options, res_group)
```

### View it

Your captured image now resides in the storage account as a blob. You can view it in the portal under Blob service -> system -> Microsoft.Compute -> Images -> your-test-container.

You can also see it using the armrest gem like so:

```
sas = Azure::Armrest::StorageAccountService.new(conf)
storage_acct_name = 'your_storage_acct'
p sas.list_private_images(res_group)
```

### More Reading

This documentation basically follows this blog post: http://www.codeisahighway.com/how-to-capture-your-own-custom-virtual-machine-image-under-azure-resource-manager-api/