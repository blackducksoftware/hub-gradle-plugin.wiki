Please see the gradle documentation for configuring and using gradle located at: [https://gradle.org](https://gradle.org/)  

## Applying Plugin to 'build.gradle' File
Please see the [Quick Start Guide](https://github.com/blackducksoftware/hub-gradle-plugin/wiki#quick-start-guide) 

## Property Overview
This section will describe in more detail the properties to be configured for the plugin.

  * **Connection Properties**
      * **hubUrl** - The url of the hub to connect to to update the project and version information.
      * **hubUsername** - The username to log into the Hub.
      * **hubPassword** - The password to log into the Hub.
      * **hubTimeout** - The request timeout between the plugin Hub server.
  * **Proxy Properties**
      * **hubProxyHost** - The host url of the proxy server to communicate with the Hub.
      * **hubProxyPort** - The port used by the proxy server.
      * **hubNoProxyHosts** - The host names to be ignored by the proxy.
      * **hubProxyUsername** - The username for an authenticated proxy.
      * **hubProxyPassword** - The password for an authenticated proxy.
  * **Risk Report and Policy Properties**
      * **createHubReport** - If set to true, generate the Risk Report files as part of the build process.
      * **hubScanStartedTimeout** - The amount of time in second to wait for the BOM calculation to begin.
      * **hubScanFinishedTimeout** - The amount of time in seconds to wait for the BOM calculation to complete.
  * **Miscellaneous**
      * **hubIgnoreFailure** - If set to true, then do not fail the build if the plugin has an error or throws and exception.

**Please Note:** That some properties contain default values which can be found [here](https://github.com/blackducksoftware/hub-gradle-plugin/wiki/Default-Values-for-Properties).

### Minimum Required Properties

  These are the minimum set of required properties.

  ```
  hubUrl = "http://localhost:8080"
  hubUsername = "username"
  hubPassword = "password"
  ```

### Using the Plugin Output Directory Property

This directory is the location where the files created by the plugin will be located when the plugin tasks are executed.

#### Files Generated
* BDIO file to be imported into the Hub
* Risk Report files

By default ```outputDirectory``` property will be ```${project.buildDir}/reports/blackduck/```, but you can specify your own ```outputDirectory``` property on a plugin task by adding it to the task configuration.

For example if the ```build.gradle``` file has the ```createHubOutput``` task defined, then you would add the ```outputDirectory``` property to the ```createHubOutput``` task as shown below:
```
createHubOutput {
    outputDirectory = "/any/directory/of/your/choosing"
}
```
## Using 'gradle.properties' Files
For any of the properties in use with the plugin, you could add the values to your gradle.properties file and reference them exactly as you would any other gradle property. If you have a gradle.properties file with the following:
```
...
hubUsername=auser
superSecurePassword=12345
...
```

You would reference it like so:
```
deployHubOutput {
  outputDirectory = "/any/directory/of/your/choosing"
  hubUrl = "http://localhost:8080"
  hubUsername = "${hubUsername}"
  hubPassword = "${superSecurePassword}"
}
```
##  Avoiding Task Configuration Duplication
If you would like define multiple tasks in your build script, then you can configure the properties for the plugin tasks in one section of the build script.  For example if your build script contains the following:
```
createHubOutput {
    hubUrl = 'http://localhost:8080'
    hubUsername = 'username'
    hubPassword = 'password'
}

deployHubOutput {
    hubUrl = 'http://localhost:8080'
    hubUsername = 'username'
    hubPassword = 'password'
}
```
As you can see the properties are duplicated.  This can be error prone and you may want to avoid this.  You can create a closure to contain all of the hub configuration properties.  Then call the configure method on each task as shown below.  
```
def hubconfig = {
    hubUrl = 'http://localhost:8080'
    hubUsername = 'username'
    hubPassword = 'password'
}

createHubOutput {
    configure hubconfig
}

deployHubOutput {
    configure hubconfig
    
}
```

## Tasks
As of version 3.0.0, if you invoke one of the deploy tasks the ```createHubOutput``` task will be invoked for automatically in order to generate a new BDIO file.  This also helps in avoiding duplicate configuration, because a user of the plugin will only need to configure a ```deployHubOutput``` or ```deployHubOutputAndCheckPolicies``` task to invoke the ```createHubOutput``` task as well.

### Finding Available Tasks
You can find all available tasks by running:
```
gradle tasks --all
```
### Only Generating a BDIO File 
You can *just* create the output for the Hub by running:
```
gradle createHubOutput
```
### Generate and Deploy BDIO File to the Hub
You can create and deploy the output to the Hub by running:
```
gradle deployHubOutput
```

You can create, deploy, and check policies by running:
```
gradle deployHubOutputAndCheckPolicies 
```

### Flat Dependency List

As an added bonus, if you would like to see a flat list containing no duplicates of dependencies, you can use the following task:

* createFlatDependencyList 

Note:  This is not getting deployed or used by the Hub

And to just generate the flat list of dependencies:
```
gradle createFlatDependencyList
```

## Getting Dependencies for Specific Configurations

**Please Note:** The ```IncludedConfigurations``` system property may be removed in the future and incorporated as a property that can be set on the Gradle Tasks of this plugin.

There is a Java System Property that the plugin supports to define the Gradle configurations to resolve the dependencies.  In order to define the system property you need the following:

1. A Gradle Wrapper script gradlew file
2. Execute the gradlew file with a -DIncludedConfigurations="comma_separated_values"

### Generating the 'gradlew' File
   
If there isn't a gradlew file in the same location as your build.gradle file then execute the gradle command:

```
gradle wrapper
```

This will create a ```gradlew``` file that can be executed.

### Executing the 'gradlew' Script

Once the ```gradlew``` script exists, use the gradlew script to execute the tasks for the build.  
Add the -D Java property, ```IncludedConfigurations``` to the command line.  An example is shown below. 
```
./gradlew deployHubOutputAndCheckPolicies -DIncludedConfigurations="compile,test,runtime"
```