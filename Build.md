### Build

Clone the project and install to your local maven repository using the gradle task `publishToMavenLocal` or `mvn install`. Then you can use one of these:

    implementation group: 'com.esaulpaugh',
            name: 'headlong',
            version: '1.0-SNAPSHOT'

    <dependency>
        <groupId>com.esaulpaugh</groupId>
        <artifactId>headlong</artifactId>
        <version>1.0-SNAPSHOT</version>
    </dependency>

Alternatively:

* Run the `jar` task which outputs /build/libs/headlong-1.0-SNAPSHOT.jar
* Or use `mvn package` which outputs /target/headlong-1.0-SNAPSHOT.jar
* Or include the project as a source library

Tests may take about 5 minutes to run.

Relies on `com.madgag.spongycastle:core:1.58.0.0` for hex encoding