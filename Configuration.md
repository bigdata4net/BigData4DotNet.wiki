Apache hadoop ecosystem can be managed by Ambari or some other automation installing tools. However Ambari only supports Linux/Unix platform. Hortonworks released tools for windows years ago, but now the last updating was also years ago. hence to start playing with big data, developers on windows usually need to config everything by themselves.

The whole ecosystem relys on Zookeeper heavily. so it's better to start with zookeeper. but in order to start with a smooth curve, we may still config hadoop at the beginning, and then Zookeeper. 

To prepare the environment, the system environment variables need to be done after untar the downloaded *.tar.gz files from apache.

run cmd, and type set
```shell
set
```
[[https://github.com/bigfunfork/BigData4DotNet/raw/master/img/envariables.png]]

### Important Notice:  the JAVA_HOME cannot contain space in the path otherwise it may cause issues.

Next the Path also needs to be updated to include the bin folder under %XXX_Home%. Then restart windows to make sure the environment vals take effect.

There are more env variables need to be set. Those names can be found in the XXX-env.cmd. The picture only displayed the minimum items to setup a local environment.