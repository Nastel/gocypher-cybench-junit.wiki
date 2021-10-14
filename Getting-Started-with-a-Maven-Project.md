# Manually building the agents
The T2B Agent and Comparator should be available on the [Sonatype Snapshot Repository,](https://s01.oss.sonatype.org/content/repositories/snapshots) but in the event you wish to build them yourself, use the included gradle wrapper.

After cloning the repository, while inside either the cybench-t2b-agent or cybench-t2b-comparator directory (depending on which component you're building), run the following command:

`gradlew.bat :publishToMavenLocal`

This command will read from the included build.gradle and install your libraries into your local Maven repository, which gradle projects are able to grab dependencies from.

# Modifying your project's pom.xml
A few things must be added to your project's build instructions. You will need to list certain dependencies, repositories, plugins, and define a few build tasks. Both the T2B-Agent and T2B-Comparator README files have instructions for modifying your build file.

## Example pom file modifications
The T2B-Agent README includes an example pom file with all the necessary adjustments that must be made to your own pom file. It has been included below, with the slight adjustment to also include T2B Comparator dependency. 
```xml
    <project>
        <...>
        <properties>
            <...>
            <!-- ### Java 9+ OPTIONS ### -->
            <t2b.module.prop></t2b.module.prop>
            <...>
        </properties>
        <...>
        <profiles>
            <profile>
                <id>java9-plus</id>
                <activation>
                    <jdk>[9.0,)</jdk>
                </activation>
                <properties>
                    <!-- ### Java 9+ OPTIONS ### -->
                    <t2b.module.prop>--add-exports=java.base/jdk.internal.loader=ALL-UNNAMED
                        --add-opens=java.base/jdk.internal.loader=ALL-UNNAMED
                    </t2b.module.prop>
                </properties>
            </profile>
            <profile>
                <id>test-2-bench</id>
                <!-- @@@ Maven central snapshots repository to get dependency artifacts snapshot releases @@@ -->
                <repositories>
                    <repository>
                        <id>oss.sonatype.org</id>
                        <url>https://s01.oss.sonatype.org/content/repositories/snapshots</url>
                        <releases>
                            <enabled>false</enabled>
                        </releases>
                        <snapshots>
                            <enabled>true</enabled>
                        </snapshots>
                    </repository>
                </repositories>
                <dependencies>
                    <!-- @@@ T2B agent app dependency @@@ -->
                    <dependency>
                        <groupId>com.gocypher.cybench</groupId>
                        <artifactId>cybench-t2b-agent</artifactId>
                        <version>1.0.5-SNAPSHOT</version>
                        <scope>test</scope>
                    </dependency>
                    <!-- @@@ CyBench Launcher runner dependency @@@ -->
                    <dependency>
                        <groupId>com.gocypher.cybench.client</groupId>
                        <artifactId>gocypher-cybench-runner</artifactId>
                        <version>1.2-SNAPSHOT</version>
                        <scope>test</scope>
                    </dependency>
                </dependencies>
                <properties>
                    <!-- ### Java executable to use ### -->
                    <t2b.java.home>${java.home}</t2b.java.home>
                    <t2b.java.exec>"${t2b.java.home}/bin/java"</t2b.java.exec>
                    <!-- ### Java system properties used by benchmarks builder ###-->
                    <!-- @@@ Additional Dir props to customize @@@ -->
                    <!-- -Dt2b.test.dir="${project.build.testOutputDirectory}"-->
                    <!-- -Dt2b.bench.dir="${project.build.directory}"/t2b-->
                    <t2b.sys.props>-Dt2b.build.dir="${project.build.directory}"</t2b.sys.props>
                    <!-- ### Skip running built benchmarks ### -->
                    <t2b.bench.runner.skip>false</t2b.bench.runner.skip>
                    <!-- ### Config for CyBench Launcher runner ### -->
                    <t2b.bench.runner.class>com.gocypher.cybench.launcher.BenchmarkRunner</t2b.bench.runner.class>
                    <t2b.bench.runner.class.args>cfg=config/cybench-launcher.properties</t2b.bench.runner.class.args>
                    <!-- ### Config for JMH runner ### -->
                    <!--<t2b.bench.runner.class>org.openjdk.jmh.Main</t2b.bench.runner.class>-->
                    <!--<t2b.bench.runner.class.args>-f 1 -w 5s -wi 0 -i 1 -r 5s -t 1 -bm Throughput</t2b.bench.runner.class.args>-->
                </properties>
                <build>
                    <plugins>
                        <!-- @@@ Make classpath entries as properties to ease access @@@ -->
                        <plugin>
                            <groupId>org.apache.maven.plugins</groupId>
                            <artifactId>maven-dependency-plugin</artifactId>
                            <version>3.1.2</version>
                            <executions>
                                <execution>
                                    <id>get-classpath-filenames</id>
                                    <goals>
                                        <goal>properties</goal>
                                    </goals>
                                </execution>
                                <execution>
                                    <phase>generate-sources</phase>
                                    <goals>
                                        <goal>build-classpath</goal>
                                    </goals>
                                    <configuration>
                                        <outputProperty>t2b.compile.classpath</outputProperty>
                                        <pathSeparator>${path.separator}</pathSeparator>
                                    </configuration>
                                </execution>
                            </executions>
                        </plugin>
                        <!-- @@@ Load benchmarks run configuration made by t2b @@@ -->
                        <plugin>
                            <groupId>org.codehaus.mojo</groupId>
                            <artifactId>properties-maven-plugin</artifactId>
                            <version>1.0.0</version>
                            <executions>
                                <execution>
                                    <phase>integration-test</phase>
                                    <goals>
                                        <goal>read-project-properties</goal>
                                    </goals>
                                    <configuration>
                                        <files>
                                            <file>.benchRunProps</file>
                                        </files>
                                    </configuration>
                                </execution>
                            </executions>
                        </plugin>
                        <plugin>
                            <groupId>org.codehaus.mojo</groupId>
                            <artifactId>exec-maven-plugin</artifactId>
                            <version>3.0.0</version>
                            <executions>
                                <!-- @@@ Build benchmarks for project/module defined unit tests @@@ -->
                                <execution>
                                    <id>build-benchmarks</id>
                                    <goals>
                                        <goal>exec</goal>
                                    </goals>
                                    <!-- ### Maven phase when to build benchmarks for project/module defined unit tests ### -->
                                    <phase>pre-integration-test</phase>
                                    <configuration>
                                        <executable>${t2b.java.exec}</executable>
                                        <classpathScope>test</classpathScope>
                                        <commandlineArgs>
                                            ${t2b.module.prop}
                                            -javaagent:${com.gocypher.cybench:cybench-t2b-agent:jar}
                                            -cp ${t2b.compile.classpath}
                                            ${t2b.sys.props}
                                            com.gocypher.cybench.Test2Benchmark
                                        </commandlineArgs>
                                    </configuration>
                                </execution>
                                <!-- @@@ Run built benchmarks @@@ -->
                                <execution>
                                    <id>run-benchmarks</id>
                                    <goals>
                                        <goal>exec</goal>
                                    </goals>
                                    <!-- ### Maven phase when to run built benchmarks ### -->
                                    <phase>integration-test</phase>
                                    <configuration>
                                        <skip>${t2b.bench.runner.skip}</skip>
                                        <executable>${t2b.java.exec}</executable>
                                        <classpathScope>test</classpathScope>
                                        <commandlineArgs>
                                            ${t2b.module.prop}
                                            -cp ${t2b.compile.classpath}${path.separator}${T2B_CLASS_PATH}
                                            ${t2b.bench.runner.class}
                                            ${t2b.bench.runner.class.args}
                                        </commandlineArgs>
                                    </configuration>
                                </execution>
                            </executions>
                        </plugin>
                    </plugins>
                </build>
            </profile>
            <...>
        </profiles>
        <...>
    </project>
```

To be able to run the T2B Comparator as well, add this profile to your pom file

```xml
            <profile>
                <id>test-2-bench-compare</id>
                <!-- @@@ Maven central snapshots repository to get dependency artifacts snapshot releases @@@ -->
                <repositories>
                    <repository>
                        <id>oss.sonatype.org</id>
                        <url>https://s01.oss.sonatype.org/content/repositories/snapshots</url>
                        <releases>
                            <enabled>false</enabled>
                        </releases>
                        <snapshots>
                            <enabled>true</enabled>
                        </snapshots>
                    </repository>
                </repositories>
                <dependencies>
                    <!-- @@@ T2B Comparator app dependency @@@ -->
                    <dependency>
                        <groupId>com.gocypher.cybench</groupId>
                        <artifactId>cybench-t2b-comparator</artifactId>
                        <version>1.0.0-SNAPSHOT</version>
                        <scope>test</scope>
                    </dependency>
                </dependencies>
                <properties>
                    <!-- ### Java executable to use ### -->
                    <t2b.java.home>${java.home}</t2b.java.home>
                    <t2b.java.exec>"${t2b.java.home}/bin/java"</t2b.java.exec>
                    <t2b.comparator.class>com.gocypher.cybench.CompareBenchmarks</t2b.comparator.class>
                    <t2b.comparator.class.args>cfg=config/comparator.properties</t2b.comparator.class.args>
                </properties>
                <build>
                    <plugins>
                        <!-- @@@ Make classpath entries as properties to ease access @@@ -->
                        <plugin>
                            <groupId>org.apache.maven.plugins</groupId>
                            <artifactId>maven-dependency-plugin</artifactId>
                            <version>3.1.2</version>
                            <executions>
                                <execution>
                                    <id>get-classpath-filenames</id>
                                    <goals>
                                        <goal>properties</goal>
                                    </goals>
                                </execution>
                                <execution>
                                    <phase>generate-sources</phase>
                                    <goals>
                                        <goal>build-classpath</goal>
                                    </goals>
                                    <configuration>
                                        <outputProperty>t2b.compile.classpath</outputProperty>
                                        <pathSeparator>${path.separator}</pathSeparator>
                                    </configuration>
                                </execution>
                            </executions>
                        </plugin>
                        <plugin>
                            <groupId>org.codehaus.mojo</groupId>
                            <artifactId>exec-maven-plugin</artifactId>
                            <version>3.0.0</version>
                                <!-- @@@ Compare benchmarks @@@ -->
                                <execution>
                                    <id>compare-benchmarks</id>
                                    <goals>
                                        <goal>exec</goal>
                                    </goals>
                                    <!-- ### Maven phase when to compare benchmarks ### -->
                                    <phase>integration-test</phase>
                                    <configuration>
                                        <executable>${t2b.java.exec}</executable>
                                        <classpathScope>test</classpathScope>
                                        <commandlineArgs>
                                            -cp ${t2b.compile.classpath} ${t2b.comparator.class} ${t2b.comparator.class.args}
                                        </commandlineArgs>
                                    </configuration>
                                </execution>
                            </executions>
                        </plugin>
                    </plugins>
                </build>
            </profile>
```
# Running your Maven Project
* To run your project with T2B capabilities enabled, see example below:
   * `mvn clean validate -f pom.xml -P test-2-bench `
   * Note the 'test-2-bench', this is the profile ID. In the above example, to run T2B-Comparator, you'd use id `test-2-bench-compare' 
* The T2B-Agent README includes some information on the Maven lifecycle and goals. It has been copied below. Additional information on the Maven lifecycle can be found [here](https://maven.apache.org/guides/introduction/introduction-to-the-lifecycle.html)
  * `clean` - this goal is optional, but in most cases we want to have clean build
  * `validate` - this goal is used to cover full build process lifecycle, since our default benchmark build and run
    phases are bound to `pre-integration-test` and `integration-test`. But you may change accordingly to adopt your
    project build lifecycle, but **note** those phases must go after `test-compile` phase, since we are dealing with
    the product of this phase.
  * `-f pom.xml` - you can replace it with any path and file name to match your environment
# Notes
* CyBench runner can take in properties from an external file `cybench-launcher.properties`. Note the line `<t2b.bench.runner.class.args>cfg=config/cybench-launcher.properties</t2b.bench.runner.class.args>`, this means properties file will be read from ~/config/cybench-launcher.properties. Feel free to adjust this as needed.
* In most cases, the given build/user paths will work, but for special projects/cases, these paths can be manually defined within the `<properties>` section of your pom file

