# Use the following properties to specify Hub information.

Default values: https://github.com/blackducksoftware/hub-gradle-plugin/wiki

### For versions 1.2.0 and above.

```
<profile>
    <id>hub-build-info</id>
    <properties>
        <hub.output.directory>/directory/where/output/is/stored</hub.output.directory>
        <hub.project.name>overrideDefaultMavenProjectName</hub.project.name>
        <hub.version.name>overrideDefaultMavenVersionName</hub.version.name>
        <hub.url>http://some.hub.server.com:8080</hub.url>
        <hub.username>username</hub.username>
        <hub.password>password</hub.password>
        <hub.timeout>120</hub.timeout>
        <hub.proxy.host>some.proxy.uri</hub.proxy.host>
        <hub.proxy.port>1234</hub.proxy.port>
        <hub.proxy.no.hosts></hub.proxy.no.hosts>
        <hub.proxy.username>proxyuser</hub.proxy.username>
        <hub.proxy.password>proxypass</hub.proxy.password>
        <hub.scan.started.timeout>300</hub.scan.started.timeout>
        <hub.scan.finished.timeout>300</hub.scan.finished.timeout>
        <hub.ignore.failure>false</hub.ignore.failure>
        <hub.create.report>false</hub.create.report>
    </properties>
</profile>
```

### For versions 1.0.5 and above.

```
<profile>
    <id>hub-build-info</id>
    <properties>
        <hub.output.directory>/directory/where/output/is/stored</hub.output.directory>
        <hub.project.name>overrideDefaultMavenProjectName</hub.project.name>
        <hub.version.name>overrideDefaultMavenVersionName</hub.version.name>
        <hub.url>http://some.hub.server.com:8080</hub.url>
        <hub.username>username</hub.username>
        <hub.password>password</hub.password>
        <hub.timeout>120</hub.timeout>
        <hub.proxy.host>some.proxy.uri</hub.proxy.host>
        <hub.proxy.port>1234</hub.proxy.port>
        <hub.proxy.no.hosts></hub.proxy.no.hosts>
        <hub.proxy.username>proxyuser</hub.proxy.username>
        <hub.proxy.password>proxypass</hub.proxy.password>
        <hub.scan.started.timeout>300</hub.scan.started.timeout>
        <hub.scan.finished.timeout>300</hub.scan.finished.timeout>
        <hub.ignore.failure>false<hub.ignore.failure>
    </properties>
</profile>
```

### For versions 1.0.4 and below.  These are now deprecated.
```
<profile>
    <id>hub-build-info</id>
    <properties>
        <hub-url>http://some.hub.server.com:8080</hub-url>
        <hub-user>username</hub-user>
        <hub-password>password</hub-password>
        <hub-timeout>120</hub-timeout>
        <hub-proxy-host>some.proxy.uri</hub-proxy-host>
        <hub-proxy-port>1234</hub-proxy-port>
        <hub-proxy-no-hosts></hub-proxy-no-hosts>
        <hub-proxy-user>proxyuser</hub-proxy-user>
        <hub-proxy-password>proxypass</hub-proxy-password>
    </properties>
</profile>
```