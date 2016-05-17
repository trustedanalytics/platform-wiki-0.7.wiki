> [Wiki home](https://github.com/trustedanalytics/platform-wiki/wiki) > [Apache Gearpump](https://github.com/trustedanalytics/platform-wiki/wiki/Apache-Gearpump)

To deploy application on Apache Gearpump, first of all you have to [create an instance of this service](https://github.com/trustedanalytics/platform-wiki/wiki/Create-Apache-Gearpump-instance-on-TAP). If you have one, go to **Data Science > Apache Gearpump** tab. Then choose "Deploy application" next to your instance.

![Create Apache Gearpump instance on TAP](https://github.com/trustedanalytics/platform-wiki/wiki/wikiImages/apache-gearpump-deploy-app-1.png)

Now, choose your application jar file. You can also add a config file (optional).

![Create Apache Gearpump instance on TAP](https://github.com/trustedanalytics/platform-wiki/wiki/wikiImages/apache-gearpump-deploy-app-2.png)

To bind TAP selected instances to your application, check the boxes next to names of service instances (optional).

In the section below there's a field with services data which will be send to your application.

![Create Apache Gearpump instance on TAP](https://github.com/trustedanalytics/platform-wiki/wiki/wikiImages/apache-gearpump-deploy-app-3.png)

You can also add some extra parameters for your application like kafka topic name.

![Create Apache Gearpump instance on TAP](https://github.com/trustedanalytics/platform-wiki/wiki/wikiImages/apache-gearpump-deploy-app-4.png)

When deploy was successful, go to previous screen and select "Go to dashboard".

![Create Apache Gearpump instance on TAP](https://github.com/trustedanalytics/platform-wiki/wiki/wikiImages/apache-gearpump-deploy-app-5.png)

Now go to "Applications". You will see your application on a list.

![Create Apache Gearpump instance on TAP](https://github.com/trustedanalytics/platform-wiki/wiki/wikiImages/apache-gearpump-deploy-app-6.png)

[Now see the example flow](https://github.com/trustedanalytics/platform-wiki/wiki/Example-ingestion-using-Apache-Gearpump).