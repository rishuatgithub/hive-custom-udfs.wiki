      Plugin Name : XMLParser
      Java Class  : org.apache.hive.custom.udfs.text.XMLParser
      Status      : Active
      Version     : v1.0.0
      Author      : Rishu Shrivastava
      Last Updated: October 4, 2020
      
## Download

Download the custom UDF jar from [here](https://hive-custom-udfs.s3.amazonaws.com/v1.0.0/target/hive-custom-udfs-1.0.0.jar).

## Description

TBC

_**Note:**_ This UDF doesn't currently support regular expression.
## Usage

    _FUNC_(sentence/column:String, search_word:String)

- @Input Params: 
   - sentence/column of type String 
   - search_word of type string.
- @Output: An Integer value displaying the total count of occurances.


e.g. `findstroccurance("Hello this is a test sentence","is")`



## Deployment

In order to use and plugin the UDFs, follow the below steps:

1. Download the `hive-custom-udfs-*.jar` onto your system or edge-node.
2. Upload the downloaded jar onto HDFS location. Use the below command:

       $ hadoop fs -copyFromLocal hive-custom-udfs-*.jar <path of your hdfs directory>
       
3. Login to Hive SHELL and add the jar to the Hive Classpath and define a function, as below:
        
       $ beeline -u jdbc:hive2://localhost:10000
       hive> create function findstroccurance as 'org.apache.hive.custom.udfs.text.FindStrOccurance' using JAR 'hdfs:///<path of hdfs directory>/hive-custom-udfs-*.jar';

    - The name of the function is: findstroccurance
    - The function Java class is the class path: org.apache.hive.custom.udfs.text.FindStrOccurance
    - The HDFS path: It can be any location in HDFS. e.g. /user/cloudera/udfs

4. Use the function in hive
 
       hive> SELECT findstroccurance("Hello this is a test sentence","is");

This results 2 as there are two `is` in the sentence.

## Snapshots

- Deployment of the Jar to class path:
