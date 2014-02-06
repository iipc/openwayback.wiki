Wayback is configured through a series of Spring config files, the main one being at `src/main/webapp/WEB-INF/wayback.xml`

The main parts of a configuration include, the wayback collection, the index (CDX, BDB) source and the archive (WARC, ARC) sources.

Wayback supports a classic somewhat backwards-compatible configuration similar to old versions, and a new CDX-Server based configuration.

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
See the **[wayback-sample-overlay](https://github.com/ikreymer/openwayback/tree/master/wayback-sample-overlay)** project for more details.