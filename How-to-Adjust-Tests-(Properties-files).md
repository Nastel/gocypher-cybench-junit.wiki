# Introduction to Properties Files
Within this project, there are three properties files to be aware of. While CyBench Runner and T2B-Comparator are capable of running without their corresponding properties files, they will default to hardcoded values that you may wish (and are **encouraged!**) to change. CyBench Launcher expects a `cybench-launcher.properties`. The T2B-Agent (specifically its Transformer) expect a `metadata.properties`, while the T2B-Comparator expects a `comparator.properties`. If you modified your `build.gradle` or `pom.xml` file according to this wiki, you most likely have set your CyBench components to look for these properties files inside ~/config/ (config is a folder at the root of your project). This directory can be altered within your build file, specifically `cfg=` argument found in both Gradle and Maven.

## The T2B-Comparator Properties File
* Name: `comparator.yaml`
* Format: `.yaml`
* Default Location: `~/config/comparator.yaml`
* Used by: T2B-Comparator agent
* Configurable values:
  * `reports:` Location of CyBench reports to be compared
  * `workspace:` Optional value which is the name of your CyBench workspace
  * `token:` Optional value, your GitHub personal access token, used for authentication
  * `compare.method:` The method used for comparing, see below section "Comparator Methods" for options/details
  * `compare.scope:` Change comparing scope to be either within project versions, or between project version
    * Valid options are `within` or `between`
  * `compare.percentage:` Threshold the comparator will allow before failing the test
    * Example: setting `compare.percentage=5` will mean the new score shall be within 5% in order to pass the test
  * `compare.version:` Manually set which version of your tests you'd like to compare (for use with `compare.scope: between`)
