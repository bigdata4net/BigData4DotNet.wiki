Nifi is a data flow platform. It looks to me pretty like a directed graph builder. It's easiest to be configured to run among the apache big data stack. It just works!

The default port of nifi UI is 8080, so it usually conflicts with some other web servers running locally. if the conflict happens,nifi will shutdown automatically. We can fix it by either stopping the other web servers, or changing the nifi settings and starting nifi again.

The corresponding settings are located in %nifi_home%\conf\nifi-properties.

```properties
# web properties #
nifi.web.war.directory=./lib
nifi.web.http.host=
nifi.web.http.port=8080
nifi.web.https.host=
nifi.web.https.port=
nifi.web.jetty.working.directory=./work/jetty
nifi.web.jetty.threads=200
```

However, to make it work with other big data projects, it still needs to be configured. First of all, the path of core-site.xml,yarn-site.xml,hdfs-site.xml can be copied over from %hadoop_home%/conf to %nifi_home%/conf. so it knows where to cooperate with the hadoop instance.

