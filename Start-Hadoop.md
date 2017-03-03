each role in hadoop can be started separately, or all at once. The commond is located in %Hadoop_home%/sbin/start-all.cmd.

An important server in hadoop is the mapreduce history server, which provide both RPC endpoint and web UI to provide the capability to track the mapreduce results. This service can be started by below command:

```shell
cd C:\BIGDATA\hadoop-2.7.3\bin
mapred.cmd historyserver
```

The mapred.cmd actually provide more functions than history server, to find out, just run mapred.cmd without parameters:
[[https://github.com/bigfunfork/BigData4DotNet/raw/master/img/mapredcmd.PNG]]

Once the service is up, browser to http://localhost:19888/jobhistory
```c++
//19888 is the default port, and can be changed by mapreduce.jobhistory.webapp.address in mapred.xml
//The RPC port is default to 10020, can be changed by mapreduce.jobhistory.address in mapred.xml
```
[[https://github.com/bigfunfork/BigData4DotNet/raw/master/img/historyserverui.PNG]]


