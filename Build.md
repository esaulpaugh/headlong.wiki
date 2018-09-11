### Build

Clone the project and run the gradle task `publishToMavenLocal`. Then you can use one of these:

    implementation group: 'com.esaulpaugh',
            name: 'headlong',
            version: '1.0-SNAPSHOT'

    <dependency>
        <groupId>com.esaulpaugh</groupId>
        <artifactId>headlong</artifactId>
        <version>1.0-SNAPSHOT</version>
    </dependency>

Alternatively run the `jar` task which outputs headlong/build/libs/headlong-1.0-SNAPSHOT.jar or include the project as a source library.

Relies on `com.madgag.spongycastle:core:1.58.0.0` for hex encoding