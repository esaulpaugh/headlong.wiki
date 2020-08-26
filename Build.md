### Build

Now available in maven central.

Or...

Clone the project and install to your local maven repository using `gradle publishToMavenLocal` or `mvn install`. Then you can use one of these:

```groovy
implementation 'com.esaulpaugh:headlong:3.7.3-SNAPSHOT'
```

```xml
<dependency>
    <groupId>com.esaulpaugh</groupId>
    <artifactId>headlong</artifactId>
    <version>3.7.3-SNAPSHOT</version>
</dependency>
```

#### Alternatively...

* Run `gradle build` or `gradle jar` which output to `/build/libs`
* Use `mvn package` which outputs to `/target`
* Execute `ant all build-jar` which outputs to `/build/lib`
* Add headlong as a project dependency

#### If using Apache Ant...

Example `headlong.properties` file (place in project root):

Linux:

```
path.variable.maven_repository=/home/evo/.m2/repository
jdk.home=/usr/lib/jvm/java-11-openjdk-amd64
project.name=headlong
project.version=3.7.3-SNAPSHOT
```

Windows:

```
path.variable.maven_repository=C\:\\Users\\Evo\\.m2\\repository
jdk.home=C\:/Program Files/Java/jdk-11.0.8
project.name=headlong
project.version=3.7.3-SNAPSHOT
```

Optional dependencies are gson and bouncycastle. Test packages require junit. Tests should take less than one minute to run. Jar size is ~125 KiB as of 08/08/20.