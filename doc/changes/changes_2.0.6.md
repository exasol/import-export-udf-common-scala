# Import Export UDF Common Scala 2.0.6, released 2026-12-10

Code name: Dependency updates

## Summary

This release updates dependencies and fixes a vulnerability in a test-only dependency. It also updates the Jackson libraries used for JSON processing.

## Security

### CVE-2026-116486: Objenesis class-loader confusion

Objenesis versions before 3.6 can confuse classes with the same name loaded by different class loaders when they share an Objenesis instance. This can cause objects of the wrong class to be returned and lead to errors. See [CVE-2026-116486](https://nvd.nist.gov/vuln/detail/CVE-2026-116486) and [issue #80](https://github.com/exasol/import-export-udf-common-scala/issues/80).

The affected Objenesis 3.3 was used only when building and testing this library; it was not a runtime dependency supplied to applications using the library. Version 2.0.6 resolves Objenesis 3.6 in the library's tests. **Applications using the library do not need to update solely for this CVE.**

If your application or its own tests depend on Objenesis separately, check the resolved dependency tree and update that dependency to 3.6 or later. Upgrading this library alone does not fix a separately supplied vulnerable version. Users on releases older than 2.0.5 should also review the [2.0.5 security fixes](changes_2.0.5.md).

## Dependency Updates

### Compile Dependency Updates

* Updated `com.fasterxml.jackson.core:jackson-databind:2.22.4` to `2.23.0`
* Updated `com.fasterxml.jackson.module:jackson-module-scala_2.13:2.22.4` to `2.23.0`

### Test Dependency Updates

* Updated `nl.jqno.equalsverifier:equalsverifier:3.19.4` to `4.5.2`
* Updated `org.mockito:mockito-core:5.24.0` to `5.25.0`

### Plugin Dependency Updates

* Updated `com.diffplug.spotless:spotless-maven-plugin:3.10.2` to `3.12.0`
* Updated `com.exasol:error-code-crawler-maven-plugin:2.1.2` to `2.1.3`
* Updated `com.exasol:project-keeper-maven-plugin:5.8.0` to `5.8.2`
* Updated `net.alchim31.maven:scala-maven-plugin:4.9.10` to `4.10.2`
* Updated `org.apache.maven.plugins:maven-surefire-plugin:3.6.0` to `3.6.1`
* Updated `org.itsallcode:openfasttrace-maven-plugin:3.0.0` to `3.2.0`
* Updated `org.jacoco:jacoco-maven-plugin:0.8.15` to `0.8.16`
