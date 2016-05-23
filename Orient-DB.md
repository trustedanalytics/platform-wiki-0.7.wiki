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

### The Datasets 

    schema = [('viewer', str), ('profile', ta.int32), ('movie', str), ('rating', ta.int32)]
    data1 = [['fred',0,'Croods',5],
              ['fred',0,'Jurassic Park',5],
              ['fred',0,'2001',2],
              ['fred',0,'Ice Age',4],
              ['wilma',0,'Jurassic Park',3],
              ['wilma',0,'2001',5],
              ['wilma',0,'Ice Age',4],
              ['pebbles',1,'Croods',4],
              ['pebbles',1,'Land Before Time',3],
             ['pebbles',1,'Ice Age',5]]
    data2 = [['betty',0,'Croods',5],
              ['betty',0,'Jurassic Park',3],
              ['betty',0,'Land Before Time',4],
              ['betty',0,'Ice Age',3],
              ['barney',0,'Croods',5],
              ['barney',0,'Jurassic Park',5],
              ['barney',0,'Land Before Time',3],
              ['barney',0,'Ice Age',5],
              ['bamm bamm',1,'Croods',5],
     ['bamm bamm',1,'Land Before Time',3]]
    frame = ta.Frame(ta.UploadRows(data1, schema))
    frame2 = ta.Frame(ta.UploadRows(data2, schema))


