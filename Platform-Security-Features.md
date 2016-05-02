## Overview
TAP is a big data analytics platform that is designed with security from the ground up. The Trusted Analytics Platform is to be “Trusted” from two aspects: as a “trusted platform” that provides strong security mechanisms and simplifies their use and as an enabler of “trusted analytics” preserving the confidentiality and privacy of data while it is analyzed. The mechanisms of trust that we aim to embody in TAP is based on principles of layered defense implemented with proven success in trusted operating systems and cloud security.  

The architecture centers around two core components – Cloudera Hadoop (CDH) and Cloud Foundry (CF). TAP is trying to integrate those two in most seamless possible way. The rest of elements build upon or provide services for them in the following way:

- **Amazon Web Services (AWS) or OpenStack** - an Infrastructure as a Service (IaaS) layer that’s needed to operate CDH and CF. It provides API for VM creation, storage and network machinery. 
- **Deployment Automation** – a set of tools and configuration scripts that help deploy the whole system, including end-user applications, on a target environment.
- **Cloudera Distribution of Hadoop (CDH)** – Big Data software stack.
- **Cloud Foundry (CF)** – platform for developing and hosting cloud applications.
- **TAP Integrated and Custom-Built Services** – This layer is comprised of different types of services that users can utilize to create applications. These services represent a myriad of components types including primitive open-source services, like MySQL or Redis, in-house developed components, like Data Catalog, Data Acquisition Service, as well as third-party developed systems, like Arcadia.
- **End-User Applications** – This layer demonstrates that application developers can build their own custom application on top of TAP stack by leveraging the platform services.

## Security Mechanisms
From the perspective of platform security, this translates to several well-defined mechanisms to protect application as well as data:     
- **Authentication**: TAP inherits and extends the authentication mechanisms enabled in CloudFoundry (CF) by integrating them with the authentication mechanisms in Hadoop. While CF uses [OAuth 2.0](http://oauth.net/2/), Hadoop uses [Kerberos](http://web.mit.edu/kerberos/). TAP integrates the two using [Apache Kerby](https://directory.apache.org/kerby/), which allows a CF application to authenticate a user via OAuth 2.0 and convert the OAuth token into a service ticket that is accepted by Kerberos. As a result, the user gets a single-sign on experience across the data and application layers.    

- **Authorization**: TAP delegates authorization to CF and the individual data components. More details are included below.
- **Isolation**: TAP uses [Warden containers](https://docs.cloudfoundry.org/concepts/architecture/warden.html) in CF to enforce application isolation. TAP enables isolation of data sets by limiting visibility to users on the basis of their parent organization and the scope of their access. TAP uses a combination of OAuth tokens and the metadata of a data set (indicating scope of access) to make this determination.   

From the perspective of data and analytics security, this translates to some additional concerns:
- **Confidentiality**: TAP protects the confidentiality of data by enabling encryption with performance parity, which allows all data at rest and in motion to be encrypted at all times without loss of application performance. TAP users can configure Hadoop transparent data encryption. With transparent encryption, data read from and written the Hadoop file system (HDFS) directories is transparently encrypted and decrypted without requiring changes to user application code. More details can be found at the [Hadoop documentation page](https://hadoop.apache.org/docs/current/hadoop-project-dist/hadoop-hdfs/TransparentEncryption.html).
- **Privacy**: Privacy-preserving transactions across deployments is considered on the roadmap.

## User Management
TAP uses CF’s [User Account and Authentication server (UAA)] (https://docs.cloudfoundry.org/concepts/architecture/uaa.html) to authenticate users and inherits CF’s access control system in which users are assigned to a specific organization and space and can have various roles in this organizational units.

- Organization: An organization is a development account that an individual or multiple collaborators can own and use. All collaborators access an org with user accounts. Collaborators in an org share a resource quota plan, applications, services availability, and custom domains.
- Space: Every application and service is scoped to a space. Each org contains at least one space. A space provides users with access to a shared location for application development, deployment, and maintenance. Each space role applies only to a particular space.

### Roles and Permissions
A user can have one or more roles. The combination of these roles defines the user’s overall permissions in the org and within specific spaces in that organization.
The organization-level roles include the Org Manager, Org Auditor and Billing Manager. The space-level roles include the Space Manager, Space Auditor and Space Developer. The description of these roles and their associated permissions can be found [here](https://docs.cloudfoundry.org/concepts/roles.html).

### User Registration Process
To register a new user, an administrator sends an email with invitation to create a user account and new organization. The registration process starts with generating a Security Code and storing it in a Security Codes Database (a Redis database). Then the [User Management service] (https://github.com/trustedanalytics/user-management) sends an invitation a URL with the Security Code using external SMTP Service. Invited user use the provided URL to access the registration form.

## Audits and Logs
The TAP platform provides auditing capabilities on multiple levels.
### Cloud level
The underlying TAP IaaS providers, such as AWS and OpenStack, support auditing and logging capabilities. They allow logging each change in the underlying infrastructure. More details can be found on their respective sites:
- [AWS auditing] (https://aws.amazon.com/cloudtrail/)
- [OpenStack auditing] (https://www.openstack.org/summit/openstack-summit-atlanta-2014/session-videos/presentation/an-overview-of-cloud-auditing-support-for-openstack)

### Infrastructure level
BOSH, the daemon handling infrastructure changes in the platform, provides a history of all of the changes done to Cloud Foundry components. It shows the detailed changesets made to the platform along with a debug log of the process. More information is available in the [provided documentation](https://bosh.io/docs/sysadmin-commands.html#tasks).

### Application level
Cloud Foundry allows the operator to access two main streams from an application - events and logs. Logs are provided by the application itself, reporting on its inner workings, while events are provided by the platform and include events such as application restarts. More information is available in the [CF documentation](https://docs.cloudfoundry.org/devguide/deploy-apps/troubleshoot-app-health.html).
Cloudera offers two types of logs - one for the management services and the second for Hadoop services running on it. Documentation for the management part can be found [here](http://www.cloudera.com/documentation/archive/manager/4-x/4-7-1/Cloudera-Manager-Diagnostics-Guide/cmdg_logs.html), while the Hadoop services log is documented [here](http://www.cloudera.com/documentation/archive/manager/4-x/4-6-1/Cloudera-Manager-Diagnostics-Guide/cmdg_view_server_and_agent_logs.html).

Additionally TAP utilizes the [LogSearch](http://www.logsearch.io/) stack to expose the infrastructure and application level logs via [Kibana](https://www.elastic.co/products/kibana); an easy to use web interface that enables browsing, filtering and charting of logs. Currently, CF logs are exposed within the LogSearch and Kibana integrations. The integration supports SSO to enable users to log into the web interface using their TAP account credentials and enforce their roles access rights.