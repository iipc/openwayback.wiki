Please note! The openwayback project is under active development, so this documentation may not be complete/up-to-date.
## System Requirements
- **Java:** [Oracle Java version 1.6](http://www.oracle.com/technetwork/java/javase/downloads/index.html) or higher. 
- **Tomcat:** [Apache Tomcat version 6.0](http://tomcat.apache.org/download-60.cgi) or higher.

## Download Wayback Machine
Wayback Machine is packaged as a web application file (.war file). You can choose to download the binary distribution or build from source.

### Downloading the Binary Distribution
All OpenWayback releases are hosted on [Maven Central](http://search.maven.org/#search%7Cga%7C1%7Cg%3A%22org.netpreserve.openwayback%22). You can find the latest binary release [here](http://search.maven.org/#browse%7C951206516), currently [openwayback-2.0.0.BETA.1](http://search.maven.org/remotecontent?filepath=org/netpreserve/openwayback/openwayback-dist/2.0.0.BETA.1/openwayback-dist-2.0.0.BETA.1-2.0.0.BETA.1.tar.gz)

Extract the .tar.gz file containing the webapp (.war) file:
`tar -xzvf <filename>.tar.gz`

This will produce a folder named 'openwayback' containing two (2) folders (bin and lib) and the WAR file: 'openwayback-(version).war'. 
You should rename the WAR file to whatever context name you wish to use (e.e. wayback.war, ROOT.war)

### Building From Source
Note! To build OpenWayback Machine from source, you'll need [Apache Maven 2](http://maven.apache.org/) or higher.
This involves the following steps:

1. Download the source code from the OpenWayback GitHub repository using git: 
`git clone https://github.com/iipc/openwayback.git`
2. Git will create an openwayback directory containing the OpenWayback source code. Change directory (cd) to this directory. Now cd to the directory called "wayback-webapp" in which you'll find a Maven POM file.
3. Now build the distribution with Maven: `mvn clean package`

Maven will build the web application, e.g. `openwayback-2.0.0.BETA.2-SNAPSHOT.war`. It will be located in the  `wayback-webapp/target` directory.

## Installation
To install OpenWayback Machine, you'll first need a running Apache Tomcat Installation. For instructions, please refer to the README file included with your Tomcat distribution. 
You will then need to deploy the web application file (.war) to Tomcat.

### Deploying Wayback Machine into Tomcat
Installation involves the following steps:

1. Placing .war file in the appropriate location.
2. Waiting for Tomcat to unpack the .war file.
3. Customizing base `wayback.xml` and possibly other XML configuration files. See Configuration. TODO: link to Configuration page.
4. Restarting Tomcat.

## Configuration
Wayback is configured through a series of Spring config files, the main one being at `src/main/webapp/WEB-INF/wayback.xml`

The main parts of a configuration include, the wayback collection, the index (CDX, BDB) source and the archive (WARC, ARC) sources.

Wayback supports a classic somewhat backwards-compatible configuration similar to old versions, and a new CDX-Server based configuration. Using the new CDX-Server based configuration will be more flexible.

### CDX File Classic Config

The following example assumes that there is an index of warcs ${wayback.basedir}/path-index.txt
and several cdx files ${wayback.basedir}/cdx-index/index-1.cdx, ${wayback.basedir}/cdx-index/index-2.cdx, etc..

Here is an example of a "classic" config, compatible with older versions of wayback:

```xml
<bean id="localcdxcollection" class="org.archive.wayback.webapp.WaybackCollection">
    <property name="resourceStore">
      <bean class="org.archive.wayback.resourcestore.LocationDBResourceStore">
        <property name="db">
          <bean class="org.archive.wayback.resourcestore.locationdb.FlatFileResourceFileLocationDB">
            <property name="path" value="${wayback.basedir}/path-index.txt" />
          </bean>
        </property>
      </bean>
    </property>

    <property name="resourceIndex">
      <bean class="org.archive.wayback.resourceindex.LocalResourceIndex">
        <property name="canonicalizer" ref="waybackCanonicalizer" />
        <property name="source">
          <bean class="org.archive.wayback.resourceindex.cdx.CDXIndex">
            <property name="path" value="${wayback.basedir}/cdx-index/index.cdx" />
          </bean>       
          <bean class="org.archive.wayback.resourceindex.CompositeSearchResultSource">
            <property name="CDXSources">
              <list>
                <value>${wayback.basedir}/cdx-index/index-1.cdx</value>
                <value>${wayback.basedir}/cdx-index/index-2.cdx</value>
              </list>
            </property>
          </bean> 
        </property>
        <property name="maxRecords" value="10000" />
        <property name="dedupeRecords" value="true" />    
      </bean>
    </property>
```

### New CDX-Server-Based Config

An alternative, newer configuration model is possible, based on using an embedded cdx server.

Rather than modifying wayback.xml and other files in the the core wayback itself, it is recommended to start from a sample 'overlay' project which allows for overlaying changes on top of the standard deployment, without having to have a copy of the entire source.

More details can be found in the **[wayback-sample-overlay](https://github.com/iipc/openwayback-sample-overlay)** which provides a starting point for the new cdx-server based configuration.