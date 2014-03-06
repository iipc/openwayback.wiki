#System Requirements
- **Java:** [Oracle Java version 1.6](http://www.oracle.com/technetwork/java/javase/downloads/index.html) or higher. 
- **Tomcat:** [Apache Tomcat version 6.0](http://tomcat.apache.org/download-60.cgi) or higher.

# Installing the Binary Distribution

All OpenWayback releases are hosted on [Maven Central](http://search.maven.org/#search%7Cga%7C1%7Cg%3A%22org.netpreserve.openwayback%22). You can find the latest binary release [here](http://search.maven.org/#browse%7C951206516), currently [openwayback-2.0.0.BETA.1](http://search.maven.org/remotecontent?filepath=org/netpreserve/openwayback/openwayback-dist/2.0.0.BETA.1/openwayback-dist-2.0.0.BETA.1-2.0.0.BETA.1.tar.gz)

# Building From Source
Note! To build OpenWayback Machine from source, you'll need [Apache Maven 2](http://maven.apache.org/) or higher.
This involves the following steps:

1. Download the source code from the OpenWayback GitHub repository using git: 
`git clone https://github.com/iipc/openwayback.git`

2. Git will create an openwayback directory containing the OpenWayback source code. Change directory (cd) to this directory. Now cd to the directory called "wayback-webapp" in which you'll find a Maven POM file.

3. Now build the distribution with Maven: `mvn clean package`

Maven will build the web application, e.g. openwayback-2.0.0.BETA.2-SNAPSHOT.war. It will be located in the target directory.

# Installation
To install OpenWayback Machine, you'll first need a running Apache Tomcat Installation. You will then need to deploy the web app file (.war) to Tomcat. 
Note! If you have downloaded the binary distribution, make sure to unpack the .tar.gz file containing the webapp (.war) file using `tar -xzvf <filename>.tar.gz`

## Installing Tomcat
Please refer to the README file included with your Tomcat distribution. 

## Installing Wayback Machine
Installation and configuration of this software involves the following steps:
1. Placing .war file in the appropriate location.
2. Waiting for Tomcat to unpack the .war file.
3. Customizing base `wayback.xml` and possibly other XML configuration files.
4. Restarting Tomcat.

### Deployment and Configuration
Now deploy the war-file to your Tomcat server. TODO: describe deployment.