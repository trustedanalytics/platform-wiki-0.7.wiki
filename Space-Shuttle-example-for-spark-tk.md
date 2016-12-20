# Deploying Space Shuttle example to TAP
This page describes the steps for deploying the Analytics Toolkit version of the space-shuttle-demo application to TAP. Most of the major steps have sub-steps. The link to the GitHub repository for this example is [located here](https://github.com/trustedanalytics/space-shuttle-demo).

| Steps | Summary |
| ----- | ------- |
| 0 | Prerequisites |
| 1 | Clone or Download the GitHub repository |  
| 2 | Uploading training data set to HDFS |  
| 3 | Creating the Jupyter instance and uploading Space Shuttle notebook |  
| 4 | Connecting to TAP Analytics Toolkit server and generating the model |  
| 5 | Creating the scoring engine |  
| 6 | Creating instances of additional services (InfluxDB, Zookeeper, and Gateway) |  
| 7 | Building and uploading the central app |  
| 8 | Sending data to Gateway and Kafka |  


# Step 0: Prerequisites  
The following prerequisites are needed to successfully complete this example:
- An IDE environment such as IntelliJ IDE Community Edition (or Eclipse)
- Oracle JDK  1.8
- Apache maven
- Cloud Foundry CLI  

See the [*Sample environment variables for Windows*](#environment_windows) information at the end of this page when using Windows.

# Step 1: Clone or Download GitHub repository  
Clone/download [this GitHub repository](https://github.com/trustedanalytics/space-shuttle-demo) to your local system.
>New to GitHub?  Cloning instructions are  [located here](https://help.github.com/articles/cloning-a-repository/).


# Step 2: Uploading training data set to HDFS  

A. Login to the TAP console and select the organization and space to work in from the drop-down menus in the upper right of the TAP console. 

B. Navigate to **Data catalog > Submit Transfer**.

C. Select the **input type: Local path**.

D. Find and select the sample training data file, which can be found here: `space-shuttle-demo-master/sparktkmodelgenerator/train-data.csv`

E. Enter a data set title in the **Title** field.

F. Choose a **Category** if you want to help you keep things organized going forward. (**Other** is the default.)

G. Click the **Upload** button.

H. When the upload is completed, click **OK** in the dialog box. Then click the **Data catalog > Data sets** tab. Your data set is listed.

I. Click on the name of the data set to see detailed information. (You will need the URI to the data set later.) 


