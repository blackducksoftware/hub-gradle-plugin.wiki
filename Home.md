## Overview ##
This plugin provides ability to generate a [Black Duck I/O](https://github.com/blackducksoftware/bdio) formatted file containing the dependency information gathered from the Gradle project. The file is generated in either the specified folder, or defaults to the root of the project. This plugin also has the ability to upload the [Black Duck I/O](https://github.com/blackducksoftware/bdio) file up to the hub to create a code location in the hub. In order to generate the file and upload the contents to the hub the build.gradle file must have a section for this plugin and execute tasks specific to this plugin.

Tasks:

* createHubOutput - generates the [Black Duck I/O](https://github.com/blackducksoftware/bdio) file
* deployHubOutput - Create, then deploy the bdio file and wait for completion.(v 3.1.0, will wait for BOM to be calculated and then create a report)
* deployHubOutputAndCheckPolicies  - Create, then deploy the bdio file and wait for completion,(v 3.1.0, will create a report) then check the project's policies on the Hub. 
    * This task will perform the same work as deployHubOutput, but also check policy violations. 
    * If both the deployHubOutput and deployHubOutputAndCheckPolicies tasks are configured in the build, then the bdio file will be deployed twice to the Hub.  
    * This will duplicate effort and increase the build time.  Having both tasks configured should be a benign operation.  
    * It is recommended that only **one** of the deploy tasks is configured with your build.

## Configuration
Add the following repository:
```
repositories {
  mavenCentral()
}
```

Add the following to the top of your build.gradle file. See the [releases page](https://github.com/blackducksoftware/hub-gradle-plugin/releases) for the latest release number:
```
buildscript {
    repositories {
        mavenCentral()
        maven { url "http://jcenter.bintray.com" }
    }
    dependencies {
        classpath group: 'com.blackducksoftware.integration', name: 'hub-gradle-plugin', version: 'x.x.x'
    }
}
apply plugin: 'com.blackducksoftware.hub'
```

The default outputDirectory will be ${project.buildDir}/reports/blackduck/, but you can specify your own outputDirectory with the following:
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