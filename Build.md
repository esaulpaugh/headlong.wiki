### Build

Clone the project and install to your local maven repository using `gradle publishToMavenLocal` or `mvn install`. Then you can use one of these:

```groovy
implementation 'com.esaulpaugh:headlong:1.0-SNAPSHOT'
```

```xml
<dependency>
    <groupId>com.esaulpaugh</groupId>
    <artifactId>headlong</artifactId>
    <version>1.0-SNAPSHOT</version>
</dependency>
```

Alternatively:

* Run `gradle build` or `gradle jar` which output to /build/libs
* Use `mvn package` which outputs to /target
* Add headlong as a project dependency

Depends on gson. Tests should take one minute or less to run. Test packages require junit and gson. Size is ~119 KB as of 03/06/19.