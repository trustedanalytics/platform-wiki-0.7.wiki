> [Wiki Home](Home) ▸ **Building TAP from Sources**

> Before you start, make sure that you have the required [ tools ] (Development Environment Setup) installed. You should have completed previous step for infrastructure building ([AWS](https://github.com/trustedanalytics/platform-wiki-0.7/wiki/0.7-AWS-Platform-Deployment) or [Openstack](https://github.com/trustedanalytics/platform-wiki-0.7/wiki/0.7-Openstack-Platform-Deployment)).   

# Building Trusted Analytics Platform artifacts from sources

> Note: Internet connectivity is required 

### Overview
Instructions included in [AWS](https://github.com/trustedanalytics/platform-wiki-0.7/wiki/0.7-AWS-Platform-Deployment) and [Openstack](https://github.com/trustedanalytics/platform-wiki-0.7/wiki/0.7-Openstack-Platform-Deployment) allow to create platform infrastructure with default application layer dedicated for 0.7 release. 
After edition apps sources or TAP configuration settings application layer on existing TAP environment should be redeployed. [Platform parent](https://github.com/trustedanalytics/platform-parent) is a tool, which builds sources and creates deployable artifacts from TAP applications sources. Rebuilt artifacts can be deployed using [apployer](https://github.com/trustedanalytics/apployer/tree/v0.7.1#Apployer) tool. Apployer is also responsible for TAP configuration settings (e.g. passwords, services ports etc.), so it has to be run after configuration settings changes.

### Rebuilding TAP artifacts
1.    Clone [platform-parent](https://github.com/trustedanalytics/platform-parent.git) repository.
1.    Set platform-parent version using command `git checkout v0.7.1`
1.    Create a new directory where prepared artifacts will be stored:
      ```
      mkdir <ARTIFACTS_OUTPUT_PATH>
      ```
1.    Enter `platform-parent/docker` directory.
1.    Run following command to create docker image: `./build_tap.sh build`.
1.    Run docker container by executing: `./build_tap.sh run PLATFORM_PARENT_PATH ARTIFACTS_OUTPUT_PATH --release-tag=v0.7.1` where: 
```
PLATFORM_PARENT_PATH - path to cloned platform-parent repository
ARTIFACTS_OUTPUT_PATH - path to directory created in point 3
```

Artifacts should be created and ready to deploy.

### Artifacts deployment
At this stage [apployer](https://github.com/trustedanalytics/apployer/tree/v0.7.1#Apployer) tool will be used:
* Enter ```<PLATFORM_PARENT_PATH>/apployer``` directory.

* Follow [setup](https://github.com/trustedanalytics/apployer/tree/v0.7.1#setup) instructions

* Fill the fetcher_config.yml file with values corresponding to your TAP instance.

* If needed change values in VARIABLES FOR MANUAL CHANGE section of templates/template_variables.yml.

* Run apployer deploy command. Example: ```apployer deploy -p CF_PASSWORD -o CF_ORG_NAME -s CF_SPACE_NAME PLATFORM_PARENT_ARTIFACTS_OUTPUT_PATH/apps/ https://cf-api.{{ CF_DOMAIN }}```