> [Wiki Home](Home) ▸ **Building TAP from Sources**

> Before you start, make sure that you have the required [ tools ] (Development Environment Setup) installed. You should have completed previous step for infrastructure building ([AWS](https://github.com/ajoskowski/platform-wiki-0.7/wiki/0.7-AWS-Platform-Deployment) or [Openstack](https://github.com/ajoskowski/platform-wiki-0.7/wiki/0.7-Openstack-Platform-Deployment)).

# Building Trusted Analytics Platform artifacts from sources:

1.    Clone [platform-parent](https://github.com/trustedanalytics/platform-parent.git) repository.

1.    Set platform-parent version using command ```git checkout v0.7```

1.    Create a new directory where you will keep the prepared artifacts:

      ```
      mkdir <path>
      ```

1.    Enter ```platform-parent/docker``` directory.

1.    Run following command to create docker image: ```./build_tap.sh build```.

1.    Run docker container by executing: ```./build_tap.sh run PLATFORM_PARENT_PATH ARTIFACTS_OUTPUT_PATH --release-tag=v0.7```. Artifacts will be stored in /artifacts directory on Docker container and in ARTIFACTS_OUTPUT_PATH directory on host machine.

Artifacts should be created and ready to deploy.

### Artifacts deployment:
* Enter ```platform-parent/apployer``` directory.

* Follow instructions included in "Setup" paragraph on this site [here](https://github.com/trustedanalytics/apployer/tree/v0.7#setup)

* Fill the fetcher_config.yml file with values corresponding to your TAP instance.

* If you want to, change values in VARIABLES FOR MANUAL CHANGE section of templates/template_variables.yml.

* Run apployer deploy command like here: ```apployer deploy -p CF_PASSWORD -o CF_ORG_NAME -s CF_SPACE_NAME PLATFORM_PARENT_ARTIFACTS_OUTPUT_PATH/apps/ https://cf-api.{{ CF_DOMAIN }}```