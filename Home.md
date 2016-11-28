## Overview ##
This plugin provides ability to generate a [Black Duck I/O](https://github.com/blackducksoftware/bdio) formatted file containing the dependency information gathered from the Gradle project. The file is generated in either the specified folder, or defaults to the root of the project. This plugin also has the ability to upload the [Black Duck I/O](https://github.com/blackducksoftware/bdio) file up to the hub to create a code location in the hub. In order to generate the file and upload the contents to the hub the build.gradle file must have a section for this plugin and execute tasks specific to this plugin.

Tasks:

* createHubOutput - generates the [Black Duck I/O](https://github.com/blackducksoftware/bdio) file
* deployHubOutput - uploads the file to the hub server (v 3.1.0, will wait for BOM to be calculated and then create a report)
* deployHubOutputAndCheckPolicies  - Create, then deploy the bdio file and wait for completion,(v 3.1.0, will create a report) then check the project's policies on the Hub.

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