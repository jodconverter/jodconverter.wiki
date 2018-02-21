This guide discusses migration from JODConverter version 4.1.1 to version 4.2.0

## Background
The [LibreOffice Online](https://wiki.documentfoundation.org/Development/LibreOffice_Online) support was introduce in the 4.1.0 version of JODConverter through the [jodconverter-online](https://github.com/sbraconnier/jodconverter/tree/master/jodconverter-online) module, but there was no Spring Boot support for this new module. This was the main goal of the 4.2.0 version of JODConverter. The reason why the version is 4.2.0 and not 4.1.2 is because a jodconverter-spring-boot-starter user will have to change slightly its project configuration.

## Spring Boot project configuration changes

The `jodconverter-local` and `jodconverter-online` dependencies has been marked as optional in the `jodconverter-spring-boot-starter` module. Thus a user must specify which module(s) he wants to use through dependencies:

### Old Maven Setup 4.1.1

```xml
<properties>
    <jodconverter.version>4.1.1</jodconverter.version>
</properties>
<dependencies>
   <dependency>
      <groupId>org.jodconverter</groupId>
      <artifactId>jodconverter-spring-boot-starter</artifactId>
      <version>${jodconverter.version}</version>
   </dependency>
</dependencies>
```
### New Maven Setup 4.2.0
```xml
<properties>
    <jodconverter.version>4.2.0</jodconverter.version>
</properties>
<dependencies>
   <dependency>
      <groupId>org.jodconverter</groupId>
      <artifactId>jodconverter-local</artifactId>
      <version>${jodconverter.version}</version>
   </dependency>
   <dependency>
      <groupId>org.jodconverter</groupId>
      <artifactId>jodconverter-spring-boot-starter</artifactId>
      <version>${jodconverter.version}</version>
   </dependency>
</dependencies>
```

### Old Gradle Setup 4.1.1
```groovy
ext {
    jodconverterVersion = 4.1.1
}
compile "org.jodconverter:jodconverter-spring-boot-starter:$jodconverterVersion"
```
### New Gradle Setup 4.2.0
```groovy
ext {
    jodconverterVersion = 4.2.0
}
compile "org.jodconverter:jodconverter-local:$jodconverterVersion"
compile "org.jodconverter:jodconverter-spring-boot-starter:$jodconverterVersion"
```

## Spring Boot JODConverter configuration changes

Since the now user can use both the `jodconverter-local` and `jodconverter-online` modules in a Spring Boot application, the configurable JODConverter properties prefix has changed. Now there is 2 distincts prefix; `jodconverter.local` and `jodconverter.online`.

A user migrating from 4.1.1 to 4.2.0 must now use `jodconverter.local` instead of `jodconverter` only.