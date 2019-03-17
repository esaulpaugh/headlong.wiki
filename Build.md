### Build

Clone the project and install to your local maven repository using `gradle publishToMavenLocal` or `mvn install`. Then you can use one of these:

```groovy
implementation 'com.esaulpaugh:headlong:1.3.1-SNAPSHOT'
```

```xml
<dependency>
    <groupId>com.esaulpaugh</groupId>
    <artifactId>headlong</artifactId>
    <version>1.3.1-SNAPSHOT</version>
</dependency>
```

Alternatively:

* Run `gradle build` or `gradle jar` which output to /build/libs
* Use `mvn package` which outputs to /target
* Add headlong as a project dependency

Depends on gson. Test packages require junit. Tests should take one minute or less to run. Size is ~116 KB as of 03/17/19.