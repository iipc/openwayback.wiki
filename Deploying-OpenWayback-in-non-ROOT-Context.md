OpenWayback by default assumes deployment as ROOT context (ROOT.war) with an AccessPoint called wayback. The default URL for accessing OpenWayback is: `http://localhost:8080/wayback/`.

OpenWayback can also be installed in a non-ROOT context (e.g. mycontext). `wayback.xml` need to be configured to reflect. The default AccessPoint URL would then be `http://localhost:8080/mycontext/wayback/`.

### Configuring wayback.xml for the non-ROOT context

Edit `wayback.xml` as follows to change the `wayback.url.prefix` to include `mycontext`:

```xml
  <bean class="org.springframework.beans.factory.config.PropertyPlaceholderConfigurer">
    <property name="properties">
      <value>
        ...
      wayback.url.scheme=http
      wayback.url.host=localhost
      wayback.url.port=8080
      wayback.url.prefix=${wayback.url.scheme}://${wayback.url.host}:${wayback.url.port}/mycontext
      </value>
    </property>
  </bean>
```
Restart Tomcat.