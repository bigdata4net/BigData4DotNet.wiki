Nifi is a data flow platform. It looks to me pretty like a directed graph builder. It's easiest to be configured to run among the apache big data stack. It just works!

The default port of nifi UI is 8080, so it usually conflicts with some other web servers running locally. if the conflict happens,nifi will shutdown automatically. We can fix it by either stopping the other web servers, or changing the nifi settings and starting nifi again.

The corresponding settings are located in %nifi_home%\conf\nifi-properties.change the nifi.web.http.port to any other ports which is idle.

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
to run locally, the host can be all empty, which means 0.0.0.0. In case it's part of a cluster, it needs to be updated to the remote server.

However, to make it work with other big data projects, more things still need to be configured. First of all, the path of core-site.xml,yarn-site.xml,hdfs-site.xml can be copied over from %hadoop_home%/conf to %nifi_home%/conf. so it knows where to cooperate with the hadoop instance.

[[https://github.com/bigfunfork/BigData4DotNet/raw/master/img/nifitop.PNG]]

click on the 1, and 2 as shown above to open the operate's settings:
[[https://github.com/bigfunfork/BigData4DotNet/raw/master/img/processgroup.PNG]]

The connections to other systems can be added here. For instance, RDBMS, HBase, Cassandra, Hive and so on. You might already notice that on the right top of the whole web content, there is a
[[https://github.com/bigfunfork/BigData4DotNet/raw/master/img/nifisummary.PNG]]
if clicking the control settings, it appears the same UI as the operate settings as mentioned above:
[[https://github.com/bigfunfork/BigData4DotNet/raw/master/img/topnifisettings.PNG]]

But they are different: The controller services added here are not visible to the operations.




