### Versioning and Binary Compatibility

All scodec projects adhere to the Typelevel binary compatibility guidelines. In short, all releases that share the same x.y version number are binary compatible.

### Releases

The following table lists all releases of scodec-core, along with compatible version ranges for each of its dependencies.

Version | Change Log | ScalaDoc | Scala | scodec-bits | scalaz | Shapeless 
--------|------------|----------|-------|-----------|--------|-----------
1.6.0   | [Change Log](https://github.com/scodec/scodec/blob/v1.6.0/CHANGELOG.md) | [ScalaDoc](http://docs.typelevel.org/api/scodec/core/stable/1.6.0) | 2.10, 2.11 | [1.0,2.0) | [7.1,7.2) | 2.0.0
1.5.0   | [Change Log](https://github.com/scodec/scodec/blob/v1.5.0/CHANGELOG.md) | [ScalaDoc](http://docs.typelevel.org/api/scodec/core/stable/1.5.0) | 2.10, 2.11 | [1.0,2.0) | [7.1,7.2) | 2.0.0
1.4.0   | [Change Log](https://github.com/scodec/scodec/blob/v1.4.0/CHANGELOG.md) | [ScalaDoc](http://docs.typelevel.org/api/scodec/core/stable/1.4.0) | 2.10, 2.11 | [1.0,2.0) | [7.1,7.2) | 2.0.0
1.3.2   | [Change Log](https://github.com/scodec/scodec/blob/v1.3.2/CHANGELOG.md) | [ScalaDoc](http://docs.typelevel.org/api/scodec/core/stable/1.3.2) | 2.10, 2.11 | [1.0,2.0) | [7.1,7.2) | 2.0.0
1.3.1   | [Change Log](https://github.com/scodec/scodec/blob/v1.3.1/CHANGELOG.md) | [ScalaDoc](http://docs.typelevel.org/api/scodec/core/stable/1.3.1) | 2.10, 2.11 | [1.0,2.0) | [7.1,7.2) | 2.0.0
1.3.0   | [Change Log](https://github.com/scodec/scodec/blob/v1.3.0/CHANGELOG.md) | [ScalaDoc](http://docs.typelevel.org/api/scodec/core/stable/1.3.0) | 2.10, 2.11 | [1.0,2.0) | [7.1,7.2) | 2.0.0
1.2.2   | [Change Log](https://github.com/scodec/scodec/blob/v1.2.2/CHANGELOG.md) | [ScalaDoc](http://docs.typelevel.org/api/scodec/core/stable/1.2.2) | 2.10, 2.11 | [1.0,2.0) | [7.1,7.2) | 2.0.0
1.2.1   | [Change Log](https://github.com/scodec/scodec/blob/v1.2.1/CHANGELOG.md) | [ScalaDoc](http://docs.typelevel.org/api/scodec/core/stable/1.2.1) | 2.10, 2.11 | [1.0,2.0) | [7.1,7.2) | 2.0.0
1.2.0   | [Change Log](https://github.com/scodec/scodec/blob/v1.2.0/CHANGELOG.md) | [ScalaDoc](http://docs.typelevel.org/api/scodec/core/stable/1.2.0) | 2.10, 2.11 | [1.0,2.0) | [7.1,7.2) | 2.0.0
1.1.0   | [Change Log](https://github.com/scodec/scodec/blob/v1.1.0/CHANGELOG.md) | [ScalaDoc](http://docs.typelevel.org/api/scodec/core/stable/1.1.0) | 2.10, 2.11 | [1.0,2.0) | [7.1,7.2) | 2.0.0
1.0.0   | [Change Log](https://github.com/scodec/scodec/blob/v1.0.0/CHANGELOG.md) | [ScalaDoc](http://docs.typelevel.org/api/scodec/core/stable/1.0.0) | 2.10, 2.11 | [1.0,2.0) | [7.0,7.1) | 1.2.4

### Binaries

scodec-core is published to Maven Central under the `org.typelevel` group id and `scodec-core` artifact id. The artifact is cross published for various Scala versions.

For SBT users:

    libraryDependencies += "org.typelevel" %% "scodec-core" % "1.4.0"


For Maven users:

    <dependencies>
      <dependency>
        <groupId>org.typelevel</groupId>
        <artifactId>scodec-core_2.11</artifactId>
        <version>1.4.0</version>
      </dependency>
    </dependencies>

### Snapshots

Snapshot builds of the master branch are available on Sonatype's OSS hosting at https://oss.sonatype.org/content/repositories/snapshots/.

For SBT users:

    resolvers += Resolver.sonatypeRepo("snapshots")

    libraryDependencies += "org.typelevel" %% "scodec-core" % "1.5.0-SNAPSHOT"

ScalaDoc for the master branch is published [here](http://scodec.github.io/scodec/latest/api)