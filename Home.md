Welcome to the azure-armrest wiki! Here you will find documentation on how to use the azure-armrest gem to interface with the Microsoft Azure cloud platform using Ruby.

## Getting Started

First, you'll need the gem.

    gem install azure-armrest

## Connecting

At the moment, the azure-armrest gem requires a service account. That means you'll need a tenant ID, a client ID and a client key. Once you have those, you can create a configuration object like so.

    conf = Azure::Armrest::ArmrestService.configure(
      :tenant_id       => "xxxxxxxxx",
      :client_id       => "yyyyyyyyy",
      :client_key      => "zzzzzzzzz",
      :subscription_id => "abcd1234xyz" # Optional
    )

Note that you are not obligated to provide a subscription ID. However, if you do not, the gem will use the first subscription ID it finds for your credentials.

Now that you have a configuration object, you can pass it to the various "Service" classes. These are basically organized and modeled after the Windows API.

    vms = Azure::Armrest::VirtualMachineService.new(conf)
    sas = Azure::Armrest::StorageAccountService.new(conf)
