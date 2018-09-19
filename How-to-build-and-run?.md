# Building
## Build tools
All components are built with Java 8 and [Apache Maven](http://maven.apache.org/), version `3.3.9` or newer. 

Make sure that your Maven is configured to use Java 8 by configuring the `JAVA_HOME` env to point to the correct Java JDK.
## Compiling and Packaging
To build all components, run the following command from the root directory of the project:
```
$ mvn clean install
```
The deployable result from building components is a WAR file, located at `com.sap.cloud.lm.sl.cf.web/target/com.sap.cloud.lm.sl.cf.web-<version>.war`. 

Additionally, there is certain preprocessing of the [manifest.yml](https://github.com/cloudfoundry-incubator/multiapps-controller/blob/master/com.sap.cloud.lm.sl.cf.web/manifests/manifest.yml) that creates a version of the manifest with information about the newly built deploy-service such as version and path to the built WAR file. 

This manifest is located at `com.sap.cloud.lm.sl.cf.web/target/manifests/manifest.yml`.

# Configuration
The CF Multiapps Controller is deployed as a standard application in [Cloud Foundry](https://www.cloudfoundry.org/). So first you have to get access to a [Cloud Foundry](https://www.cloudfoundry.org/) instance, then login to the CF API and target a org and space, where the CF deploy service applicaiton is to be deployed.

## Manifest.xml
The [manifest.xml](https://github.com/cloudfoundry-incubator/multiapps-controller/blob/master/com.sap.cloud.lm.sl.cf.web/manifests/manifest.yml) located at `com.sap.cloud.lm.sl.cf.web/target/manifests/manifest.yml` is used to configure the deployment of the Multiapps Controller to the Cloud Foundry. 

### CF API Endpoint (Mandatory)
Edit the [XS_TARGET_URL](https://github.com/cloudfoundry-incubator/multiapps-controller/blob/master/com.sap.cloud.lm.sl.cf.web/manifests/manifest.yml#L15) entry to ensure you have the correct CF API for your Cloud Foundry instance.

### Host (Optional)
The [host](https://github.com/cloudfoundry-incubator/multiapps-controller/blob/master/com.sap.cloud.lm.sl.cf.web/manifests/manifest.yml#L4) entry can be changed to define a different host name for the application.

### Memory (Optional)
By default the CF Multiapps Controller runs with 1024MB of [memory](https://github.com/cloudfoundry-incubator/multiapps-controller/blob/master/com.sap.cloud.lm.sl.cf.web/manifests/manifest.yml#L5). This setting can be further tuned depending on the expected load. If you set the memory to too low the application might fail to start due to JVM heap memory shortage.

### Instances (Optional)
The CF Multiapps Controller can also seamlessly scale by number of [instances](https://github.com/cloudfoundry-incubator/multiapps-controller/blob/master/com.sap.cloud.lm.sl.cf.web/manifests/manifest.yml#L6). The default number of instances is set to 1 to avoid consuming too much resources.

# Deploying
## Creating required services
In order to function the CF Multiapps Controller requires a PostgreSQL service instance for persistence. If using the SAP Cloud Platform the following command should be run to create the service:
```
$ cf cs postgresql v9.6-dev deploy-service-database
```

Other platforms might have different names and plans for the PostgreSQL service.

## Push the application 
Push the CF Multiapps Controller application to Cloud Foundry by running the following command from the `com.sap.cloud.lm.sl.cf.web` directory:
```
$ cf push -f target/manifests/manifest.yml
```
After the push operation completes then the CF Multiapps Controller should be up and running.
## Usage via CF MTA plugin
In order to use the CF MTA deploy service you should install the [CF MTA plugin](https://github.com/cloudfoundry-incubator/multiapps-cli-plugin), so follow the instructions in the [Download and installation](https://github.com/cloudfoundry-incubator/multiapps-cli-plugin#download-and-installation) section there. For the set of supported operations and examples refer to the [Usage](https://github.com/cloudfoundry-incubator/multiapps-cli-plugin#usage) section.

If using a different [host](https://github.com/cloudfoundry-incubator/multiapps-controller/blob/master/com.sap.cloud.lm.sl.cf.web/manifests/manifest.yml#L4) than the default for your CF Multiapps Controller either set the following env `DEPLOY_SERVICE_URL=<deploy-service-app-url>` or run CF MTA plugin commands with `-u <deploy-service-app-url>` so that they are executed against your instance(s) of the Multiapps Controller.

You could use a modified [spring-music](https://github.com/nvvalchev/spring-music) application, which is extended and adapted to the MTA model to test your newly deployed Multiapps Controller.