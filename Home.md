# Welcome to the CyBench JUnit Wiki!
This wiki will address how to integrate CyBench benchmarks and scores into your pre-existing JUnit tests, automatically!

Instructions and advice provided in this wiki will exclusively pertain to the T2B (Test-2-Benchmark) agent, transformer, and comparator. 

For more general information on CyBench and its components, please visit the [CyBench Wiki.](https://github.com/K2NIO/gocypher-cybench-java/wiki) All the components, test benchmarks, IDE plugins, etc. can be found there. This wiki will specifically focus on the JUnit plugin.

# Introduction
The CyBench JUnit plugin is driven by the T2B agent. The T2B agent, along with the [CyBench Runner](https://github.com/K2NIO/gocypher-cybench-java/tree/master/gocypher-cybench-client) combine to automatically transform/annotate your JUnit tests into JMH benchmarks which then get executed. These benchmarks are then scored and a report is generated in an easily readable and consumable `.json` format. These reports are stored locally and have the option to be uploaded (publicly or privately) to the [CyBench Website.](app.cybench.io/cybench) The T2B Comparator helps you monitor your scores from previous tests/builds. The T2B Comparator also supports passing/failing test builds depending on a variety of options you choose. Some of these options include: overall score delta not within a given range, score's standard deviation straying from the mean, as well as X-Day moving average. The standard CyBench properties can also be configured and fine-tuned to your preference.

## Pre-requisites
* GitHub account
  * The [CyBench website](https://app.cybench.io/cybench/) uses GitHub for authentication, and allows you to save private reports to the CyBench database. You're also granted a private workspace where your reports will be uploaded to, with the option of making reports public. Essentially, your GitHub account also becomes your CyBench account. 
  * **NOTE:** Users have the ability to upload reports without signing in, but these reports will only post to the public workspace. It is highly recommended to sign in with GitHub to access your (or a colleague's) workspace.
* A Maven/Gradle project with already existing JUnit tests
  * Maven: pom.xml modification
  * Gradle: build.gradle modification
  * Test frameworks supported:
     * JUnit4
     * JUnit5
     * TestNG

Once you have some JUnit tests ready to be benchmarked and scored, head over to the Getting Started page for your desired build tool.

## Test-2-Benchmark Workflow Diagram
![Workflow diagram of the T2B project](https://i.ibb.co/jLw5xD8/t2b-Diagram-rev.png)