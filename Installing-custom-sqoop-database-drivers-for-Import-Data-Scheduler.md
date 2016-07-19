Initially Import Data Scheduler is configured with Postgresql.

Installing MySQL, Oracle and Teradata requires execution of manual procedure.

1. Check for enabled databases (optional step)

  `$ cf target -o trustedanalytics -s platform`

  `$ cf env workflow-scheduler|grep SQOOP_DATABASE`

  `SQOOP_DATABASE_MYSQL: false`

  `SQOOP_DATABASE_ORACLE: false`

  `SQOOP_DATABASE_POSTGRESQL: true`

  `SQOOP_DATABASE_TERADATA: false`

2. Download drivers - please refer to following list of databases with required files
 *  Oracle: ojdbc6.jar  [Oracle website](http://www.oracle.com/technetwork/apps-tech/jdbc-112010-090769.html)
 *  Teradata: terajdbc4.jar, tdgssconfig.jar [Teradata website](https://downloads.teradata.com/download/connectivity/jdbc-driver)
 *  Mysql: mysql-connector-java-5.1.6.jar [Mysql website](https://dev.mysql.com/downloads/connector/j/)
3. (Kerberos env only) Get the hdfs superuser keytab (can be obtained from env of auth-gateway or hdfs-broker - it's base64 encoded)
 * `$ cf target -o trustedanalytics -s platform`
 * `$ cf env auth-gateway|grep HDFS_KEYTAB| awk '{print $2}' |base64 --decode > authgateway.keytab`
4. Upload your driver and keytab files to cdh-master-2

   `$scp *.jar cdh-jumpbox:`

   `$ssh cdh-jumpbox`

   `$sudo scp *.jar ec2-user@cdh-master-2:`
5. Ssh into cdh-master-2

   `$sudo ssh ec2-user@cdh-master-2`
6. (No-kerberos env only) Move driver files to accessible location

    `$mkdir /tmp/sqoop_drivers`

    `$mv *.jar /tmp/sqoop_drivers`
6. Obtain hdfs superuser identity
  * For environments with Kerberos

    `$ kinit -kt authgateway.keytab authgateway/sys`
  * Without Kerberos

    `$sudo bash`

    `$su hdfs`

    `$cd /tmp/sqoop_drivers`
7. Put drivers on hdfs directory /user/oozie/share/lib/ using command 

  `$ hadoop fs -put *.jar /user/oozie/share/lib`

8. Restart Oozie in Cloudera Manager

9. Enable database in workflow-scheduler app

  `$ cf set-env workflow-scheduler SQOOP_DATABASE_MYSQL true`

  `Setting env variable 'SQOOP_DATABASE_MYSQL' to 'true' for app workflow-scheduler in org trustedanalytics / space platform as admin...`

  `OK`

  `TIP: Use 'cf restage' to ensure your env variable changes take effect`

  `$ cf restage workflow-scheduler`
 