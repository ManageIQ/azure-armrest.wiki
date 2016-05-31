### Getting Started

If you don't already have credentials, you'll need to get some:

[Adding a Service Principal](https://github.com/ManageIQ/azure-armrest/wiki/Adding-a-Service-Principal)

Then, you'll need the gem.

    gem install azure-armrest

### Connecting

At the moment, the azure-armrest gem requires a service account. That means you'll need a tenant ID, a client ID and a client key. Once you have those, you can create a configuration object like so.

     # Or, require 'azure/armrest' - either one will work.
    require 'azure-armrest'

    conf = Azure::Armrest::ArmrestService.configure(
      :tenant_id       => "xxxxxxxxx",
      :client_id       => "yyyyyyyyy",
      :client_key      => "zzzzzzzzz",
      :subscription_id => "abcd1234xyz" # Optional
    )

Note that you are not obligated to provide a subscription ID. However, if you do not, the gem will use the first enabled subscription ID it finds for your credentials.

You may also specify a resource_group identifier. If provided, all resource group based services will use that group for all methods by default. Otherwise, you must specify the resource group for most methods.

Now that you have a configuration object, you can pass it to the various "Service" classes. These are basically organized and modeled after the Windows API.

    vms = Azure::Armrest::VirtualMachineService.new(conf)
    sas = Azure::Armrest::StorageAccountService.new(conf)

### HTTP Proxies

You can specify an HTTP proxy in the configure method if necessary setting the :proxy key in the ArmrestService.configure method. By default it will use your 'http_proxy' environment variable, if set.

Because storage account models make their own requests for blobs, tables and files, you may need to set the proxy on those objects separately. They also use your 'http_proxy' environment variable, if set.