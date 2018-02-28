### Getting Started

If you don't already have credentials, you'll need to get some:

[Adding a Service Principal](https://github.com/ManageIQ/azure-armrest/wiki/Adding-a-Service-Principal)

Then, you'll need the gem.

    gem install azure-armrest

### Connecting

At the moment, the azure-armrest gem requires a service account. That means you'll need a tenant ID, a client ID and a client key. Once you have those, you can create a configuration object like so.

     # Or, require 'azure/armrest' - either one will work.
    require 'azure-armrest'

    # For versions older than 0.3.0 use Azure::Armrest::ArmrestService.configure
    conf = Azure::Armrest::Configuration.new(
      :tenant_id       => "xxxxxxxxx",
      :client_id       => "yyyyyyyyy",
      :client_key      => "zzzzzzzzz",
      :subscription_id => "abcd1234xyz"
    )

*Note that versions of this gem older than 0.3.0 did not obligate you to provide a subscription ID and would use the first enabled subscription ID it found for your credentials. In version 0.3.x, the subscription ID is both mandatory and validated internally. As of version 0.4.x, the subscription ID is optional within the Configuration constructor, but its presence is required for almost all Service classes.*

You may also specify a `:resource_group` identifier. If provided, all resource group based services will use that group for all methods by default. Otherwise, you must specify the resource group for most methods.

As of 0.5.0 you can also specify an `:environment` to the constructor. At this time there are two supported environments out of the box - Environment::Public and Environment::USGovernment. More will eventually be added, but you can also construct your own.

Now that you have a configuration object, you can pass it to the various "Service" classes. These are basically organized and modeled after the Azure REST API.

    vms = Azure::Armrest::VirtualMachineService.new(conf)
    sas = Azure::Armrest::StorageAccountService.new(conf)

### HTTP Proxies

You can specify an HTTP proxy in the configure method if necessary setting the :proxy key in the ArmrestService.configure method. By default it will use your 'http_proxy' environment variable, if set.

Because storage account models make their own requests for blobs, tables and files, you may need to set the proxy on those objects separately. They also use your 'http_proxy' environment variable, if set.

### Using Application Credentials with the CLI

If you've registered your app, but would rather use the CLI than the azure-armrest gem, you can use them to login like so:

`az login --service-principal -u <dev_url> -t <tenant_id> -p <client_key>`

Where `dev_url` is the URL that you registered when you created your application, and `client_key` was they key you created during the registration process.