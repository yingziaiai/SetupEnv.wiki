fuying@ubuntu2:/opt/BIGDATA/sqoop-1.4.5-cdh5.3.6$ bin/sqoop import --connect jdbc:mysql://ubuntu2:3306/test --username root --password woshiwo --table my_user
Warning: /opt/BIGDATA/sqoop-1.4.5-cdh5.3.6/bin/../../hbase does not exist! HBase imports will fail.
Please set $HBASE_HOME to the root of your HBase installation.
Warning: /opt/BIGDATA/sqoop-1.4.5-cdh5.3.6/bin/../../hcatalog does not exist! HCatalog jobs will fail.
Please set $HCAT_HOME to the root of your HCatalog installation.
Warning: /opt/BIGDATA/sqoop-1.4.5-cdh5.3.6/bin/../../accumulo does not exist! Accumulo imports will fail.
Please set $ACCUMULO_HOME to the root of your Accumulo installation.
Warning: /opt/BIGDATA/sqoop-1.4.5-cdh5.3.6/bin/../../zookeeper does not exist! Accumulo imports will fail.
Please set $ZOOKEEPER_HOME to the root of your Zookeeper installation.
16/11/04 17:17:38 INFO sqoop.Sqoop: Running Sqoop version: 1.4.5-cdh5.3.6
16/11/04 17:17:38 WARN tool.BaseSqoopTool: Setting your password on the command-line is insecure. Consider using -P instead.
16/11/04 17:17:39 INFO manager.MySQLManager: Preparing to use a MySQL streaming resultset.
16/11/04 17:17:39 INFO tool.CodeGenTool: Beginning code generation
16/11/04 17:17:39 INFO manager.SqlManager: Executing SQL statement: SELECT t.* FROM `my_user` AS t LIMIT 1
16/11/04 17:17:39 INFO manager.SqlManager: Executing SQL statement: SELECT t.* FROM `my_user` AS t LIMIT 1
16/11/04 17:17:39 INFO orm.CompilationManager: HADOOP_MAPRED_HOME is /opt/BIGDATA/hadoop-2.5.0-cdh5.3.6
注: /tmp/sqoop-fuying/compile/530781bef1d9cc803f908539ffd7d98b/my_user.java使用或覆盖了已过时的 API。
注: 有关详细信息, 请使用 -Xlint:deprecation 重新编译。
16/11/04 17:17:43 INFO orm.CompilationManager: Writing jar file: /tmp/sqoop-fuying/compile/530781bef1d9cc803f908539ffd7d98b/my_user.jar
16/11/04 17:17:43 WARN manager.MySQLManager: It looks like you are importing from mysql.
16/11/04 17:17:43 WARN manager.MySQLManager: This transfer can be faster! Use the --direct
16/11/04 17:17:43 WARN manager.MySQLManager: option to exercise a MySQL-specific fast path.
16/11/04 17:17:43 INFO manager.MySQLManager: Setting zero DATETIME behavior to convertToNull (mysql)
16/11/04 17:17:43 INFO mapreduce.ImportJobBase: Beginning import of my_user
16/11/04 17:17:43 WARN util.NativeCodeLoader: Unable to load native-hadoop library for your platform... using builtin-java classes where applicable
16/11/04 17:17:43 INFO Configuration.deprecation: mapred.jar is deprecated. Instead, use mapreduce.job.jar
16/11/04 17:17:44 INFO Configuration.deprecation: mapred.map.tasks is deprecated. Instead, use mapreduce.job.maps
16/11/04 17:17:45 INFO client.RMProxy: Connecting to ResourceManager at ubuntu2/10.211.55.12:8032
16/11/04 17:17:47 INFO db.DBInputFormat: Using read commited transaction isolation
16/11/04 17:17:47 INFO db.DataDrivenDBInputFormat: BoundingValsQuery: SELECT MIN(`id`), MAX(`id`) FROM `my_user`
16/11/04 17:17:47 INFO mapreduce.JobSubmitter: number of splits:4
16/11/04 17:17:47 INFO mapreduce.JobSubmitter: Submitting tokens for job: job_1477705386971_0016
16/11/04 17:17:48 INFO impl.YarnClientImpl: Submitted application application_1477705386971_0016
16/11/04 17:17:48 INFO mapreduce.Job: The url to track the job: http://ubuntu2:8088/proxy/application_1477705386971_0016/
16/11/04 17:17:48 INFO mapreduce.Job: Running job: job_1477705386971_0016
16/11/04 17:17:59 INFO mapreduce.Job: Job job_1477705386971_0016 running in uber mode : false
16/11/04 17:17:59 INFO mapreduce.Job:  map 0% reduce 0%
16/11/04 17:18:11 INFO mapreduce.Job:  map 50% reduce 0%
16/11/04 17:18:22 INFO mapreduce.Job:  map 75% reduce 0%
16/11/04 17:18:23 INFO mapreduce.Job:  map 100% reduce 0%
16/11/04 17:18:23 INFO mapreduce.Job: Job job_1477705386971_0016 completed successfully
16/11/04 17:18:23 INFO mapreduce.Job: Counters: 30
	File System Counters
		FILE: Number of bytes read=0
		FILE: Number of bytes written=524000
		FILE: Number of read operations=0
		FILE: Number of large read operations=0
		FILE: Number of write operations=0
		HDFS: Number of bytes read=393
		HDFS: Number of bytes written=61
		HDFS: Number of read operations=16
		HDFS: Number of large read operations=0
		HDFS: Number of write operations=8
	Job Counters 
		Launched map tasks=4
		Other local map tasks=4
		Total time spent by all maps in occupied slots (ms)=37170
		Total time spent by all reduces in occupied slots (ms)=0
		Total time spent by all map tasks (ms)=37170
		Total vcore-seconds taken by all map tasks=37170
		Total megabyte-seconds taken by all map tasks=38062080
	Map-Reduce Framework
		Map input records=6
		Map output records=6
		Input split bytes=393
		Spilled Records=0
		Failed Shuffles=0
		Merged Map outputs=0
		GC time elapsed (ms)=675
		CPU time spent (ms)=6040
		Physical memory (bytes) snapshot=361738240
		Virtual memory (bytes) snapshot=2659934208
		Total committed heap usage (bytes)=95420416
	File Input Format Counters 
		Bytes Read=0
	File Output Format Counters 
		Bytes Written=61
16/11/04 17:18:23 INFO mapreduce.ImportJobBase: Transferred 61 bytes in 38.9556 seconds (1.5659 bytes/sec)
16/11/04 17:18:23 INFO mapreduce.ImportJobBase: Retrieved 6 records.

生成的4个文件位置在ＨＤＦＳ上的路径
/user/fuying/my_user/