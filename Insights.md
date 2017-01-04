### Insights

Insights is a generic Azure umbrella term that refers to various diagnostic and performance data for your cloud.

### Enabling Insights

You must first register the Microsoft.Insights provider in order to collect insights information, such as metrics or events. Using the Azure CLI you can get a list of providers like so:

    azure provider show Microsoft.Insights

If it is not registered, you can register it using the following command, which may take a few minutes:

    azure provider register Microsoft.Insights

You could use the `ResourceProviderService#register` method as well if you want to use the azure-armrest gem, but for one-off commands like this I prefer the CLI.

### Available Insights

[Metrics](https://github.com/ManageIQ/azure-armrest/wiki/Insights:-Metrics)