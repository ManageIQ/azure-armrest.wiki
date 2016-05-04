### Metrics in Azure

You will probably want to collect metrics on your various resources within Azure at some point. This page explains how to do that.

### Available Metrics

To get metadata about the metrics information itself, you can use the Azure::Insights::MetricsService class. You must know the namespace provider and type of resource that you're using, as well as the resource name and resource group.

If you are unfamiliar with the available namespace providers and resource types, please see the `ArmrestService#providers` or `ArmrestService#provider_info` methods.

Below is a sample program that looks for metrics for available memory on a particular virtual machine.

```
require 'azure-armrest'

conf = Azure::Armrest::ArmrestService.configure(<credentials>)
met  = Azure::Armrest::Insights::MetricsService.new(conf)

rgroup  = 'your_group'
vm_name = 'your_vm'

metrics = met.list('Microsoft.Compute', 'virtualMachines', your_vm, your_group)

time_grains = {
  "PT1M"  => "1 Minute",
  "PT5M"  => "5 Minutes",
  "PT1H"  => "1 Hour",
  "PT12H" => "12 Hours"
}

metrics.each do |metric|
  # Comment this out to see everything
  next unless metric.name.localized_value == "Memory available"

  puts "Metric Name: " + metric.name.localized_value
  puts "Start: " + Time.parse(metric.start_time).to_s
  puts "End: " + Time.parse(metric.end_time).to_s
  puts "Unit: " + metric.unit
  puts "Aggregation Type: " + metric.primary_aggregation_type

  metric.metric_availabilities.each do |ma|
    puts "=" * 40
    puts "Time Grain: " + time_grains[ma.time_grain]
    puts "Endpoint: " + ma.location.table_endpoint

    ma.location.table_info.each do |ti|
      puts "-" * 40
      puts "Table Name: " + ti.table_name
      puts "Start Time: " + Time.parse(ti.start_time).to_s
      puts "End Time: " + Time.parse(ti.end_time).to_s
    end
  end

  puts
end