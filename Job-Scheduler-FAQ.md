
## **Has Job scheduler been tested for external Postgres database in AWS?**

There should be no difference where database is running as long as it is routable/addressable from platform. In other words if postgres is reachable
via network from TAP, it should work.

## How does the security mechanism work for Job Scheduler?
Submitting jobs happens on behalf of the TAP user and therefore identity is passed to whatever action oozie is performing. Same apply for
the permissions needed to run actions, depending on particular action user permissions are verified and if they are sufficient then action
is performed. Please note that not all permissions can be verified during job submitting phase and therefore you might run into insufficient
permissions problem during runtime. 

In particular, job configuration files and imported files are kept in organization directory on HDFS, so you need to have read/write access to organization. 

Jobs are scheduled on yarn queue dedicated for particular organization on behalf of the user that submitted job. Oozie server has no
concept of multi tenancy and therefore we maintain list of jobs that were submitted for particular organization to be able to display them
in UI. Perhaps we can integrated more closely with resource manager to retrieve this information and our custom mapping won’t be needed
in the future.

## Is there any alert mechanism in case of job incompletion or failure?
Currently we don’t have any alerts, we retrieve status of particular jobs and display it in the UI. However adding custom actions for error handling
should be possible because oozie supports them. 
