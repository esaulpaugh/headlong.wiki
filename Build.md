### Build

Now available in maven central.

Or...

Clone the project and install to your local maven repository using `gradle publishToMavenLocal` or `mvn install`. Then you can use one of these:

```groovy
implementation 'com.esaulpaugh:headlong:3.0.0-SNAPSHOT'
```

```xml
<dependency>
    <groupId>com.esaulpaugh</groupId>
    <artifactId>headlong</artifactId>
    <version>3.0.0-SNAPSHOT</version>
</dependency>
```

Alternatively:

* Run `gradle build` or `gradle jar` which output to `/build/libs`
* Use `mvn package` which outputs to `/target`
* Execute `ant all build-jar` which outputs to `/build/lib`
* Add headlong as a project dependency

Example `headlong.properties` file for ant (place in project root):

```
idea.home=C:\\Users\\Evo\\Desktop\\ideaIC-2019.1.3-jbr11.win
path.variable.maven_repository=C\:\\Users\\Evo\\.m2\\repository
jdk.home.11=C:\\Program Files\\Java\\jdk-11.0.4
project.version=3.0.0-SNAPSHOT
```

Optional dependencies are gson and bouncycastle. Test packages require junit and spongycastle. Tests should take less than one minute to run. Jar size is ~116 KiB as of 02/14/20.