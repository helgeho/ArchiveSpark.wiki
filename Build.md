To build the ArchiveSpark JAR files from source you need to have Scala 2.11 as well as SBT installed.
Then simply run the following build commands in the ArchiveSpark folder:

1. `sbt assemblyPackageDependency`
2. `sbt assembly`

These commands will create two JAR files under `target/scala-2.11`, one for ArchiveSpark and one for the required dependencies.
Please include these files in your project to use ArchiveSpark or add them to your JVM classpath.
