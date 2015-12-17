The ResourceGroupBasedService class serves as an abstract base class from which most current and future service classes are subclassed. It provides a common set of methods, and handles all the REST url generation and method calling internally so that its subclasses don't have to.

The common set of methods are:

* create
* delete
* get
* list
* list_all
* update

#### Create or Update

The create method takes a name, a resource group, and a hash of options.

```
# Example:

nis = Azure::Armrest::Network::NetworkInterfaceService.new(conf)

options = {
  :location => 'westus',
  :properties => {
    :ipConfigurations => [
      {:name => 'testIP', :properties => {:subnet => {:id => some_subnet_id}}}
    ]
  }
}

nis.create('test-nic', 'some_group', options)
```

The exact nature of the options hash is dependent on the type of resource you are trying to create. The documentation for which parameters are required and which are optional is far too extensive for us to document inline. Therefore, it requires that you look up the Azure REST documentation yourself to see which options you must pass, and in what configuration.

Note that the update method is really just an alias for create. The Azure API will simply update the existing resource if it already exists.