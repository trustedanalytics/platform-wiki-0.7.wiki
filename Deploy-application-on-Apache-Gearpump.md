> [Wiki home](https://github.com/trustedanalytics/platform-wiki/wiki) > [Apache Gearpump](EnableIoT-and-GearPump)

To deploy an application on Apache Gearpump, you must first [create an instance of this service](Create-Apache-Gearpump-instance-on-TAP). Once you have one, navigate to the **Data Science > Apache Gearpump** tab. Then choose "Deploy application" next to your instance.

![Create Apache Gearpump instance on TAP](wikiImages/apache-gearpump-deploy-app-1.png)

Now, choose your application jar file. You can also add a config file (optional).

![Create Apache Gearpump instance on TAP](wikiImages/apache-gearpump-deploy-app-2.png)

To bind required TAP services to your application, check the boxes next to names of the service instances (optional).

In the next section, there is a Resultant Arguments field for services data that will be sent to your application.

![Create Apache Gearpump instance on TAP](wikiImages/apache-gearpump-deploy-app-3.png)

You can also add some extra parameters for your application, like a Kafka topic name, using key-value pairs. Fields for the first pair are displayed by default. Click on **+Add an extra parameter** for each key-value pair you wish to provide, then enter the information for that pair.

![Create Apache Gearpump instance on TAP](wikiImages/apache-gearpump-deploy-app-4.png)

Check the resultant arguments, and when you are satisfied they are correct, click the **Deploy** button to complete deployment.

> IIn general, deployment time depends on your environment and jar size. Deployment can range from less than a minute up to several minutes. For this example, it will typically take less than a minute.

When deployment successfully completes, you are returned to the Apache Gearpump screen. Select **Go to dashboard**.

![Create Apache Gearpump instance on TAP](wikiImages/apache-gearpump-deploy-app-5.png)

When the Dashboard is displayed, navigate to the "Applications" tab. You will see your application on the list.

![Create Apache Gearpump instance on TAP](wikiImages/apache-gearpump-deploy-app-6.png)

[Now let’s look at the example flow](Example-ingestion-using-Apache-Gearpump).
