TAP platform is delivered with Postgres driver for Sqoop.

Installing MySQL, Oracle and Teradata requires execution of manual procedure.

1. Get the drivers
 *  Oracle: ojdbc6.jar
 *  Teradata: terajdbc4.jar, tdgssconfig.jar
 *  Mysql: mysql-connector-java-5.1.6.jar
2. Get the hdfs superuser keytab (can be obtained from env of auth-gateway or hdfs-broker - it's base64 encoded)
 * `cf env auth-gateway|grep HDFS_KEYTAB| awk '{print }' > |base64 --decode > authgateway.keytab`
3. Upload your driver and keytab files to cdh-master-2
4. Ssh into cdh-master-2
5. `kinit -kt authgateway.keytab authgateway/sys`
6. Put drivers on hdfs directory /user/oozie/share/lib/ using command 
`hadoop fs -put *.jar /user/oozie/share/lib`
 