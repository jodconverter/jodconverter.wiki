This module integrates the Collabora Online / LibreOffice Online conversion functionality into **JODConverter**.

Collabora Online and LibreOffice Online have built-in functionality to process conversions on a remote server. With this module, you can use the familiar JODConverter API in your applications to connect to the Online instance, which makes the conversion setup trivial, particularly when you are already running a Collabora Online or LibreOffice Online server for another needs.

You can also use the pre-built CODE (Collabora Online Development Edition) Docker container just for the conversions, to avoid the LibreOffice installation on your server.

### Maven Setup

Add the following to your pom.xml:

```xml
<properties>
    <jodconverter.version>4.1.0</jodconverter.version>
</properties>
<dependencies>
   <dependency>
      <groupId>org.jodconverter</groupId>
      <artifactId>jodconverter-online</artifactId>
      <version>${jodconverter.version}</version>
   </dependency>
</dependencies>
```

### Gradle Setup

Add the following to your build.gradle:

```groovy
ext {
    jodconverterVersion = 4.1.0
}
compile "org.jodconverter:jodconverter-online:$jodconverterVersion"
```

## Using the module

To convert documents using the Online module, you have to specify the address of a running Collabora Online or LibreOffice Online server.

### With Command Line Tool

When a connection url is specified with the **-c** or **--connection-url**  option, the tool will use the Online module.

### Java Library

```
final OnlineOfficeManager officeManager = OnlineOfficeManager.make(" http://path/to/myLibreOfficeOnlineServer ");
```

See [Java Library](https://github.com/sbraconnier/jodconverter/wiki/Java-Library) for more.

## Using the Collabora Online / LibreOffice Online without JODConverter

It is possible to use the Online converting functionality directly, without the JODConverter API:

### LibreOffice Online API

- API: HTTP POST to /lool/convert-to/<format>
    - the format is e.g. "png", "pdf" or "txt"
    - the file itself in the payload
- example
    - ```curl -F "data=@test.txt" https://localhost:9980/lool/convert-to/docx > out.docx```
    - or in html:
```
     <form action="https://localhost:9980/lool/convert-to/docx" enctype="multipart/form-data" method="post">
          File: <input type="file" name="data"><br/>
          <input type="submit" value="Convert to DOCX">
     </form>
```

- alternatively you can omit the <format>, and instead provide it as another
  parameter
- example
    - ```curl -F "data=@test.odt" -F "format=pdf" https://localhost:9980/lool/convert-to > out.pdf```
    - or in html:
```
     <form action="https://localhost:9980/lool/convert-to" enctype="multipart/form-data" method="post">
          File: <input type="file" name="data"><br/>
          Format: <input type="text" name="format"><br/>
          <input type="submit" value="Convert">
     </form>
```

## Create your own Online server

The easiest way is using the [Collabora Online Development Edition (CODE)
Docker image](https://www.collaboraoffice.com/code/).

Alternatively you can [build everything yourself](https://wiki.documentfoundation.org/Development/LibreOffice_Online#Development),
it is all Free Software :-)
