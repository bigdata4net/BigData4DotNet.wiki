To retrieve data from sql server, JDBC for SQL server needs to be downloaded and copy to the classpath, or simply add the jar to the project references. Also the auth.dll need to be in the execute path to work with the integrated security.

Both SparkSession and SparkContext has a getOrCreate method, use this method to avoid multiple instances.

```scala

import java.util.Properties
import org.apache.spark._
import org.apache.spark.sql._
import com.microsoft.sqlserver.jdbc._;

object program {

  def main(args: Array[String]): Unit = {
    val con= "jdbc:sqlserver://localhost\\sqlexpress;databaseName=AdventureWorks2012;integratedSecurity=true"
    val conf = new SparkConf().setAppName("handson")
      .setMaster("local[*]")
    val spark = SparkSession.builder().config(conf).getOrCreate()
    val sc= spark.sparkContext
    val sparkSql = spark.sqlContext
    Class.forName("com.microsoft.sqlserver.jdbc.SQLServerDriver")
    import  sparkSql.implicits._;
    val prop =new Properties();
    val result = spark.read.jdbc(con,"[DatabaseLog]",prop);
    for (a <- result) {
        println(a);
      }
  }
}
```