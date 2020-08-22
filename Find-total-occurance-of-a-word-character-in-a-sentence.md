      Plugin Name : FindStrOccurance
      Java Class  : org.apache.hive.custom.udfs.text.FindStrOccurance
      Status      : Active
      Version     : v1.0.0
      Author      : Rishu Shrivastava
      Last Updated: August 22, 2020
      
## Download

Download the custom UDF jar from [here](https://github.com/rishuatgithub/hive-custom-udfs/wiki/Find-total-occurance-of-a-word-character-in-a-sentence).

## Description

The `FindStrOccurance` is the custom UDFs that counts the total number of matching words in a sentence. This UDF is useful particularly if you are trying to quickly filter out the number of words in a sentence or database columns. 

For e.g. if you are trying to search for number of `#` (hash-tags) in a hive column of tweets, you can use this function to get you the total hash-tag counts.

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

![findstroccurances-1](https://github-images-repository.s3.amazonaws.com/custom_hive_udfs/hive-1.png)

- Hive Function Execution:

![findstroccurances-2](https://github-images-repository.s3.amazonaws.com/custom_hive_udfs/hive-2.png)
