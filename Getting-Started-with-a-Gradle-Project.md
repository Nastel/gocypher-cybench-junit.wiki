# Manually building the agents
The T2B Agent and Comparator should be available on the [Sonatype Snapshot Repository,](https://s01.oss.sonatype.org/content/repositories/snapshots) but in the event you wish to build them yourself, use the included gradle wrapper. You will also need to build the CyBench Runner library, which is a subproject of the [CyBench Launcher](https://github.com/K2NIO/gocypher-cybench-java) (**NOTE:** CyBench Launcher is a Maven project, and must be built with Maven `mvn clean install`)

After cloning the repository, while inside either the cybench-t2b-agent or cybench-t2b-comparator directory (depending on which component you're building), run the following command:

`gradlew.bat :publishToMavenLocal`

This command will read from the included build.gradle and install your libraries into your local Maven repository, which gradle projects are able to grab dependencies from.

# Modifying your build.gradle
Your gradle build file must include some additional repositories, configurations, dependencies, and tasks. The Sonatype snapshot and Maven Central repository are added for additional necessary CyBench libraries. If you're using your libraries you built yourself, you must also add the `mavenLocal()` repository. Three configurations are added, `t2b`, `cybench`, and `t2bComparator`. You could change these configuration names if desired, but must remain consistent throughout the build file.

 **NOTE:** Configuration names written in groovy do not support the `-` character, e.g. `t2bCompare` is valid, while `t2b-Compare` will throw errors during build.

Dependencies are called depending on configuration. In our example, `t2b` will request the T2B-Agent library, `cybench` configuration will use the CyBench Runner library, and `t2bComparator` will use the T2B-Comparator library.

Three tasks are defined, `buildBenchmarksFromUnitTests` will transform your JUnit Test classes into CyBench-readable, JMH-enabled classes. Note the `main = 'com.gocypher.cybench.Test2Benchmark'` within this task, that is the main class executed. The second task is `runBenchmarksFromUnitTestsCybench` which will scan for these newly created JMH classes, which CyBench runner then executes. Note in the task definition the 'dependsOn' flag, this means the `buildBenchmarksFromUnitTests` task will be executed anytime the `runBenchmarksFromUnitTestsCybench` task is ran. This task uses the CyBench Runner as its main class. The final task is for the Comparator. This task uses its own main class `CompareBenchmarks`

## Example build.gradle
* Groovy
```groovy

      repositories {
          mavenLocal()
          mavenCentral()
          maven { url 'https://s01.oss.sonatype.org/content/repositories/snapshots' }
      }
      // ...
      configurations {
          t2b
          cybench
          t2bComparator
      }
      // ...
      dependencies {
          // ...
          t2b 'com.gocypher.cybench:cybench-t2b-agent:1.0.5-SNAPSHOT'
          cybench 'com.gocypher.cybench.client:gocypher-cybench-runner:1.2-SNAPSHOT'
          t2bComparator 'com.gocypher.cybench:cybench-t2b-comparator:1.0.0-SNAPSHOT'
      }
      task buildBenchmarksFromUnitTests(type: JavaExec, dependsOn: testClasses) {
          group = 'CyBench-T2B'
          description = 'Run Test2Benchmark (T2B) benchmarks generator agent'
          classpath = files(
                  project.sourceSets.main.runtimeClasspath,
                  project.sourceSets.test.runtimeClasspath,
                  configurations.t2b
          )
          if (JavaVersion.current().isJava9Compatible()) {
              jvmArgs = [
                      "-javaagent:\"${configurations.t2b.iterator().next()}\"",
                      '--add-exports=java.base/jdk.internal.loader=ALL-UNNAMED',
                      '--add-opens=java.base/jdk.internal.loader=ALL-UNNAMED'
              ]
          } else {
              jvmArgs = [
                      "-javaagent:\"${configurations.t2b.iterator().next()}\""
              ]
          }
          systemProperties = [
                  't2b.build.dir': "$buildDir"
          ]
          main = 'com.gocypher.cybench.Test2Benchmark'
      }

      task runBenchmarksFromUnitTestsCybench(type: JavaExec, dependsOn: buildBenchmarksFromUnitTests) {
          def benchRunProps = new Properties()
          def pFile = file(".benchRunProps")
          if (pFile.exists()) {
              pFile.withInputStream { benchRunProps.load(it) }
          }

          def t2bClassPath = benchRunProps.getProperty('T2B_CLASS_PATH')
          if (t2bClassPath != null) {
              t2bClassPath = t2bClassPath.replaceAll("\"", "")
          }

          group = 'CyBench-T2B'
          description = 'Run T2B generated JMH benchmarks over Cybench Launcher runner'
          classpath = files(
                  project.sourceSets.main.runtimeClasspath,
                  project.sourceSets.test.runtimeClasspath,
                  [t2bClassPath],
                  configurations.cybench
          )
          if (JavaVersion.current().isJava9Compatible()) {
              jvmArgs = [
                      '--add-exports=java.base/jdk.internal.loader=ALL-UNNAMED',
                      '--add-opens=java.base/jdk.internal.loader=ALL-UNNAMED'
              ]
          }

          //    ### Config for CyBench Launcher runner ###
          main = 'com.gocypher.cybench.launcher.BenchmarkRunner'
          args = [
                  'cfg=config/cybench-launcher.properties'
          ]

          //    ### Config for JMH runner ###
          //    main = 'org.openjdk.jmh.Main'
          //    args = [
          //            '-f', '1', '-w', '5s', '-wi', '0', '-i', '1', '-r', '5s', '-t', '1', '-bm', 'Throughput'
          //    ]
      }
      // ...
      task compareBenchmarks(type: JavaExec) {
          group = 'CyBench-T2B'
          description = 'Compare Benchmarks'
          classpath = files(
                  project.sourceSets.main.runtimeClasspath,
                  project.sourceSets.test.runtimeClasspath,
                  configurations.t2bComparator
          )
          main = 'com.gocypher.cybench.CompareBenchmarks'
          args = [
            'cfg=config/comparator.properties'
          ]
      }
```
* Kotlin
  * No major differences between groovy, except for syntax.
```kotlin
import java.util.Properties;
// ...
repositories {
  mavenLocal();
  mavenCentral();
  maven {
    setUrl("https://s01.oss.sonatype.org/content/repositories/snapshots")
  }
}
// ...
val t2b by configurations.creating {
  isCanBeResolved = true
  isCanBeConsumed = false
}
val cybench by configurations.creating {
  isCanBeResolved = true
  isCanBeConsumed = false
}
val t2bComparator by configurations.creating {
  isCanBeResolved = true
  isCanBeConsumed = false
}

// ...
dependencies {
  // ...
  t2b ("com.gocypher.cybench:cybench-t2b-agent:1.0.5-SNAPSHOT")
  cybench ("com.gocypher.cybench.client:gocypher-cybench-runner:1.2-SNAPSHOT")
  t2bComparator ("com.gocypher.cybench:cybench-t2b-comparator:1.0.0-SNAPSHOT")
}
// ...
val launcher = javaToolchains.launcherFor {
  languageVersion.set(JavaLanguageVersion.of(11))
}

tasks {
  val buildBenchmarksFromUnitTests by registering(JavaExec::class) {
    group = "cybench-t2b"
    description = "Run Test2Benchmark (T2B) benchmarks generator agent"
    dependsOn(testClasses)
    javaLauncher.set(launcher)

    if (JavaVersion.current().isJava9Compatible) {
      jvmArgs("-javaagent:\"${configurations.getByName("t2b").iterator().next()}\"")
      jvmArgs("--add-exports=java.base/jdk.internal.loader=ALL-UNNAMED")
      jvmArgs("--add-opens=java.base/jdk.internal.loader=ALL-UNNAMED")
    } else {
      jvmArgs("-javaagent:\"${configurations.getByName("t2b").iterator().next()}\"");
    }

    systemProperty("t2b.build.dir", "$buildDir")

    classpath(
      sourceSets["main"].runtimeClasspath,
      sourceSets["test"].runtimeClasspath,
      configurations.getByName("t2b")
    )

    mainClass.set("com.gocypher.cybench.Test2Benchmark")
  }

  val runBenchmarksFromUnitTestsCybench by registering(JavaExec::class) {
    group = "cybench-t2b"
    description = "Run T2B generated JMH benchmarks over Cybench Launcher runner"
    dependsOn(buildBenchmarksFromUnitTests)
    javaLauncher.set(launcher)

    if (JavaVersion.current().isJava9Compatible) {
      jvmArgs("--add-exports=java.base/jdk.internal.loader=ALL-UNNAMED")
      jvmArgs("--add-opens=java.base/jdk.internal.loader=ALL-UNNAMED")
    }

    classpath(
      sourceSets["main"].runtimeClasspath,
      sourceSets["test"].runtimeClasspath,
      configurations.getByName("cybench")
    )

    val benchRunProps = Properties();
    val pFile = file(".benchRunProps")
    if (pFile.exists()) {
      val fis = pFile.inputStream();
      benchRunProps.load(fis);
      fis.close();
    }

    var t2bClassPath = benchRunProps.getProperty("T2B_CLASS_PATH")
    if (t2bClassPath != null) {
      t2bClassPath = t2bClassPath.replace("\"", "")

      classpath(
        t2bClassPath.split("${File.pathSeparator}")
      )
    }

    //    ### Config for CyBench Launcher runner ###
    mainClass.set("com.gocypher.cybench.launcher.BenchmarkRunner")
    args ("cfg=config/cybench-launcher.properties")

    //    ### Config for JMH runner ###
    //    mainClass.set("org.openjdk.jmh.Main")
    //    args ("-f", "1", "-w", "5s", "-wi", "0", "-i", "1", "-r", "5s", "-t", "1", "-bm", "Throughput")
  }
   val compareBenchmarks by registering(JavaExec::class) {
    group = "cybench-t2b"
    description = "Compare Benchmarks"
    javaLauncher.set(launcher)

    classpath(
     sourceSets["main"].runtimeClasspath,
     sourceSets["test"].runtimeClasspath,
     configurations.getByName("t2bComparator")
    )
          
    mainClass.set("com.gocypher.cybench.CompareBenchmarks")
    args ("cfg=config/comparator.properties")
   }
}
```

# Running your gradle project
We suggest using the bundled gradle wrapper for best possible compatibility. To build benchmarks from your project's JUnit tests, run this command:
```cmd
gradlew.bat :buildBenchmarksFromUnitTests
```
To run the generated benchmarks, run this command: (**NOTE:** the task `buildBenchmarksFromUnitTests` will automatically be ran)
```cmd
gradlew.bat :runBenchmarksFromUnitTestsCybench
```
To compare scores from your previous benchmarks, run this command:
```cmd
gradlew.bat :compareBenchmarks
```