## Overview ##
This plugin provides the ability to generate a [Black Duck I/O](https://github.com/blackducksoftware/bdio) formatted file containing the dependency information gathered from the Gradle project. The file is generated in either the specified folder, or defaults to the root of the project. This plugin also has the ability to upload the [Black Duck I/O](https://github.com/blackducksoftware/bdio) file up to the hub to create a code location in the hub. In order to generate the file and upload the contents to the hub the build.gradle file must have a section for this plugin and execute tasks specific to this plugin.

### Documentation

[Hub Gradle Plugin Documentation v.1.0.0](https://github.com/blackducksoftware/hub-gradle-plugin/blob/master/Hub_MavenGradleSBT_Plugin_v.1.0.0.pdf)

### Task Overview

* **createHubOutput** - Generates the [Black Duck I/O](https://github.com/blackducksoftware/bdio) file
* **deployHubOutput** - Create, then deploy the BDIO file and wait for completion.(v 3.1.0, will wait for BOM to be calculated and then create a report)
* **deployHubOutputAndCheckPolicies**  - Create, then deploy the BDIO file and wait for completion,(v 3.1.0, will create a report) then check the project's policies on the Hub 
    * This task will perform the same work as deployHubOutput, but also check policy violations 
    * If both the deployHubOutput and deployHubOutputAndCheckPolicies tasks are configured in the build, then the BDIO file will be deployed twice to the Hub if the tasks are both invoked by the build  
    * This will duplicate effort and increase the build time.  Having both tasks configured should be a benign operation
    * It is recommended that only **one** of the deploy tasks is configured with your build

## Quick Start Guide
This section will provide a small simple configuration that can be used to get the plugin up and running with the fewest number of steps.

The steps include:

1. Configure the Gradle Build Script
2. Configure the Plugin Gradle Task
3. Run the Plugin Gradle Task

### Steps
1. Configure the Gradle Build Script

   Add the following to the top of your ```build.gradle``` file. See the [releases page]        (https://github.com/blackducksoftware/hub-gradle-plugin/releases) for the latest release number:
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
    deployHubOutputAndCheckPolicies {
        hubUrl = 'http://localhost:8080'
        hubUsername = 'username'
        hubPassword = 'password'
    }
    ```

2. Configure the Plugin Gradle Task
    
    1. Update the plugin version number from x.x.x to the version to be used.
    2. Change the properties in the ```deployHubOutputAndCheckPolicies``` task to match the hub server and credentials to be used.

3. Run the Plugin Gradle Task

    ```
    gradle deployHubOutputAndCheckPolicies
    ```

## Existing 'build.gradle' File Contains a 'buildscript' Section

If your ```build.gradle``` file contains a buildscript section already, then the steps are similar.  This section will describe the changes in this scenario. 

The revised steps include:

1. Ensure the Correct Repositories are Defined
2. Ensure the Plugin is Listed as a Dependency
3. Apply and Configure the Plugin
4. Run the Plugin

### Steps

1. Ensure the Correct Repositories are Defined

    In your ```buildscript``` section of your ```build.gradle``` file make sure the ```repositories``` section is present and includes the following:
    
    ```
    repositories {
        mavenCentral()
        maven { url "http://jcenter.bintray.com" }
    }
    ```

2. Ensure the Plugin is Listed as a Dependency

    In your ```buildscript``` section of the ```build.gradle``` file make sure the ```dependencies``` section is present and includes the following:

    ```
    dependencies {
            classpath group: 'com.blackducksoftware.integration', name: 'hub-gradle-plugin', version: 'x.x.x'
    }
    ```

3. Apply and Configure the Plugin

    Add the following to your ```build.gradle``` file after the ```buildscripts``` section:

    ```
    buildscript {
        .
        .
        .
    }
    apply plugin: 'com.blackducksoftware.hub'
    deployHubOutputAndCheckPolicies {
        hubUrl = 'http://localhost:8080'
        hubUsername = 'username'
        hubPassword = 'password'
    }
    ```
    1. Update the plugin version number from x.x.x to the version to be used.
    2. Change the properties in the ```deployHubOutputAndCheckPolicies``` task to match the hub server and credentials to be used.

4. Run the Plugin

    ```
    gradle deployHubOutputAndCheckPolicies
    ```
    