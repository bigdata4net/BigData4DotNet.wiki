Welcome to the BigData4DotNet wiki!

This wiki is a tutorial for C#.net developers to start with Apache Big Data Stack.

The whole Apache Hadoop stack is almost all about java/scala while scala is also on top of java, so usually developers use Java / Scala as language, Eclipse / IntelliJ as IDE, and Linux as OS. 

However, developers can also choose to use it on windows as development environment, and Visual Studio as IDE. Actually, Since visual studio 2015, Azure Data Lake tools have great support for Hive, Pig, Storm. Visual Studio 2017 has built-in Azure Data Lake tool and R tools, as well as Python tools. In addition, the HDInsight tools can be used to work with Hortonworks sandbox and HDInsight instance on Azure.

Moreover, the Apache Big data ecosystem support thrift RPC and restful api, so just like any other languages, C#/.NET can interact with thrift server without the IDE support. This means a C# program can submit query to hive, and receive query result, and so does other sub systems.

To prepare the environment, the system environment variables need to be done after untar the downloaded *.tar.gz files from apache.

run cmd, and type set
```shell
set
```
[[https://github.com/bigfunfork/BigData4DotNet/raw/master/img/envariables.png]]

### Important Notice:  the JAVA_HOME cannot contain space in the path otherwise it may cause issues.

Next the Path also needs to be updated to include the bin folder under %XXX_Home%. Then restart windows to make sure the environment vals take effect.

There are more env variables need to be set. Those names can be found in the XXX-env.cmd. The picture only displayed the minimum items to setup a local environment.

1. Configuration

2. Manage Services

3. Hello world

4. Real Project

5. Trouble Shooting

6. In-depth