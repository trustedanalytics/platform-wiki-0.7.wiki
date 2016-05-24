Apache Spark is a general engine for cluster scale computing.  It provides API's for multiple
languages including Python, Scala, and SQL.

## Getting Started with Spark

The easiest way to get started with Spark on TAP is within a Jupyter notebook.

1. First, [create a Jupyter notebook](Creating-a-Jupyter-Notebook-Instance).

1. Open Jupyter and navigate to **examples/spark/README.ipynb**

![Accessing Readme files](https://github.com/trustedanalytics/platform-wiki/raw/master/wikiImages/SparkScreen1.png)

The README notebook demonstrates how to create a SparkContext and some simple Spark code.
The other example notebooks show how to use Spark dataframes, RDD's, streaming, SQL, and
machine learning with KMeans and Linear Regression.

![Readme files in Jupyter Sample](https://github.com/trustedanalytics/platform-wiki/raw/master/wikiImages/SparkScreen2.png)

More information about Spark is available on the [Spark website](http://spark.apache.org/)

###Accessing a Terminal from Jupyter
- From the Jupyter dashboard select the button **>New** Located in the upper right.

![Accessing a Terminal from Jupyter](https://github.com/trustedanalytics/platform-wiki/raw/master/wikiImages/SparkScreen3.jpg) 

- Select **>Terminal** from the sub menu to open a new terminal within Jupyter. 

![Jupyter Terminal](https://github.com/trustedanalytics/platform-wiki/raw/master/wikiImages/SparkScreen4.jpg) 

Within the terminal Spark commands are available, e.g. spark-shell, spark-submit.