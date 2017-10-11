# SEADTrain Workflow

## Architecture Diagram

<img src="https://github.com/Data-to-Insight-Center/SEADTrain/blob/master/images/workflow.png" width="80%" height="80%" />

## Purpose of SEADTrain
 
Microsoft Azure SEADTrain is to create and evaluate an environment for data analysis that allows students to interact with data. It will extend SEAD’s publishing tool suite to support Azure as a destination and will use a persistent identification framework (PIDs) to reference datasets at varying granularity. The challenge is making this PID-enabled environment user-friendly and scalable, which ensures faster resolution and secure analysis. Such user-friendly environment will also help researchers with different backgrounds to use Microsoft Azure.
 
SEADTrain project publishes data from AirBox devices for the purposes of creating data science learning modules. We assign a PID to each daily feed from one device, generating daily files per device, per day from the raw readings. For further analysis, this data needs to be queried and subset for specific time ranges. 
 
## Overview of SEADTrain
 
SEADTrain includes three subsystems for data collection, publishing and analysis.
 
### Data Collection Subsystem
It retrieves raw sensor data from the MQTT queue, chunks them by day and by device (each file has daily data for each device) into a separate data file that is formatted as  a pipe-delimited text file.
 
Copy the particular data file into another directory which needs to be published by the SEAD workflow.

### Publishing Subsystem
SEAD Client checks the directory regularly for new files.  If any new files are found, it will split them and publish through SEAD publishing service Curbee. It gives output of daily feed as one Research Object (RO) ("each RO is an aggregation of daily data for each device").

ROs are published as BLOBs on Azure and PIDs are assigned to each file using IU SEAD cloud with the help of RPID testbed. 

### Analysis Subsystem
Instructor queries SEAD IU Cloud and gets a list of PIDs

Students in Azure retrieve data by PIDs from BLOB store and do the analysis

Each student has a preinstalled VM. We are giving a list of PIDs and going to ask to proceed with retrieving data and analyzing that using azure analysis tool called power bi.

## SEADTrain Workflow Steps

1. Download airbox sensor data as a raw data in our D2I-DEV VM 
    * Log- in to the D2I-DEV VM using your credentials (ssh seadtrn@d2i-dev.d2i.indiana.edu)
    * Check whether the instance is running.
 
        You can check that using below command

        **_ps –ef|grep mqtt_**


        If not follow these steps.

        **_cd mqtt-client/_**

        **_nohup ./target/mqtt-client daily > /dev/null 2>&1& (run the instance)_**



        you can see the downloaded data in “sensordata” directory

        **_cd sensordata/_**

        mqtt-client gets data and saves it according to the day and device. Each folder contains data of a particular 
        day. Number of files will represent number of devices in each folder.

        Screenshots of one of the file output, file list and folder list are below.

        <img src="https://github.com/Data-to-Insight-Center/SEADTrain/blob/master/images/folder-struct.png" width="25%" height="25%" />	

        <img src="https://github.com/Data-to-Insight-Center/SEADTrain/blob/master/images/file-struct.png" width="80%" height="80%" />

        <img src="https://github.com/Data-to-Insight-Center/SEADTrain/blob/master/images/row-data sample.png" width="70%" height="70%" />



 

2. Copy the data folder for a particular day into another directory (publish_sensordata) that needs to be published by SEAD workflow

    **_cp –r sensordata/2017-06-25 publish_sensordata/_**

 
3. SEAD Client checks the directory timely, for new files.  if any new files are found, it will chunk and publish through SEAD Curbee. It gives output of daily feed as one RO ("each RO is an aggregation of daily data for each device").
 
    * For that, we need to send a POST request with the given json input. The SEAD client will then create RO for daily feed. Please replace the correct values for the given parameters.
