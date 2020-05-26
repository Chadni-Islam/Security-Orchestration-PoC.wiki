# LimaCharlie Setup

## LimaCharlie Organisation
The LimaCharlie app can be accessed at `https://app.limacharlie.io`. Sign in with an email, Google account or GitHub account, and create an organization. Each organization is essentially its own deployment of the LimaCharlie app and allows for two active sensors for free. It's important to note that it is possible to have more than two sensors installed and only have two actives without being charged, but it is recommended to only use one or two at most for demonstrations and testing. Once an organization is created, you can access it via the dashboard.

## Configuring Outputs
As the LimaCharlie app is a cloud-based app, it requires outputs to be configured to send event and detection streams to the server SOAR is running on. While LimaCharlie supports multiple methods for sending outputs, we had the most success using SFTP. LimaCharlie provides an installation script that can be used to set up the necessary SFTP configurations to receive outputs. We have modified this script to only set up and configure SFTP for LimaCharlie to use and outputs the necessary details needed when setting up the LimaCharlie outputs. This script should be run on the machine that's running SOAR (and therefore the Splunk server). In the unlikely event this link dies, the original script provided by refractionPOINT can be found [here](https://github.com/refractionPOINT/lce_doc/blob/master/docs/install_simple_splunk.sh), however, this script also installs a free version of Splunk that is not compatible with this project.
Once the script has been run, two outputs need to be created - one for Events, one for Detections. The following steps can be used to set up an output:
### Events Output
1. On the organisation dashboard, Click **Outputs**
2. Click the **Plus** in the top right to add a new output.
3. Give the output a name
4. Use the following details (leave as default if not specified)
	- _Module_: `sftp`
	- _Stream_: `Events`
	- _Directory_: `/var/sftp/uploads`, or whatever the script outputs for 'dir'
	- _User Name_: `lc`, or whatever the script outputs for 'username'
	- _Destination Host_: The IP output by the script for 'dest_host'
	- _Secret Key_: The key output by the script for `secret_key`
5. Click **Create**

### Detections Output
The Detections output is identical as the Event Output, but for the _Stream_ type, select "Detections" instead of "Events".


## Installing Sensors
Before installing any sensors, an Installation Key is required. Once a key has been created, the sensor can be downloaded and installed. It is also **highly recommended** installing an LC sensor on a Windows machine as the Mac and Linux sensors proved to be problematic as they handle some events slightly differently. The following steps can be done to install a sensor and assume it is being installed on a Windows machine:
1. On the organization dashboard, Click **Installation Keys**
2. Click the **Plus** in the top right to create an installation key. Give it a useful description and a tag such as `workstation`. Keep note of this tag as it will be used in the D&R rules later.
3. Click **Create**
4. Click the **Copy Icon**  to copy the installation key to the clipboard.
5. Click the **Sensor Downloads* and download the sensor relevant to the operating system it will run on (Windows for this guide).
6. Open the Windows Command Prompt and go to the directory the installer is located. Once in the same directory, run the installer using the following command `installer.exe -i YOUR_INSTALLATION_KEY`, where YOUR_INSTALLATION_KEY is the same key we just created and copied from the Installation Keys page.
7. Once installed, verify the sensor installed correctly by going to the Sensors page. This page should display your new sensor (this may take a minute or two to refresh).
8. Click **Go Live** for your new sensor.
9. Under `Management` and `Events sent to Cloud`, ensure "FILE_CREATE" and "NEW_PROCESS" are both checked. **FILE_CREATE tends to unexpectedly turn itself off, especially if the sensor is reset. This should be the first thing to check if events are not being sent to the specified output**

## Detection & Response Rules
For LimaCharlie to detect events, we need to create some Detection & Response (D&R) Rules. When an event meets the detection criteria, the response is performed and LC outputs a Detection output that we setup previously. **During setup of these rules, replace _workstation_ with whatever tag you gave your sensor**.
The following steps will describe how to create both rules currently supported - detecting new processes and file creation events:

### New Process Detection Rule
1. Click **D&R Rules**
2. Click the **Plus* icon to create a new Rule.
3. Give the rule a new name (such as 'new_process') and Click **Advanced**
4. Add the following lines in the Detection input window:
```
rules:
  - event: NEW_PROCESS
    op: is windows
  - tag: workstation
    op: is tagged
op: and
```
5. Add the following lines to the Response input window:
```
- action: add tag
  tag: process
  ttl: 8000
- action: report
  name: new_process
```
6. Click **Create**

### File Create Detection Rule
1. Click **D&R Rules**
2. Click the **Plus* icon to create a new Rule.
3. Give the rule a new name (such as 'file_create') and Click **Advanced**
4. Add the following lines in the Detection input window:
```
rules:
  - event: FILE_CREATE
    op: is windows
  - tag: workstation
    op: is tagged
op: and
```
5. Add the following lines to the Response input window:
```
- action: add tag
  tag: create-file
  ttl: 8000
- action: report
  name: new_file
```
6. Click **Create**

## Connection
Connection to the LimaCharlie Cloud is performed in the `LimaCharlie` class, but it requires some setup in the file `/src/main/resources/LimaCharlieCredentials.json`. This file requires two things: the Organization ID and an API key. While the Organization ID is fixed, the API key needs to be generated in the 'REST API' section of the organisation dashboard. While it is possible to limit the privileges when creating an API key, during our testing we gave our API key full privileges. To configure the credentials file for a different LimaCharlie organisation, simply replace the Organization ID (OID) and API_KEY with the appropriate values for the new organisation, both of which can be found/created in the 'REST API' section.


## Tips & Useful Info
- Ensure FILE_CREATE and NEW_PROCESS are both ticked for each sensor in the 'Go Live' section of the sensor dashboard.
- LimaCharlie streams outputs in chunks at what seems to be set intervals (around 1 minute). This results in a single file being produced containing all events generated in the previous interval.
- Event and Detection outputs come in two different files with different structures, but both come in JSON form. To know if an output file is a detection output, calling `grep` for the word 'detect' on a file might help show if it has a detect atom. Event outputs don't contain detect atoms.
- If you fail the first time installing a sensor, ensure you uninstall it before attempting again. Info about uninstalling can be found [here](http://doc.limacharlie.io/en/master/deploy_sensor/#uninstalling-the-sensor)