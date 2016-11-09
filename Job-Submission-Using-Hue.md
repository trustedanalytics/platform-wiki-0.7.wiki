### JAR File Submission for Spark Job Execution on CDH using Hue

 1. Open Hue - https://hue.YOUR_TAP_DOMAIN, or click on the **View in Hue** button for a dataset in the TAP Console **Data Catalog**.
 1. Upload a JAR file containing the Spark job and potential input files, using Hue's File Browser (right half of top menu bar).
 1. Copy **paths** to uploaded JAR and input files.
 1. Click on **Query Editors** in top left corner.
 1. Choose **Job Designer**.
 1. Create a new job by selecting **Java** in **New Action Menu** visible on the right.
 1. Fill the **Name** and **Description** fields as desired.
 1. Put your JAR location into **Jar path** field.
 1. Put the class to be executed to **Main class**.
 1. Fill in **Args** and **Java opts** as needed.
 1. Add **Job properties**, **Files**, and **Archives** (JAR dependencies) if needed.
 1. Click on **Save** button at the bottom of the page to save your job design.
 1. Click on **Submit** button to schedule the job.
 1. Confirm the submission.
 1. You should be automatically redirected to the job execution tracking page
