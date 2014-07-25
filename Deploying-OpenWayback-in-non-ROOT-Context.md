OpenWayback by default assumes deployment as ROOT context (ROOT.war) with an AccessPoint called wayback. The default URL for accessing OpenWayback is: http://localhost:8080/wayback/.

OpenWayback can also be installed in a non-ROOT context (e.g. mycontext). wayback.xml need to be configured to reflect. The default AccessPoint URL AccessPoint is http://localhost:8080/mycontext/wayback/.

### Configuring wayback.xml for the non-ROOT context

Edit wayback.xml as follows to change the wayback.urlprefix:

  <bean class="org.springframework.beans.factory.config.PropertyPlaceholderConfigurer">
    <property name="properties">
      <value>
        wayback.basedir=/tmp/wayback
        wayback.urlprefix=http://localhost:8080/mycontext/
      </value>
    </property>
  </bean>

and for the AccessPoint:

  <bean name="standardaccesspoint" class="org.archive.wayback.webapp.AccessPoint">
    <property name="accessPointPath" value="/wayback/"/>
    <property name="internalPort" value="8080"/>
    <property name="serveStatic" value="true" />
    <property name="bounceToReplayPrefix" value="false" />
    <property name="bounceToQueryPrefix" value="false" />

	<!--
	  These properties enable customized handling of query, replay, and static
	  requests by different URL prefixes
	-->
	
    <property name="replayPrefix" value="${wayback.urlprefix}wayback/" />
    <property name="queryPrefix" value="${wayback.urlprefix}wayback/" />
    <property name="staticPrefix" value="${wayback.urlprefix}wayback/" />

    ...

    <property name="uriConverter">
      <bean class="org.archive.wayback.archivalurl.ArchivalUrlResultURIConverter">
        <property name="replayURIPrefix" value="${wayback.urlprefix}wayback/"/>
      </bean>
    </property>

    ...

  </bean>

Restart Tomcat.