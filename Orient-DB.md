## Working with data using OrientDB a graph database

### Export data from analytics toolKit (ATK) to OrientDB database

From the Console User Interface:

1. Create an instance of OrientDB and an instance of Analytics Toolkit from the >Services >Marketplace.  See Creating a service instance INSERT LINK TO CREATING INSTANCE HERE. 

2. Bind your AnalyticsToolkit new instance with your OrientDB new instance.  See Binding services to discover how to bind two instances.  INSERT LINK TO BINDING INSTANCES HERE. 

3. Use Python to export data from Analytics Toolkit to Orient DB.  See example below: 

## Example: Export data from Analytics toolkit (ATK) in parquet graph format and import it back to ATK as a new parquet graph

### Import the analytics toolkit
    import trustedanalytics as ta
    ta.connect(“atk_credentials_file”)



