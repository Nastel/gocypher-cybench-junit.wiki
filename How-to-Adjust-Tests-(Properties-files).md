# Introduction to Properties Files
Within this project, there are two properties files to be aware of. While CyBench Runner and T2B-Comparator are capable of running without their corresponding properties files, they will default to hardcoded values that you may wish (and are **encouraged!**) to change. CyBench Launcher expects a `cybench-launcher.properties` while the T2B-Comparator expects a `comparator.properties`. If you modified your `build.gradle` or `pom.xml` file according to this wiki, you most likely have set your CyBench components to look for these properties files inside ~/config/ (config is a folder at the root of your project). This directory can be altered within your build file, specifically `cfg=` argument found in both Gradle and Maven.

## The T2B-Comparator Properties File
* Name: `comparator.properties`
* Default Location: `~/config/comparator.properties`
* Used by: T2B-Comparator agent
* Configurable values:
  * `reports` = location of CyBench reports generated
  * `method` = the method used for comparing, see below section "Comparator Methods" for options/details
  * `workspace` = Optional value which is the name of your CyBench workspace
  * `token` = Optional value, your GitHub personal access token, used for authentication
* Comparator Methods
  * **NOTE:** All comparisons are done within the same release version
  * Delta = Tests if the newest benchmark performed quicker than the previous benchmark
  * Mean = Tests if the newest benchmark scored better than the average of all previous benchmarks
  * SD = Tests if the newest benchmark exceeds the accepted standard deviation of previous tests (doesn't stray too far from the mean)
  * Moving_Average = Tests if the newest benchmark has lowered the moving average of the previous 5 benchmarks
* Example `comparator.properties` (can also be found [here](https://github.com/K2NIO/gocypher-cybench-junit/blob/fetchBenchmarkTag/cybench-t2b-comparator/config/comparator.properties))
```properties
### Property File for T2B Comparator Tool ###

#token = GitHub personal access token 
###  Token must have READ:USER privileges ###

#reports = location of CyBench reports folder

#workspace = name of CyBench workspace

#method = comparison method
### Options for method {DELTA, MEAN, SD, MOVING_AVERAGE} ###

reports=reports/
workspace=kafka_benchmarks_dan
token={My Personal Access Token}
method=DELTA
```
**NOTE:** T2B-Comparator supports extensive logging, which are recorded into ~/logs/t2b-comparator.log

## The CyBench Launcher Properties
* Name: `cybench-launcher.properties`
* Default Location: `~/config/cybench-launcher.properties`
* Used by: CyBench Runner
* Configurable values:
  * `javaOptions=` Set custom options for your JVM, such as heap size, thread stack size, etc.
  * `javaToUsePath=` Allows the ability to use a specific installation of java besides the system default. **NOTE:** Must fully point to a `java.exe`. Setting it to the /bin/ folder of your java installation will **NOT** work.
  * `benchmarks=` Provide a pre-existing .jar file with JMH benchmarks, not entirely relevant in the scope of this subproject
  * `benchAccessToken=` Once authenticated with GitHub, you'll have the ability to create a private workspace when will have it's own unique Bench and Query token. Provide your **bench** token here to have reports automatically uploaded to your workspace.
