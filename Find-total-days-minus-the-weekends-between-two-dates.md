      Plugin Name : DateDiffminusWeekends
      Java Class  : org.apache.hive.custom.udfs.dates.DateDiffminusWeekends
      Status      : Active
      Version     : v1.0.0
      Author      : Rishu Shrivastava
      Last Updated: August 29, 2020
      
## DOWNLOAD

Download the custom UDF jar from [here](https://hive-custom-udfs.s3.amazonaws.com/v1.0.0/target/hive-custom-udfs-1.0.0.jar).

## DESCRIPTION

The `DateDiffminusWeekends` is the custom UDFs that finds the difference (in days) between two dates excluding the weekends. This is a spin-off of the original `datediff` user-defined function in hive, which doesn't exclude the weekends from the [datediff](https://cwiki.apache.org/confluence/display/Hive/LanguageManual+UDF#LanguageManualUDF-DateFunctions).

For e.g. 
- Total number of days between: 29-Aug-2020 and 22-Aug-2020 is: 8
- Total number of days between: 29-Aug-2020 and 22-Aug-2020 minus the weekends (working days) is: 5

The UDF function returns 5 as its output.


## USAGE

    _FUNC_(ToDate:String, FromDate:String)

- @Input Params: 
   - ToDate: Date in the format `yyyy-MM-dd`
   - FromDate: Date in the format `yyyy-MM-dd`
- @Output: An Integer showing the date difference.


e.g. `datediff_minusweekend('2020-08-28','2020-08-23')`

**Note:**
 - The format of the date should be in `yyyy-MM-dd` format. e.g. `2020-01-01` or `2020-05-12`. Throws `null` if a different format is found.
 - The ToDate **must be greater or equal** to the FromDate. The UDF will result in `null` if the ToDate is less than the From Date.


## DEPLOYMENT

In order to use and plugin the UDFs, follow the below steps:

1. Download the `hive-custom-udfs-*.jar` onto your system or edge-node.
2. Upload the downloaded jar onto HDFS location. Use the below command:

       $ hadoop fs -copyFromLocal hive-custom-udfs-*.jar <path of your hdfs directory>
       
3. Login to Hive SHELL and add the jar to the Hive Classpath and define a function, as below:
        
       $ beeline -u jdbc:hive2://localhost:10000
       hive> create function datediff_minusweekend as 'org.apache.hive.custom.udfs.dates.DateDiffminusWeekends' using JAR 'hdfs:///<path of hdfs directory>/hive-custom-udfs-*.jar';

    - The name of the function is: datediff_minusweekend
    - The function Java class is the class path: org.apache.hive.custom.udfs.text.DateDiffminusWeekends
    - The HDFS path: It can be any location in HDFS. e.g. /user/cloudera/udfs

4. Use the function in hive
 
       hive> SELECT datediff_minusweekend('2020-08-29','2020-08-23');

This results as 5, which is the total number of weekdays between the dates provided.


## SNAPSHOTS

- Deployment of the Jar to class path:

![Plug2-ss1](https://github-images-repository.s3.amazonaws.com/custom_hive_udfs/plug2-ss1.png)

- Hive Function Execution:

![Plug2-ss2](https://github-images-repository.s3.amazonaws.com/custom_hive_udfs/plug2-ss2.png)

- Hive Function Execution on a database table:

![Plug2-ss3](https://github-images-repository.s3.amazonaws.com/custom_hive_udfs/plug2-ss3.png)