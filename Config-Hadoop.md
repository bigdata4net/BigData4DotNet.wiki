#Hadoop2 

## Core.xml

As a service, hadoop has a core.xml to configure its access point. hadoop services load this configuration to bind ports, load right jar packages.

```xml
<configuration>
  <property>
   <name>fs.defaultFS</name>
   <value>hdfs://0.0.0.0:6000</value>
  </property>
</configuration>
```

## Yarn.xml
  Yarn is composited of resource manager and node manager. The corresponding configuration file is located in %HADOOP_HOME%/conf/yarn-site.xml.
  
   
## Name Node
  Name node is the access point of the the whole cluster.
## Data Node
  Data Node is the access point of a single machine