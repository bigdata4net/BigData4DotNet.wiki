HBase can be installed and configured to work in single node or distributed node. But on windows, the distributed mode doesn't seem to work. Also, in single node mode, HBase will have to manage its own zookeeper instance, which means it doesn't connect to the existing zookeeper running with 2181 under this circumstance. As a result, change hbase.zookeeper.property.clientPort has to be changed to other port otherwise the Hbase will try to start with default 2181, and then try 2182 because 2181 is already in use. Once the 2182 is up, HBase would detect 2182 is not in configuration, so the HBase Client wouldnt be able to connect to it. Then Hbase Server would shutdown.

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

