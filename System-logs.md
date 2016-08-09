## CF logs

Beginning from version 0.7 TAP deployment will include logsearch stack, which brings log aggregation solution.  
CloudFoundry will write all logs into remote endpoint, where logs are parsed, and stored in json format.  
User GUI (Kibana) is avalaible through new endpoint named `http://logs.<CF-DOMAIN>`  
  
First time ever user after installation needs to do one more step - configure index pattern.  
Simply follow the wizard, and set index pattern to `logstash-*` and time-field name to `@timestamp`.  
   
![](https://raw.githubusercontent.com/trustedanalytics/platform-wiki/master/wikiImages/ELK-configure.png)  
  

More documentation about Kibana, query language and features can be found here: [https://www.elastic.co/products/kibana](https://www.elastic.co/products/kibana)  
  
Currently (release 0.7) only application's and CloudFoundry's infrastructure logs can be delivered into logsearch.
  
  
## Kibana

Kibana has intuitive inteface with 4 main tabs, search box and timeline switch.  
On each tab user can save his current settings/filters/layout under custom name, as well as can load any already saved configuration.  
  
From timeline box user can set time range and refresh interval for current view.   
![](https://raw.githubusercontent.com/trustedanalytics/platform-wiki/master/wikiImages/ELK-timeline.png)  
  
  
  
We provide a few predefined searches/visualisations/dashboards, so everybody can just load it and use.  
  
For example dashboard 'CF Apps' brings some activity charts and direct log entries aggragated from all apps.  
  
![](https://raw.githubusercontent.com/trustedanalytics/platform-wiki/master/wikiImages/ELK-dash-cf-apps.png)
  
  
  
On Discover tab you can easily select and filter all logs to match your expectations.  

![](https://raw.githubusercontent.com/trustedanalytics/platform-wiki/master/wikiImages/ELK-discover.png)  
  
  

Simply select interesting field on the left column, choose value to add to filters. You can combine many different fields to close up results.  
  
![](https://raw.githubusercontent.com/trustedanalytics/platform-wiki/master/wikiImages/ELK-discover-filters.png)
  
### Sample investigation
To show how Kibana may be used in practice lets tackle real-world problem you may stumble upon in TAP. Sometimes you may be too late with using Cloud Foundry Command Line Interface (CF CLI) log command and all things you wanted to see rolled up. Logs may not available anymore also, eg. because the crashed instance has been already removed. This is due that --recent flag shows just snippet of most recent events. In case when application does not exist anymore, the “cf logs” command is not available for that application. Fortunately all records can be easily seen thanks to Kibana search.

As an example let's consider starting service instance managed by application-broker. Sometimes new service instance (with application underneath) may crash. In this situation Cloud Foundry deletes failed instance automatically. To get information why, we will need Kibana instance.

1. Find out what was the name of the application that failed (in application-broker logs). You can use both CF command line interface or Kibana search tool.
![](https://raw.githubusercontent.com/trustedanalytics/platform-wiki/master/wikiImages/ELK-broker-log.jpg)
2. Set time to look at to recent one (eg. last hour).
3. Filter by name of crashed application.
4. Choose fields to display.
![](https://raw.githubusercontent.com/trustedanalytics/platform-wiki/master/wikiImages/ELK-example-search.jpg)
5. Scroll through the page to locate exception.
![](https://raw.githubusercontent.com/trustedanalytics/platform-wiki/master/wikiImages/ELK-exception-found.jpg)

## CDH logs

All logs from Cloudera Cluster can be viewed through Cloudera Manager WebGUI.  
There is many separate logs for each service, role, etc.  
All aplications running on YARN/SPARK cluster write its logs into HDFS.

For now you can check yarn logs by doing ssh tunel:  
 > ssh -i keyToEnv ec2-user@CDHLauncherIP -D 7181 -L "*:8080:cdh-manager-0:7180"  

(keyToEnv - you need to have ssh key to login at Cloudera nodes. )  
  
Next go to browser network settings (in this example:Mozilla Firefox) - options -> advanced -> network -> settings.  In the tab select *Manual proxy configuration*. Fill SOCKS Host with *localhost*, port *7181*, and check checkbox for *remote DNS* and use SOCKS v5.  
    In your web browser navigate to url: *localhost:8080*. Log in to Cloudera Manager with admin credentials. Click on YARN, on the top tab select Web UI then ResourceManager Web UI. You will be on YARN webUI. Click on running application, select your application, in new window open logs tab. Now you can check your log file.  
  

