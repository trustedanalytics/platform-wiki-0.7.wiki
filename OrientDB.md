## Working with data using OrientDB a graph database

### Export data from analytics toolKit (ATK) to OrientDB database

1. Create an instance of OrientDB and an instance of Analytics Toolkit from the **>Services >Marketplace**.  See [Creating a service instance](Creating-a-Service-Instance).

2. Bind your Analytics Toolkit instance with your OrientDB instance.  See [Binding Services](Binding-Services) to discover how to bind two instances.   

3. Use Jupyter notebook to export data from Analytics Toolkit to Orient DB.  See [Creating a Jupyter Notebook](Creating-a-jupyter-notebook).

### Export the graph to OrientDB database

Export to OrientDB API creates OrientDB database with the provided name and exports the ATK graph to it. It returns statistics for the exported data. 

    graph.export_to_orientdb(“DatabaseName”)

### Import data form OrientDB database to ATK

    Importedgraph = ta.Graph(ta.OrientDBGraph(“DatabaseName”)
    inspect the imported graph data
    Importedgraph.vertices['input'].inspect()
    importedgraph.vertices['input'].inspect()
    importedgraph.edges['input'].inspect() 


### Example: Export data from Analytics toolkit (ATK) in parquet graph format and import it back to ATK as a new parquet graph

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

### Create Parquet graph using the given schema and datasets
    graph = ta.Graph()
    graph.define_vertex_type('viewer')
    graph.define_vertex_type('film')
    graph.define_edge_type('rating', 'viewer', 'film')
    graph.vertices['viewer'].add_vertices(frame, 'viewer', ['profile'])
    graph.vertices['film'].add_vertices(frame, 'movie')
    graph.edges['rating'].add_edges(frame, 'viewer', 'movie', ['rating'])

### Inspect the graph data 
    graph.vertices['viewer'].inspect()
    graph.vertices['film'].inspect()
    graph.edges['rating'].inspect()

### Export the graph to OrientDB database

Export to OrientDB API creates OrientDB database with the provided name and exports the ATK graph to it. It returns statistics for the exported data. 

    graph.export_to_orientdb(“DatabaseName”)

### Import data form OrientDB database to ATK in parquet graph format

    Importedgraph = ta.Graph(ta.OrientDBGraph(“DatabaseName”)
    inspect the imported graph data
    Importedgraph.vertices['viewer'].inspect()
    importedgraph.vertices['film'].inspect()
    importedgraph.edges['rating'].inspect()

## Accessing the OrientDB Dashboard
### Opening OrientDB studio from TAP
#### How to deploy OrientDB-dashboard application manually on TAP

1. Setup your environment to run Cloud Foundry commands (CF) on your machine:
    Install CloudFoundry Cli package from https://github.com/cloudfoundry/cli/releases however on RedHat/CentOS you can run these commands instead:

        wget --content-disposition https://cli.run.pivotal.io/stable?release=redhat64

    This downloads the pre-packaged RPM to your local machine.

    Now run the command to install this package.

        sudo yum install <path to the cf_cli RPM>

    To test your "cf-cli" installation please run "cf" command and ensure the usage message is printed.

2. Deploy OrientDB-dashboard application on TAP

    Create a new directory in your Linux machine

    Download the zip file of OrientDB-dashboard repository from  https://github.com/trustedanalytics/orientdb-dashboard  in the created directory

    Unzip it and delete the original zip file or move it to another location

    Edit the manifest file, where you can change “orientdb-dashboard” application name and edit the name of your previously created instance of OrientDB service.

    Push your app with the code from your branch 
        
        `“cf push -f <PATH_TO_MANIFEST_FILE>”`

2. To access your OrientDB-dashboard application:

    From the Console User Interface > select, the Applications page, search an application name “orientdb-dashboard” > select the URL in your application row to access OrientDB studio webpage.

    From the TAP Console User Interface select **>Applications** from the main menu, search for an application named “orientdb-dashboard.” 

    Select the **URL** in your application row to access OrientDB studio webpage.

### Opening an existing OrientDB database

1. From OrientDB studio webpage select the database name from the drop-down menu.
![Opening OrientDB Dashboard](https://github.com/trustedanalytics/platform-wiki/raw/master/wikiImages/OrientDB_Screen1.png)
1. Enter the user credentials. The default username is “admin” and password is “admin”, or the root user name and password are predefined in the database configuration file. User credentials can be changed once you open the database.

### Changing user credentials, creating users and roles for OrientDB from OrientDB studio

From the OrientDB studio page, open the database with default credentials select **>Security** from the top menu, then the default users roles and roles can be modified. New users and roles can be added.
![Opening OrientDB Dashboard](https://github.com/trustedanalytics/platform-wiki/raw/master/wikiImages/OrientDB_Screen2.png)

More details for OrientDB studio can be found in http://orientdb.com/docs/2.0/orientdb-studio.wiki/Home-page.html



    
