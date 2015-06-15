# Copying a Feature Class to HDFS
> **There are extra steps if you are using a VM - bolded below**

> This tutorial will take a feature class and export it to HDFS. The opposite direction, moving tables from HDFS to a feature is [here](https://github.com/Esri/gis-tools-for-hadoop/wiki/Getting-the-results-of-a-Hive-query-into-ArcGIS).

1. If you have not already done so, download the Geoprocessing Toolbox and follow the given [Instructions](https://github.com/Esri/geoprocessing-tools-for-hadoop).

2. You will now use tools from the geoprocessing toolbox to move your table to a feature class. We recommend building a model [using model builder](http://help.arcgis.com/en/arcgisdesktop/10.0/pdf/creating-tools-in-modelbuilder-tutorial.pdf). Drag two tools from your toolbox into the model: `Features to JSON` and `Copy to HDFS`. 

    ![](TutorialImages/Image1F2H.png)

3. Start hive in your terminal and add the appropriate jars (similar to the [sample example](https://github.com/Esri/gis-tools-for-hadoop/tree/master/samples/point-in-polygon-aggregation-hive)):
      
        hive
        add jar
            gis-tools-for-hadoop/samples/lib/esri-geometry-api.jar
            gis-tools-for-hadoop/samples/lib/spatial-sdk-hadoop.jar;
      

4. Double click on the `Features to JSON` tool in your model.
    ![](TutorialImages/Image2F2H.png)

    
	|||
	|---------|----------|----------|
	|Input Features (Box 1) :  |	        This is the input feature you would like to send to HDFS|
	|Output JSON (Box 2) :  | 	This is a temporary output you name, end with .json|
	|JSON type (optional) (Box 3) :|  		Choose UNENCLOSED_JSON|
	|Formatted JSON (optional) (Box 4) :  | 	Do not select this option|

    Run this tool.
 >  The JSON type must match the input type as decided in [Step 10 here](https://github.com/Esri/gis-tools-for-hadoop/wiki/Aggregating-CSV-Data-(Spatial-Binning))
5. Open the .json file in a text editor (right click> edit!) you just generated (if you forget where, just double click the tool you ran).

    ![](TutorialImages/Image3F2H.png)

     >    In the file look at the attributes - these will be the attribute names you use when generating your table. In this example we will have "count" and "geometry".

6. Generate an empty table to save your feature class to, in this case the table is named `input_ex`, make sure to create the columns with the names found in Step 5:
        
        DROP TABLE input_ex;

        CREATE EXTERNAL TABLE input_ex(count int, geometry binary)                                         
        ROW FORMAT SERDE 'com.esri.hadoop.hive.serde.JsonSerde'              
        STORED AS INPUTFORMAT 'com.esri.json.hadoop.UnenclosedJsonInputFormat'
        OUTPUTFORMAT 'org.apache.hadoop.hive.ql.io.HiveIgnoreKeyTextOutputFormat';
        

7. In hive type:  `describe formatted table_name;` , where `table_name` is the table you generated in Step 6 (i.e. `describe formatted input_ex;`).

    ![](TutorialImages/Image4F2H.png)

    ![](TutorialImages/Image5F2H.png)

    ![](TutorialImages/Image6F2H.png)

    Double click on the `Copy to HDFS` tool.

    ||Standalone Cluster|VM|
    |---------|----------|------|--|
    |Input local file (Box 1): |	        This is your .json file from your first tool|<- same|
    |HDFS server name ( Box 2):| 	This is your namenode, you can find this information using the `describe formatted` command above|`localhost`  (although write down namenode)|
    |HDFS TCP port number (Box 3)| Accept the default|accept default|
    |HDFS username (Box 4):|  		In the terminal type: `whoami` [exit hive first], or in the describe command under `owner` |same, will be `root` if using hortonworks|
    |HDFS remote file (Box 4):| 	Use everything after and including the single slash from the location (above), and add a file name and .json|<- same|

  **VM Steps**: You need to add your VM as localhost. Follow [these steps](http://helpdeskgeek.com/windows-7/windows-7-hosts-file/) and add the line `127.0.0.1 sandbox.hortonworks.com` to the file and save. ![](TutorialImages/hosts.PNG) If you aren't using Hortonworks - this is the namenode you found for box 1 above. 	
 ![](TutorialImages/VMsteps.PNG)

   Run this tool.

8. In hive your table will now be populated with the features. You can check by doing a simple select statement:
`SELECT * from input_ex limit 2;`