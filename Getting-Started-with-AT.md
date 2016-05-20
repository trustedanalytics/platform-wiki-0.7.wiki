To start using the TAP Analytics Toolkit (AT), you'll need to create a new Jupyter notebook instance and create a set of credentials to connect to AT. The following steps will guide you through this process.

## Creating a Jupyter Notebook Instance

From the >Home page, select **>Data Science** from the main menu, then select **>Jupyter**.

![Creating a Jupyter Instance Step 1](https://github.com/trustedanalytics/platform-wiki/raw/master/wikiImages/CreateJupyterInstance_STEP1.jpg)
 
Click inside form field labeled _Instance Name_ and assign a name to your instance. 

![Creating a Jupyter Instance Step 2](https://github.com/trustedanalytics/platform-wiki/raw/master/wikiImages/CreateJupyterInstance_STEP2.jpg)
 
Select the button **>Create new Jupyter instance** to create a new instance.  _The button is not available until a name has been provided in the available form field_. 

![Creating a Jupyter Instance Step 3](https://github.com/trustedanalytics/platform-wiki/raw/master/wikiImages/CreateJupyterInstance_STEP3.jpg)

Your new Jupyter instance will now be listed on the **>Data Science >Jupyter** page.

## Working with the Analytics Toolkit from a Jupyter Notebook

### Creating a Credentials file:  

1. Create your user credentials file: [Creating a Credentials File Example Notebook](https://github.com/trustedanalytics/jupyter-default-notebooks/blob/master/notebooks/examples/atk/create-credentials.ipynb) _**This step only needs to be taken the first time you attempt to use the Analytics Toolkit or when switching to a new instance of Analytics Toolkit.**_

2. Creating credentials generates a file named `myuser-cred.creds`. This file is necessary when writing scripts to connect to the Analytics Toolkit from Jupyter Notebooks. 

## API Documentation

Please see [TAP ATK API Documentation](http://trustedanalytics.github.io/atk/)
