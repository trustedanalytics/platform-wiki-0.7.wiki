To start using the TAP Analytics Toolkit (AT), you'll need to create a new Jupyter notebook instance and create a set of credentials to connect to AT. The following steps will guide you through this process.

## Creating a Jupyter Notebook Instance

1. From the >Home page, select **>Data Science** from the main menu, then select **>Jupyter**.
 
2. Click inside form field labeled “Instance Name” and assign a name to your instance. 
 
3. Select the button **>Create new Jupyter instance** to create a new instance.  _The button is not available until a name has been provided in the available form field_. 

Your new Jupyter instance will now be listed on the **>Data Science >Jupyter** page.

## Working with the Analytics Toolkit from a Jupyter Notebook

1.	Creating a Credentials file: The first time you attempt to use the Analytics Toolkit from a Jupyter Notebook you will need to create your user credentials file.  The following notebook is provided as an example notebook during the creation of your new instance:
https://github.com/trustedanalytics/jupyter-default-notebooks/blob/master/notebooks/examples/atk/create-credentials.ipynb
This will generate a file named `myuser-cred.creds`
Use the credential file in subsequent scripts to connect to the Analytics Toolkit from Jupyter Notebooks.