* Comparator Methods
  * **NOTE:** All comparisons are done within the same release version
  * `Delta` = Tests if the newest benchmark performed quicker than the previous benchmark
  * `Mean` = Tests if the newest benchmark scored better than the average of all previous benchmarks
  * `SD` = Tests if the newest benchmark exceeds the accepted standard deviation of previous tests (doesn't stray too far from the mean)
  * `Moving_Average` = Tests if the newest benchmark has lowered the moving average of the previous 5 benchmarks
* Example `comparator.yaml` (can also be found [here](https://github.com/K2NIO/gocypher-cybench-junit/blob/fetchBenchmarkTag/cybench-t2b-comparator/config/comparator.yaml))
```yaml
### Property File for T2B Comparator Tool ###

#token = GitHub personal access token 
###  Token must have READ:USER privileges ###

#reports = location of CyBench reports folder

#workspace = name of CyBench workspace

#compare.method = comparison method
### Options for method comparisons {delta, mean, SD, moving_average} ###

#compare.scope = comparison scope (within or between project versions)
### Options for version comparisons {within, between} ###

### {between} will compare the newest version to the previous version ###
### add {compare.version} to specify which version to compare to, otherwise comparison scope will default to {within} ###

#compare.percentage = percentage score should be within in order to pass 
### ex. 5% means the new score should be within 5% of the previous threshold

reports: "reports/"
workspace: "Middleware Benchmarks"
token: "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"
compare.method: "MeAn"
compare.percentage: 6
compare.scope: "WITHIN"

#compare.scope: "BETWEEN"
#compare.version: "1.0.0"
```
**NOTE:** T2B-Comparator supports extensive logging, which are recorded into ~/logs/t2b-comparator.log

## The CyBench Launcher Properties File
* Name: `cybench-launcher.properties`
* Default Location: `~/config/cybench-launcher.properties`
* Used by: CyBench Runner
* Configurable values:
  * `javaOptions=` Set custom options for your JVM, such as heap size, thread stack size, etc.
  * `javaToUsePath=` Allows the ability to use a specific installation of java besides the system default. 
    * **NOTE:** Must fully point to a `java.exe`. Setting it to the /bin/ folder of your java installation will **NOT** work.
  * `benchmarks=` Provide a pre-existing .jar file with JMH benchmarks, not entirely relevant in the scope of this subproject
  * `benchAccessToken=` Once authenticated with GitHub, you'll have the ability to create a private workspace when will have it's own unique Bench and Query token. Provide your **bench** token here to have reports automatically uploaded to your workspace.
  * `emailAddress=` Use your GitHub e-mail here to earn Wubits and medals for your benchmark uploads. Wubits home can be found [here.](https://app.cybench.io/wubits/)
  * `sendReport=` Set to `true` or `false` depending on if you wish to upload your benchmark report to the CyBench website.
    * **NOTE:** Benchmark reports are always stored locally, and can always be uploaded to the CyBench website manually at a later time.
  * `reportUploadStatus=` Set to `public` or `private` depending on the type of workspace you'd like your report to be uploaded to.
  * `reportName=` Set a custom name for your Benchmark report.
  * `benchmarkClasses=` Specify certain benchmarks to be ran, must use fully qualified benchmark class name.
The next set of configurations deal with JMH benchmark execution, which CyBench uses
  * `numberOfBenchmarkForks=` Setting this will change the amount of seperate, full executions of a benchmark, which still returns one unique score
  * `measurementIterations=` The amount of iterations that the specific benchmark should be executed, returns one primary score
  * `measurementSeconds=` Allotted time for each measurement iteration
  * `warmUpIterations=` Amount of warm up iterations. Warm ups are the same as standard benchmark iterations, but their score isn't recorded. Warm ups are recommended as they'll "warm up" the JVM and provide more accurate scores, especially if you aren't testing many iterations (`measurementIterations`)
  * `warmUpSeconds=` Alotted time for each warm up iteration
  * `runThreadCount=` Amount of threads given for benchmark test execution
  * `benchmarkModes=` Set mode for the benchmarks, e.g. `Throughput`, `SingleShotTime`
     * **NOTE:** You have the ability to set multiple modes: `benchmarkModes=Throughput,SingleShotTime`
  * `jmhArguments=` Set custom JMH Runner command line arguments. More information on these available [here.](https://github.com/guozheng/jmh-tutorial/blob/master/README.md#jmh-command-line-options)
  * `user.propertyname=` You also have the ability to add custom properties to your report, `user.` must be used as a prefix.
     * Example: `user.currentDate = 15-10-21`
  * `benchmarkMetadata=` Allows the ability to set specific metadata which is reflected on the CyBench website.
     * Example: `benchmarkMetadata=com.gocypher.cybench.launcher.CollectionsBenchmarks=category:Collections;`
  * Template for this properties file can be found [here.](https://github.com/K2NIO/gocypher-cybench-java/blob/master/gocypher-cybench-client/gocypher-cybench-runner/src/main/resources/cybench-launcher.properties) It has also been copied below.
```properties
### All the property fields that starts with name javaOptions will be used while benchmarking as JVM properties ###
### e.g. -Xmx4096m -Xms4096m -server -XX:NewSize=512M
javaOptions=

### Provide full path to java.exe to be used e.g. D:/jdk180_162/bin/java.exe ###
javaToUsePath=

### Provide jar's with JMH benchmarks which shall be executed with CyBench
benchmarks=

###  For registered users only:
# provide the bench token from your user window for the results to be visible separately in your private repository
benchAccessToken=
# provide the email address if you want the reports to be identified as sent by you and get achievement points
emailAddress=

### Benchmarks activity configuration properties ###
###  Choose if the report generated will be automatically uploaded
sendReport=true
###  Define public or private property for the uploaded report visibility
reportUploadStatus=public
###  Choose the uploaded report name ( Can be left empty if not required ).
reportName=
###  Uncomment to execute only the selected benchmarks.
###  Specify benchmarks by including fully qualified benchmark class names which are comma separated.
###  Change this only if you know what you are doing !!!
#benchmarkClasses=<fully qualified benchmark implementation class names, comma separated if multiple ones i.e. NumberBenchmarks>


### Benchmarking execution configuration properties ###
###  Change this only if you know what you are doing !!!
###  Number of separate full executions of a benchmark (warm up+measurement), this is returned still as one primary score item
numberOfBenchmarkForks=1
###  Number of measurements per benchmark operation, this is returned still as one primary score item
measurementIterations=5
###  Number of seconds dedicated for each measurement iteration
measurementSeconds=5
###  Number of iterations executed for warm up
warmUpIterations=1
###  Number of seconds dedicated for each warm up iteration
warmUpSeconds=5
###  Number of threads for benchmark test execution
runThreadCount=1
###  Benchmark modes to run
#benchmarkModes=Throughput,SingleShotTime
### JMH Runner command line arguments. See https://github.com/guozheng/jmh-tutorial/blob/master/README.md#jmh-command-line-options
jmhArguments=

### You can add your own properties by describing the property to start with user.<prop-name>, these will not be added to system properties, just to the report###
#user.propname1=
#user.propname2=

### Metadata for the categories of benchmark tests
#benchmarkMetadata=com.gocypher.cybench.launcher.CollectionsBenchmarks=category:Collections;
```
## The Metadata Properties File
 * Name: `metadata.properties`
 * Default Location: `~/config/metadata.properties`
 * Used by: T2B-Transform / BenchmarkMetadata
 * This properties file is used to add vital benchmark metadata to your report, such as context, API, Library, version, etc. This metadata is directly reflected on the [CyBench Website](app.cybench.io/cybench). Setting metadata up correctly is crucial to getting the most out of the CyBench website, as it helps organize reports and make comparisons between tests/libraries/versions etc. Recommended reading for CyBench @annotations and metadata can be found in the main [Cybench Wiki](https://github.com/K2NIO/gocypher-cybench-java/wiki), specifically the [Getting started with CyBench annotations page](https://github.com/K2NIO/gocypher-cybench-java/wiki/Getting-started-with-CyBench-annotations).
 * A well documented template of metadata.properties can be found [here.](https://github.com/K2NIO/gocypher-cybench-junit/blob/main/cybench-t2b-agent/config/metadata.properties) It has also been copied below.
```properties
############################################################
# This metadata configuration file path can be passed to T2B agent over system property 't2b.metadata.cfg.path', e.g.:
# '-Dt2b.metadata.cfg.path=config/metadata.properties'.
#
# Metadata scopes (property name prefix):
#       "class." - for class metadata
#       "method." (or omitted) - for method metadata
# Static value definition: key=value
# Variable value definition:
#       key=${variable}                                - to define single variable
#       key=${variable1}:${variable2}:{defaultValue}   - to define multiple variables. variables resolution stops on
#                                                        first resolved variable value, or defined default value
#                                                        (optional, note - it has no $ symbol before {)
# Default unresolved variable value is "-".
# Metadata value can combine both static and variable content like: Method ${method.name} benchmark
############################################################
# JVM ENVIRONMENT scope variables
############################################################
# "sys#<propName>"   - JVM system property value
# "env#<varName>"    - OS environment variable value
# "vm#<varName>"     - JVM calculated variable value
#     "time.millis"   - current time in milliseconds (timestamp)
#     "time.nanos"    - current time in nanoseconds
#     "uuid"          - random UUID
#     "random"        - random integer number ranging 0-10000
############################################################
# PACKAGE scope variables
############################################################
# "package.name"           - package name
# "package.version"        - package implementation version
# "package.title"          - package implementation title
# "package.vendor"         - package implementation vendor
# "package.spec.version"   - package specification version
# "package.spec.title"     - package specification title
# "package.spec.vendor"    - package specification vendor
############################################################
# CLASS scope variables
############################################################
# "class.name"             - class name
# "class.qualified.name"   - class qualified name
# "class.package"          - class package name
# "class.super"            - class superclass qualified name
############################################################
# METHOD scope variables
############################################################
# "method.name"             - method name
# "method.signature"        - method signature
# "method.class"            - method declaring class qualified name
# "method.return.type"      - method return type
# "method.qualified.name"   - method qualified name
# "method.parameters"       - method parameters list
############################################################

# Method metadata
method.api=${package.name}
method.libVersion=${package.version}:${sys#t2b.project.version}
#method.libSymbolicName=libSymbolicName
#method.libDescription=libDescription
#method.libVendor=libVendor
#method.libUrl=libUrl
#method.title=title
method.name=${method.name}
method.signature=${method.signature}

# Class metadata
#class.domain=class domain
#class.context=class context
#class.actionName=class actionName
#class.version=class version
#class.description=class description
#class.isLibraryBenchmark=false
```