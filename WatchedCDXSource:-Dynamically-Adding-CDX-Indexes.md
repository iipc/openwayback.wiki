OpenWayback has the ability to monitor a single directory for the presence of CDX indexes. When OpenWayback launches, any files found therein will be added as CDX indexes. While running, any files added to that directory will also be added and similarly, any removed will no longer be referenced.

To configure this, within the `CDXCollection.xml` file, within the configuration for the `localcdxcollection`, the `source` property should be changed thusly:

            <property name="source">
                <bean class="org.archive.wayback.resourceindex.WatchedCDXSource">
                    <property name="path" value="/wayback/cdx-index/" />
                </bean>
            </property>

Where `/wayback/cdx-index/` is a directory where CDX files will be stored.

This is similar in functionality to the `CompositeSearchResultSource`, save that a list of CDX files need not be explicitly referenced, merely their parent directory.
