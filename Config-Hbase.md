HBase can be installed and configured to work in single node or distributed node. But on windows, the distributed mode doesn't seem to work. Also, in single node mode, HBase will manage its own zookeeper instance, which means it doesn't connect to the existing zookeeper under this circumstance.

Below is a workable sample on windows:
```xml
<configuration>
   <property>
     <name>hbase.rootdir</name>
     <value>C:\BIGDATA\hbase-1.2.4</value>
    </property>  
    <property>
      <name>hbase.tmp.dir</name>
      <value>C:\BIGDATA\hbase-1.2.4\tmp</value>
    </property>  
    <property>
      <name>hbase.zookeeper.property.dataDir</name>
      <value>C:/BIGDATA/zookeeper-3.4.9/data</value>
    </property>
    <property>
      <name>hbase.zookeeper.quorum</name>
      <value>127.0.0.1</value>
    </property>
    <property>
      <name>hbase.rest.port</name>
      <value>60050</value>
    </property>
    <property>
      <name>hbase.zookeeper.property.clientPort</name>
      <value>2182</value>
    </property>
    <property>
      <name>hbase.cluster.distributed</name>
      <value>false</value>
    </property>
  </configuration>
```

