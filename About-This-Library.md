#### Support

The azure-armrest gem only supports the Azure Resource Manager (ARM) approach to MS Azure, also known as "V2". It does NOT support the older Azure Service Manager (ASM) interface, also known as "classic".

#### Dependencies

The following libraries are required to use this gem:

* json
* rest-client
* cache_method
* azure-signature
* activesupport
* nokogiri

#### Development Dependencies

The following libraries are optional and only necessary for development and testing.

* bundler
* rake
* rspec 3
* codeclimate-test-reporter
* timecop

#### A Bit More Information on Classic Azure

While this library does not support classic Azure, the V2 REST API does provide limited support for it. You can still gather information on classic resources by specifying a provider of "Microsoft.Classic" (instead of Microsoft.Compute) in your service class instance.

Note that this support is largely relegated to information gathering only. You cannot start or stop a classic VM using this gem, for example, though you could get a list of classic VM's.