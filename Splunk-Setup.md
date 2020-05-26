# Splunk Setup
For the purposes of this guide, some prior knowledge is assumed regarding performing searches in Splunk. More information can be found [here](https://docs.splunk.com/Documentation/Splunk/7.2.0/SearchTutorial/WelcometotheSearchTutorial)

## Version & Licencing
Security Orchestration Proof of Concept (PoC) was developed and tested using Splunk Enterprise version 7.1.3 using the 60 days Splunk Enterprise trial license. It's important to note that this is different from Splunk Free mostly because Splunk Free does not allow for Alert type Saved Searches and Alert Actions which is expected by MiDSoC. 

## Installation
For simplicity, it is assumed that SOAR can be built and executed on the same machine that Splunk Enterprise (referred to as Splunk from now on) is running. Because of this, it is recommended to install Splunk on a Linux machine. During our development, we ran Splunk on a machine that was running Ubuntu 18.04. An installation guide for Splunk can be found [here](https://docs.splunk.com/Documentation/Splunk/7.2.0/Installation/Chooseyourplatform).

## Saved Searches
MiDSoC expects Splunk to have two Saved Searches already set up - one for searching for harmful files (called `harmfulFiles`), and one for searching for harmful processes (called `harmfulProcesses`). Both of these searches follow a similar structure and can be tweaked if necessary. The index is specified as "limacharlie_index" to filter out data from other sources. 
`earliest` is set to -1m and `latest` is set to "now", this means only events that occured in the last minute will be returned. Due to how LimaCharlie handles its timestamps, the timestamp used is actually just to time the event was indexed. This means in its current state, the searches only return events that were indexed in the last minute (regardless of actual event time). If the timestamps for LimaCharlie end up being fixed and used correctly, this time window may need to be altered.
These searches are expected to be saved as _Alerts_ using the following method:
### harmfulFiles
1. In the Search dashboard, enter the following as a search query: `index="limacharlie_index" earliest=-1m latest=now detect.routing.event_type="FILE_CREATE" detect.event.FILE_PATH="*hack.txt"` . This searches for all LimaCharlie detections for "FILE_CREATE" events for files that meet the file path "*hack.txt".
2. Click **Save As** and click **Alert**
3. Give search the title `harmfulFiles`, keep the "Alert type" as "Scheduled" (Real-time has issues with being executed via the Splunk SDK used by SOAR), keep the "Trigger alert when" set to "Number of Results is greater than 0", keep "Trigger" set to "Once" and uncheck "Throttle".
4. Click **Add Actions** and click "Output results to lookup".
5. Change "File name" to `harmfulFiles.csv` and ensure **Append** is selected (from our experience, selecting Replace only produces a single event whenever the alert is triggered, even if the search should return multiple events. File deletion is handled in SOAR)
6. Click **Save**

### harmfulProcesses
The process for creating the harmfulProcesses search is almost identical to the creation of the harmfulFiles search so it is omitted with the exception of the following settings:
1. In the Search dashboard, enter the following as a search query: `index="limacharlie_index" earliest=-1m latest=now detect.routing.event_type="NEW_PROCESS" detect.event.FILE_PATH="C:\\Windows\\System32\\mspaint.exe"`
2. After clicking **Save As** and **Alert**, title the search `harmfulProcesses`.
3. In the "Output results to lookup" section of "Add Actions", the File name needs to be `harmfulProcesses.csv`
Due to the difference in file paths between operating systems, this search assumes the LimaCharlie sensor (discussed later) is installed on a Windows machine. This search will also only return NEW_PROCESS events that originate from the executable "C:\\Windows\\System32\\mspaint.exe", but this can be changed if desired. Please keep in mind that any other process is untested, but it should still function the same.

## Connection
Connection with the Splunk server is handled in the `SplunkInputConstructor` class, but it relies on login credentials found in the `/src/main/resources/SplunkCredentials.json` file. This file requires a USERNAME, PASSWORD, HOST, and PORT. These details are expected to be accessing for your local Splunk instance as an admin. As SOAR is also expected to run on the same machine as the Splunk server, HOST will most likely be `localhost`. The port is not the typical `8000` used to access the web interface, but the management port. This can be found in the Splunk web interface under `Settings > Server Settings > General Settings > Management Port`. By default, it is `8089`.

## Indexing & Searching
Splunk stores log files in local indexes. SOAR is setup to upload EDR tool log files to an index unique to the tool with a common suffix of `_index`. This means log files are indexed in an index called `limacharlie_index`. It's important to note that these indexes don't need to be created prior to running SOAR, but if they are, they need to be all lowercase and the name needs to match the name specified by the corresponding Collector class. For example, the `LimaCharlieCollector` class uses the name 'limacharlie' and therefore the index that gets created is called 'limacharlie_index'.