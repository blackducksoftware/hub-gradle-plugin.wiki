# This Page is a work in progress

## Applying Plugin to 'build.gradle' File
Please see the [Quick Start Guide](https://github.com/blackducksoftware/hub-gradle-plugin/wiki#quick-start-guide) 

## Configuring Tasks
This section will go over how to configure the plugin 
### Property Overview
(to be completed)

#### Hub Connection Properties

  ```
  hubUrl = "http://localhost:8080"
  hubUsername = "sysadmin"
  hubPassword = "blackduck"
  hubTimeout = "120"
  ```

#### Proxy Properties

   ```
   hubProxyHost = ""
   hubProxyPort = ""
   hubNoProxyHosts = ""
   hubProxyUsername = ""
   hubProxyPassword = ""
   ```
#### Risk Report Generation Properties
(v 3.1.0) can toggle the creation of the report, true by default

  ```
  createHubReport = false
  hubScanStartedTimeout = 5 * 60 * 1000
  hubScanFinishedTimeout = 5 * 60 * 1000
  ```

#### Check Policy Properties
  ```
  hubScanStartedTimeout = 5 * 60 * 1000
  hubScanFinishedTimeout = 5 * 60 * 1000
  ```

#### Plugin Output Directory

This directory is the location where the files created by the plugin will be located when the plugin tasks are executed.

##### Files Generated
* BDIO file to be imported into the Hub
* Risk Report files

By default ```outputDirectory``` property will be ```${project.buildDir}/reports/blackduck/```, but you can specify your own ```outputDirectory``` property on a plugin task by adding it to the task configuration.

For example if the ```build.gradle``` file has the ```createHubOutput``` task defined, then you would add the ```outputDirectory``` property to the ```createHubOutput``` task as shown below:
```
createHubOutput {
    outputDirectory = "/any/directory/of/your/choosing"
}
```

You can specify your Hub configuration (if you created the output in /any/directory/of/your/choosing) as follows:
```
  outputDirectory = "/any/directory/of/your/choosing"
  hubUrl = "http://localhost:8080"
  hubUsername = "sysadmin"
  hubPassword = "blackduck"
  hubTimeout = "120"
  hubProxyHost = ""
  hubProxyPort = ""
  hubNoProxyHosts = ""
  hubProxyUsername = ""
  hubProxyPassword = ""
  // Used for deployHubOutputAndCheckPolicies  
  hubScanStartedTimeout = 5 * 60 * 1000
  hubScanFinishedTimeout = 5 * 60 * 1000
```
(v 3.1.0) can toggle the creation of the report, true by default

  createHubReport = false

For any of these properties, you could, of course, also add the values to your gradle.properties file and reference them exactly as you would any other gradle property. If you have a gradle.properties file with the following:
```
...
hubUsername=sysadmin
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
	hubTimeout = "120"
	hubProxyHost = ""
	hubProxyPort = ""
	hubNoProxyHosts = ""
	hubProxyUsername = ""
	hubProxyPassword = ""
}
```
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
Please see the gradle documentation for configuring and using gradle.  

Also note that as of version 3.0.0 if you invoke one of the deploy tasks the createHubOutput task will be invoked for automatically in order to generate a new BDIO file.  This also helps in avoiding duplicate configuration, because a user of the plugin will only need to configure a deployHubOutput or deployHubOutputAndCheckPolicies task to invoke the createHubOutput task as well.

You can find all available tasks by running:
```
gradle tasks --all
```

You can *just* create the output for the Hub by running:
```
gradle createHubOutput
```

You can create and deploy the output to the Hub by running:
```
gradle deployHubOutput
```

You can create and deploy and check policies by running:
```
gradle deployHubOutputAndCheckPolicies 
```

### Flat dependency list

As an added bonus, if you would like to see a flat deduplicated list of dependencies you can use the following task:

* createFlatDependencyList 

Note:  This is not getting deployed or used by the Hub

And to just generate the flat list of dependencies:
```
gradle createFlatDependencyList
```