No need to change the project and repository values (they are pre-fixed).

        POST URL: http://d2i-dev.d2i.indiana.edu:8080/sead-client/rest/streamro




        JSON Input:
{
"folder" : "/u/seadtrn/mqtt-java-client/publish_sensordata/2017-06-25/",
"project" : "airbox",
"creator": "Kunalan",
"abstract" : "Airbox data for 2017-06-25",
"title" : "Airbox data for 2017-06-25",
"repository" : "iusc-azure"
}

        <img src="https://github.com/Data-to-Insight-Center/SEADTrain/blob/master/images/ro-request.png" width="50%" height="50%" />	
 

    * After running the post request, it will give you a success message like above to indicate that RO published successfully. You can verify this using the below status output UI.
http://d2i-dev.d2i.indiana.edu:8081/sead-c3pr/api/researchobjects/airbox-c98ab82a-cd3c-4200-a5e4-42d175d1ebc0


        <img src="https://github.com/Data-to-Insight-Center/SEADTrain/blob/master/images/ro-publish.png" width="50%" height="50%" />	

        <img src="https://github.com/Data-to-Insight-Center/SEADTrain/blob/master/images/ro-status.png" width="50%" height="50%" />	

        <img src="https://github.com/Data-to-Insight-Center/SEADTrain/blob/master/images/status.png" width="30%" height="30%" />


