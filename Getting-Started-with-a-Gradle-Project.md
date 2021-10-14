# Manually building the agents
The T2B Agent and Comparator should be available on the [Sonatype Snapshot Repository,](https://s01.oss.sonatype.org/content/repositories/snapshots) but in the event you wish to build them yourself, use the included gradle wrapper.

After cloning the repository, while inside either the cybench-t2b-agent or cybench-t2b-comparator directory (depending on which component you're building), run the following command:

`gradlew.bat :publishToMavenLocal`

This command will read from the included build.gradle and install your libraries into your local Maven repository, which gradle projects are able to grab dependencies from.