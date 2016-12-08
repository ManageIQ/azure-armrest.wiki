### List of Service Classes

The azure-armrest gem contains a series of "Service" classes that wrap various Azure resources. Most Service classes are descendants of a class called ResourceGroupBasedService, which provides a common set of methods for its subclasses.

[Common Service Class Methods](https://github.com/ManageIQ/azure-armrest/wiki/Common-Resource-Group-Based-Service-Methods)

All classes fall under the Azure::Armrest namespace.

* ArmrestService
* AvailabilitySetService
* Insights::AlertService
* Insights::DiagnosticsService
* Insights::EventService
* Insights::MetricsService
* Network::InboundNatService
* Network::IpAddressService
* Network::LoadBalancerService
* Network::NetworkInterfaceService
* Network::NetworkSecurityGroupService
* Network::RouteService
* Network::RouteTableService
* Network::SecurityRuleService
* Network::SubnetService
* Network::VirtualNetworkService
* ResourceGroupService
* ResourceGroupBasedSubservice
* ResourceProviderService
* ResourceService
* Sql::SqlDatabaseService
* Sql::SqlServerService
* StorageAccountService
* SubscriptionService
* TemplateDeploymentService
* VirtualMachineExtensionService
* VirtualMachineImageService
* VirtualMachineService

