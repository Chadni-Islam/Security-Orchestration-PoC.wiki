# SIEM API - _Public Interface_

## UML
![](https://user-images.githubusercontent.com/41575244/47651179-6641bf00-dbd2-11e8-8130-52c870341a90.png)

## Methods
### _boolean connect(String path) throws RuntimeException_
Connect to running instance of SIEM tool using login details found in credentials JSON file path passed as argument. Returns true if successfully connected; false otherwise.\
**Throws** RuntimeException if failed to connect<br>

### _boolean logManagement(String logPath, String toolFrom, String dataType, boolean sinkhole) throws IllegalArgumentException, IOException_
Upload log file specified by logPath argument to index into SIEM tool. Use toolFrom to label events and dataType to understand what data type log is in if data needs to be transformed before indexing. Sinkhole boolean determines if log file should be deleted after indexing; true for deleting file, false for not\
**Returns** true if successfully performed; false otherwise.\
**Throws** IllegalArgumentException if toolFrom is not a valid EDR tool, or dataType is not a valid data type
**Throws** IOException if file specified by logPath does not exist, cannot be read or deleted<br>

### _boolean logManagement(String logPath, String toolFrom, String dataType) throws IllegalArgumentException, IOException_
Upload log file specified by logPath argument to index into SIEM tool. Use toolFrom to label events and dataType to understand what data type log is in if data needs to be transformed before indexing. \
**Returns** true if successfully performed; false otherwise.\
**Throws** IllegalArgumentException if toolFrom is not a valid EDR tool, or dataType is not a valid data type
**Throws** IOException if file specified by logPath does not exist or cannot be read<br>

### _boolean runReport(String reportName, boolean triggerActions) throws IllegalArgumentException_
Execute a previously saved report. Use reportName to determine what report to execute and triggerActions to determine if it needs to trigger any actions associated with the report. For example, reports can automatically send emails to previously specified people, or output a file with results.\
**Returns** true if report successfully performed; false otherwise.
**Throws** IllegalArgumentException if no report with reportName found<br>

### _boolean fileIntegrityMonitor(String nodeIdentifier, String filePath) throws RuntimeException_
Establish file integrity monitoring on the file/directory specified by filePath. As this may include monitoring a file/directory on a node different to where the SIEM tool is running, an identifier may be required to specify the node in which to setup the file monitoring. \
**Returns** true if node and filePath found and monitoring is established successfully; false otherwise.
**Throws** RuntimeException if node specified by nodeIdentifier cannot be found<br>

### _double[] correlate(String dependent, String[] independents) throws IllegalArgumentException_
Perform a correlative analysis on data to determine any correlation between list of independent variables and the passed dependent variable. \
**Returns** list of correlation coefficients of passed independent variables in the same order as String[] independents.
**Throws** IllegalArgumentException if any independent field not found in data set.

## Usage
This public Interface defines the capabilities and expectations of SIEM input constructor classes. Input constructor classes handle the connection to a SIEM tool as well as invoking and sending commands to them. Each tool is expected to have a specific input constructor that is capable of interfacing directly to that tool, but this interface defines the generic functionalities that are expected of any input constructor implementation.