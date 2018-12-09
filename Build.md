### Build

Clone the project and install to your local maven repository using `gradle publishToMavenLocal` or `mvn install`. Then you can use one of these:

    implementation group: 'com.esaulpaugh',
            name: 'headlong',
            version: '1.0-SNAPSHOT'

    <dependency>
        <groupId>com.esaulpaugh</groupId>
        <artifactId>headlong</artifactId>
        <version>1.0-SNAPSHOT</version>
    </dependency>

Alternatively:

* Run `gradle build` or `gradle jar` which output to /build/libs
* Use `mvn package` which outputs to /target
* Add headlong as a project dependency

Tests may take about 5 minutes to run. Test packages require junit and gson. Otherwise headlong has no dependencies. Size is ~108 KB as of 11/9/18