The command line tool provides a good way to check that everything is working, i.e. that you have the right OOo version installed etc. To convert a document, just use the provided batch file, located in the bin directory of the cli module distribution.

### Syntax

The basic syntax of jodconverter-cli is

```
jodconverter-cli test.odt test.pdf
```

### Parameters

#### -a, --application-context <file>

Application context file (optional).

#### -c, --connection-url <url>

Remote LibreOffice Online server URL for conversion (optional).

#### -d, --output-directory <dir>

Output directory (optional; defaults to input directory).

#### -f, --output-format <arg>

Output format (e.g. pdf).

#### -g, --disable-opengl

Disable OpenGL (optional).

#### -h, --help

Displays help at the command prompt.

#### -i, --office-home <dir>

OOo home directory (optional; defaults to auto-detect). See [Configuration](https://github.com/sbraconnier/jodconverter/wiki/Configuration#file_folderofficehome).

#### -k, --kill-process

Kill existing office process (optional). See [Configuration](https://github.com/sbraconnier/jodconverter/wiki/Configuration#white_check_markkillexistingprocess).

#### -m, --process-manager <classname>

Class name of the process manager to use (optional; defaults to auto-detect). See [Configuration](https://github.com/sbraconnier/jodconverter/wiki/Configuration#capital_abcdprocessmanager).

#### -o, --overwrite

Overwrite existing output file (optional; defaults to false).

#### -p, --port <arg>

Office socket port (optional; defaults to 2002). See [Configuration](https://github.com/sbraconnier/jodconverter/wiki/Configuration#1234portnumbersandorcapital_abcdpipenames).

#### -r, --registry <file>

Document formats registry configuration file (optional).

#### -t, --timeout <arg>

Maximum conversion time in seconds (optional; defaults to 120). See [Configuration](https://github.com/sbraconnier/jodconverter/wiki/Configuration#watchtaskexecutiontimeout).

#### -u, --user-profile <dir>

Use settings from the given OOo user installation directory (optional). See [Configuration](https://github.com/sbraconnier/jodconverter/wiki/Configuration#file_foldertemplateprofiledir).

#### -v, --version

Displays version information and exit.

### Remarks

+ Using **-a**

   An application context configuration file is really a Spring configuration file, so a configuration file will start with the following:

   ```
   <?xml version="1.0" encoding="UTF-8"?>
   <beans xmlns="http://www.springframework.org/schema/beans"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd">

     <!-- Configuration goes here! -->

   </beans>
   ```

   A configuration file can be used to initialize the [filter chain](https://github.com/sbraconnier/jodconverter/wiki/Using-Filters) that will be applied to the loaded document before it is saved to the desired format. Here's an example of a configuration to create a filter chain that will first insert a given text to the document, then will insert a graphic into it, and finally will apply the configured text strings replacement: 

   ```
   <?xml version="1.0" encoding="UTF-8"?>
   <beans xmlns="http://www.springframework.org/schema/beans"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd">

     <!-- Creation of all the required filters we want to add to the filter chain. -->
     <bean id="textInserterFilter" class="org.jodconverter.filter.text.TextInserterFilter">
       <!-- Text to insert -->
       <constructor-arg value="text to insert" />
       <!-- Arguments related to the added box size and position -->
       <constructor-arg value="100" /> <!-- Width, 10 CM -->
       <constructor-arg value="10" />  <!-- Height, 1 CM -->
       <constructor-arg value="50" />  <!-- Horizontal Position, 5 CM -->
       <constructor-arg value="100" /> <!-- Vertical Position, 10 CM -->
     </bean>
     <bean id="graphicInserterFilter" class="org.jodconverter.filter.text.GraphicInserterFilter">
       <!-- Path to the image -->
       <constructor-arg value="src/integTest/resources/images/sample-1.jpg" />
       <!-- Arguments related to the added box size and position -->
       <constructor-arg value="50" />  <!-- Horizontal Position, 5 CM -->
       <constructor-arg value="111" /> <!-- Vertical Position, 11.1 CM (just under text box) -->
     </bean>
     <bean id="textReplacerFilter" class="org.jodconverter.filter.text.TextReplacerFilter">
       <constructor-arg name="searchList">
         <list>
           <value>text</value>
           <value>to insert</value>
         </list>
       </constructor-arg>
       <constructor-arg name="replacementList">
         <list>
           <value>Text</value>
           <value>describing the image below</value>
         </list>
       </constructor-arg>
     </bean>

     <!-- Configure the filter chain that will be used while converting a document. -->
     <bean id="filterChain" class="org.jodconverter.filter.DefaultFilterChain">
       <constructor-arg>
         <list>
           <ref bean="textInserterFilter" />
           <ref bean="graphicInserterFilter" />
           <ref bean="textReplacerFilter" />
         </list>
       </constructor-arg>
     </bean>

   </beans>
   ```
   
   Combine with the *-c* switch, a configuration file can be used to initialize the [SSL Context](https://github.com/sbraconnier/jodconverter/wiki/LibreOffice-Online#ssl-support) of the connection to the Libre Office Online server.

   ```
   <?xml version="1.0" encoding="UTF-8"?>
   <beans xmlns="http://www.springframework.org/schema/beans"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd">

     <!-- Configure the SSL to secure communication with a Libre Office Online server. -->
     <bean class="org.jodconverter.ssl.SslConfig">

       <!-- Available properties
       <property name="enabled" value="true" />
       <property name="clientAuth" value="want" />
       <property name="ciphers" value="ciphers" />
       <property name="enabledProtocols" value="enabledProtocols" />
       <property name="keyAlias" value="keyAlias" />
       <property name="keyPassword" value="keyPassword" />
       <property name="keyStore" value="keyStore" />
       <property name="keyStorePassword" value="keyStorePassword" />
       <property name="keyStoreType" value="keyStoreType" />
       <property name="keyStoreProvider" value="keyStoreProvider" />
       <property name="trustStore" value="trustStore" />
       <property name="trustStorePassword" value="trustStorePassword" />
       <property name="trustStoreType" value="trustStoreType" />
       <property name="trustStoreProvider" value="trustStoreProvider" />
       <property name="protocol" value="TLS" />
       -->

     </bean>

   </beans>
   ```
