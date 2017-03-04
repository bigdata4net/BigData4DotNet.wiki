#Hadoop2 

## Core.xml

As a service, hadoop has a core.xml to configure its access point. hadoop services load this configuration to bind ports, load right jar packages. 

The minimum configuration is to configure the access point. it's a RPC call endpoint. Instead of HTTP(S), it's using its own protocol hdfs.

```xml
<configuration>
  <property>
   <name>fs.defaultFS</name>
   <value>hdfs://0.0.0.0:6000</value>
  </property>
</configuration>
```

## hdfs-site.xml

Now, as a distributed file system. HDFS needs to know how many replications for every file by default. It's the foundation of fault tolerance. This is configured in %HADOOP_HOME%/conf/hadoop-site.xml.

dfs.replication is default to 3, on development enviroment, it's just 1 because only i instance running locally.
dfs.permission is better set to false to emit permission checking. But it should be true in shared enviroment or prod enviroment.

To provide a web UI for the service, dfs.webhdfs.enabled should be set to true.

Below is the completed configuration

```xml
<configuration>
    <property>
        <name>dfs.replication</name>
        <value>1</value></property>
    <property>
        <name>dfs.permissions</name>
        <value>false</value>
    </property>
    <property>
        <name>dfs.webhdfs.enabled</name>
        <value>true</value>
    </property>
</configuration>
```

Now the hdfs is good to go.

## Yarn.xml

Hadoop is not only a distributed file system, but also a distributed computing system, which means it handles the resources for distributed computing. it's responsible to assign, track and recycle resources. To make works easier, it split the HDFS and Yarn which means Yet Another Resource Negotiator.
Yarn is composited of resource manager and node manager. The corresponding configuration file is located in %HADOOP_HOME%/conf/yarn-site.xml.

The minimum configuration is yarn.nodemanager.aux-services. The options can be mapreduce_shuffle and spark_shuffle
```xml
<property>
<name>yarn.nodemanager.aux-services</name>
<value>mapreduce_shuffle</value>
</property>
```
   
## Name Node
  Name node is the access point of the the whole cluster.
## Data Node
  Data Node is the access point of a single machine

#mapred-site.xml

```xml
   <property>
     <name>mapreduce.framework.name</name>
     <value>yarn</value>
   </property>
  <property>
    <name>yarn.apps.stagingDir</name>
    <value>C:/Users/myusername/staging</value>
  </property>
```
After those settings done, it's supposed to be enough to run. If it was on linux, it's true, but on windows, it will get permission issues. this issue can be solved by either building a native hadoop or download a winutils:

[Build a native hadoop](https://wiki.apache.org/hadoop/Hadoop2OnWindows) 

[Download winutils](https://github.com/steveloughran/winutils)

Then run hadoop from cmd:
```shell
cd C:\BIGDATA\hadoop-2.7.3\sbin
start-all.cmd
```
This will start four shell windows:
NameNode, DataNode, ResourceManager, NodeManager
[[https://github.com/bigfunfork/BigData4DotNet/raw/master/img/hadoopProcess.PNG]]

Wait a few seconds to let the server warm up, then can see the UI from namenode:
[[https://github.com/bigfunfork/BigData4DotNet/raw/master/img/50070P1.PNG]]