4. At the end of the publishing subsystem, the IU SEAD Cloud would assign PIDs for each ROs. In our architecture, the folder of daily device data is assigned a root PID, which is followed the format of the PID Kernel Information, and internal files are assigned PID using the same way. The Picture 4.1 describes the content of the root PID. 

    <img src="https://github.com/Data-to-Insight-Center/SEADTrain/blob/master/images/status.png" width="50%" height="50%" />
        Picture 4.1: PID with PID Kernel Information

    * The (a) part shows the unique PID in the handle value. Each object in Handle system would have a unique ID for identifying. While using this Handle URL in http://hdl.handle.net, and choosing Don’t redirect to URLs, you would see the content (PID Kernel Information) of the PID. 
    * Part (b) is a pair of URL type with link of the JSON metadata. This JSON file is saved in Blob repository of Azure, presenting the metadata of the folder of daily device data. 
    * Part (c) is our own defined DTR data type, RDA Strawman. The Strawman contains the seven non-provenance fields, describing minimal information about the folder and the root PID. 
    * Part (d) is the matched information with the part (c).
 
    The most important part in PID Kernel Information (PID) is part (d). Users could find the further information by browsing the digitalObjectLocation URL (the same URL link in part (b)). When the user click on the digitalObjectLocation, he would download a JSON file _**fcfb91dc-5c39-406d-ade2-ac1e470f797f.json into local machine, **_see Picture 4.2.
    <img src="https://github.com/Data-to-Insight-Center/SEADTrain/blob/master/images/status.png" width="50%" height="50%" />
        Picture 4.2: Metadata of root PID

 
    The Chile PIDs list contains the PIDs for multiple devices of a particular day (2017-06-25). Each PID is referencing to a specified device data. 
 
    For example, using http://hdl.handle.net/11723/test.seadtrain.8a060692-350f-40f8-b1a7-baa9e9be60c8 (the PID is 11723/test.seadtrain.8a060692-350f-40f8-b1a7-baa9e9be60c8) and querying in http://hdl.handle.net, user would get below Picture 4.3.
 
    <img src="https://github.com/Data-to-Insight-Center/SEADTrain/blob/master/images/status.png" width="50%" height="50%" />
        Picture 4.3: PID with PID Kernel Information


    The main difference between Picture 4.1 and 4.3 is the URL link (the digitalObjectLocation field). The URL link in 4.1 is referencing to the JSON metadata of root PID; the URL link in 4.3 is referencing to the raw data file of one device. When the user click on the URL link in Picture 4.3 (or browsing the http://hdl.handle.net/11723/test.seadtrain.8a060692-350f-40f8-b1a7-baa9e9be60c8), the browser would automatically download the raw data file into your local machine without any extra process. 

5. ROs are published as BLOBs on Azure. PIDs are assigned to each file using IU SEAD with cloud the help of RPID testbed.
    * To run the IU SEAD cloud agent(iusc-azure-agent), go to that particular project folder and run the command below.
    _**cd ../../iusc-azure/**_
    _**./bin/iusc-azure-agent.sh config.properties.filled**_

    * You can verify the BLOB creation using azure blob storage UI as below.

        <img src="https://github.com/Data-to-Insight-Center/SEADTrain/blob/master/images/blob-storage.png" width="50%" height="50%" />



    * You can verify the PID assignment using SEAD services management console UI.

        <img src="https://github.com/Data-to-Insight-Center/SEADTrain/blob/master/images/sead-output.png" width="50%" height="50%" />



6. Run the python script with the input of a list of PIDs. It will resolve PIDs and give the output as metadata files and raw data files separately.

    * Double click on the assigned .rdp files to logged into VM using your user credentials.
        <img src="https://github.com/Data-to-Insight-Center/SEADTrain/blob/master/images/vm.png" width="50%" height="50%" />


    * In the desktop, Open the folder ESIP and open a file called “pid_resolver.py”

        <img src="https://github.com/Data-to-Insight-Center/SEADTrain/blob/master/images/esip_folder.png" width="50%" height="50%" />



    * In that file change the parameter values according to your need. This could be done by specifying a set of PID values with the comma separator and the local path of the ESIP folder.

        <img src="https://github.com/Data-to-Insight-Center/SEADTrain/blob/master/images/config-detail.png" width="50%" height="50%" />




    * Save the “pid_resolver.py” file and double click on the file will run the script automatically. The command window will be closed upon the completion of the process. It will create metadata and raw data files into separate folder like below.

        <img src="https://github.com/Data-to-Insight-Center/SEADTrain/blob/master/images/after_ran_pid_resolver.png" width="50%" height="50%" />


    * Below is an example for PID resolver sensor raw data output file list.

        <img src="https://github.com/Data-to-Insight-Center/SEADTrain/blob/master/images/files_output.png" width="50%" height="50%" />


    * PID resolver meta data information is in csv format for the easy look. You can see the snapshot of that below.

        <img src="https://github.com/Data-to-Insight-Center/SEADTrain/blob/master/images/metadata.png" width="50%" height="50%" />


7. The raw data file is in .txt format. Our goal is to analyze the raw data using analysis tool called power bi. Since It supports only csv formats, convert those files into csv format using python script.
    * Open ESIP folder and go to “Analysis”
    * In that folder, there will be 3 python scripts. Open those files one by one and change the local path of the ESIP folder of your VM. save those files.
    * Then double click on “csv-converter.py”. It will convert all downloaded .txt files into .csv format.

        <img src="https://github.com/Data-to-Insight-Center/SEADTrain/blob/master/images/csv-convert.png" width="50%" height="50%" />


8. Run another python script to merge multiple csv files (from multiple devices) on a particular day into one csv file.
    * double click on “csv-merge.py”. It will merge every csv files for a day into one csv file.
    * If we need to merge multiple day csv files into one then double click on “final-csv-merge.py”.

        <img src="https://github.com/Data-to-Insight-Center/SEADTrain/blob/master/images/final_csv.png" width="50%" height="50%" />

9. Import that final.csv file into power bi and analyze the data according to your needs. Some of the snapshots of sample analysis are given below.
    * Open the PowerBI desktop software. its already installed and shortcut is available in the desktop.
    * Click Get Data >> Text/CSV >> connect - to select final.csv file. Click “load” button on the open window. It takes some time to load into that tool.
    * Once the data is loaded, you can do the analysis like below.
    * Location of the sensor device analysis

        <img src="https://github.com/Data-to-Insight-Center/SEADTrain/blob/master/images/map_analysis.png" width="50%" height="50%" />


    * Humidity temperature sensor data analysis with various device

        <img src="https://github.com/Data-to-Insight-Center/SEADTrain/blob/master/images/line-chart.png" width="50%" height="50%" />


