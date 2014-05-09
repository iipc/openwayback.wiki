## System Requirements
- **Java:** [Oracle Java version 1.6](http://www.oracle.com/technetwork/java/javase/downloads/index.html) or higher. 
- **Tomcat:** [Apache Tomcat version 6.0](http://tomcat.apache.org/download-60.cgi) or higher.

Please note! The recommended operating environment for OpenWayback is UNIX/Linux and is assumed in this documentation.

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
To deploy Wayback Machine, follow these steps:

1. Place the .war file in the appropriate location.
2. Wait for Tomcat to unpack the .war file.
3. Customize base configuration file `wayback.xml` and possibly other XML configuration files as described in [the configuration instructions](https://github.com/iipc/openwayback/wiki/How-to-configure).
4. Restart Tomcat.
