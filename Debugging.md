If you want to see the low level http requests being made behind the scenes, a simple approach is to set the log to STDOUT, or to whatever file you want.

    # Send output to stdout
    Azure::Armrest::Configuration.log = STDOUT

    # Or to a file
    Azure::Armrest::Configuration.log = File.open("/Users/you/some.log")

This is a thin wrapper around RestClient.log.

Please keep in mind that no filtering happens (yet anyway), so you will see the authorization header output if you log this information. A possible way around this would be to use specify a Logger instance with a custom filter attached.
