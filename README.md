# Deep.BI Maven repository

Patched builds of third-party Java libraries that we use in Deep.BI patched builds. Most of them fix known CVEs, either in the library itself or in the dependencies it bundles.

## Scope

- The repository contains only the libraries our own builds need. It isn't a mirror of Maven Central.
- These are unofficial builds. They aren't released or supported by the upstream projects.
- Each library is distributed under its upstream license.

| Library | Source |
|---|---|
| Apache Beam (vendored gRPC) | [deep-bi/beam](https://github.com/deep-bi/beam) |
| Apache Derby | Not public |
| Apache Hadoop (client runtime) | [deep-bi/hadoop](https://github.com/deep-bi/hadoop) |
| Apache Hadoop (shaded Guava) | [deep-bi/hadoop-thirdparty](https://github.com/deep-bi/hadoop-thirdparty) |
| Apache HBase (shaded libraries) | [deep-bi/hbase-thirdparty](https://github.com/deep-bi/hbase-thirdparty) |
| Apache Iceberg (bundled Guava) | [deep-bi/iceberg](https://github.com/deep-bi/iceberg) |
| Apache Kudu (Java client) | [deep-bi/kudu](https://github.com/deep-bi/kudu) |
| Apache Paimon | [deep-bi/paimon](https://github.com/deep-bi/paimon) |
| Apache Parquet (Jackson, Hadoop bundle) | [deep-bi/parquet-java](https://github.com/deep-bi/parquet-java) |
| Netty 3 | [deep-bi/netty](https://github.com/deep-bi/netty) |
| Tencent COS SDK (bundle) | [deep-bi/cos-java-sdk-v5-bundle](https://github.com/deep-bi/cos-java-sdk-v5-bundle) |

## Usage

Add the repository to your `pom.xml`. Replace `COMMIT_SHA` with a commit from this repository, so that every build gets the same files:

```xml
<repository>
  <id>deep-bi-maven-repo</id>
  <url>https://raw.githubusercontent.com/deep-bi/maven-repo/COMMIT_SHA</url>
  <snapshots>
    <enabled>false</enabled>
  </snapshots>
</repository>
```

Then use the patched version. The group and artifact IDs are the same as upstream:

```xml
<dependency>
  <groupId>org.apache.parquet</groupId>
  <artifactId>parquet-jackson</artifactId>
  <version>1.18.1-deepbi1</version>
</dependency>
```

Our versions add `-deepbiN` to the upstream version, where `N` is our build number. Netty (`3.10.6.Final-patch2`) and Derby (`10.14.3.0`, `10.15.2.1`) use older naming. To see the available versions, browse the folders under `org`, `io` and `com`.
