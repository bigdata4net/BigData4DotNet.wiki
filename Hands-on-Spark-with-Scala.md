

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