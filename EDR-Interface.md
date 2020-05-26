# EDR Interface

## UML

![EDR Interface](https://user-images.githubusercontent.com/15014598/47697711-29baa580-dc5c-11e8-90d8-645fb16e5453.png)

## Methods

### _boolean isolateNode(String identifier) throws IOException_

The `isolateNode` method is used to isolate an endpoint from the network.
If the command is to meet the functional requirements of the interface when this command is execute the targeted node should no longer be able to connect to the network until it is explicitly told it can do so.
The information required by EDR tools to perform this action is an `identifier`.
The identifier is used by any EDR tool to identify the endpoint that the command to isolate it should be sent to.
This identifier is the same variable passed to every other EDR method listed here.
This method encapsulates all the information needed by the more popular EDR tools to perform node isolation.
All that should be required is an identifier of the node to be disconnected from the network.
The method should return `true` if it was able to execute the command, else it should return `false`.

### _boolean rejoinNode(String identifier) throws IOException_
The `rejoinNode` method is used to allow a previously disconnected node from the network to rejoin it again.
If the command is to meet the functional requirements of the interface then this command should allow the targeted node to rejoin the network.
This should be done after the issue that cause it to be disconnected in the first place has been resolved and all threats dealt with.
Based on other EDR tools the only requirement for most APIs other than keys and passwords was an identifier for the endpoint to rejoin the network.
The method should return `true` if it was able to execute the command, else it should return `false`.

### _boolean newDetectionRule(String rule) throws IOException_

The `newDetectionRule` method is used to allow the creation of new detection rules for EDR tools.
Most EDR tools should have a detection capability, and if they don't then it would be best to not make them apart of MiDSoC.
The detection rules will listen for particular events to happen and respond to such events.
Since threats are changing all the time this method will allow security personnel to update the detection rules to look for new events.
There could be an issue with this method though, as some tools might require further information to create a new detection rule.
However, it was found with LimaCharlie that providing a string of the rule would be sufficient.
I assume there shouldn't be much more information needed by other tool implementations.
The method should return `true` if it was able to execute the command, else it should return `false`.

### _boolean deleteFile(String identifier, String fileName) throws IOException_

The `deleteFile` method is obviously used to delete a file on a targeted endpoint.
The parameter `fileName` represents the file to be deleted on an endpoint. 
If the command is to meet the functional requirements of the interface then this command should delete the file on the targeted node.
It was found that this should be all that is required by EDR tools to execute a delete file command, as most only require an identifier and the name of the file or the path to the file.
The method should return `true` if it was able to execute the command, else it should return `false`.

### _File getFile(String identifier, String fileName, String outPutFile) throws IOException_

The `getFile` method is used for getting a file from an endpoint.
The identifier and fileName variables are the same as the ones described above.
Again these variables were based on multiple EDR tools and the information that was required to get a file from an endpoint.
If this method is to meet the functional requirements of the EDR interface then it should be able to retrieve the file from an endpoint and return it as a Java `File` object.

### _String getFileInfo(String identifier, String fileName) throws IOException_

The `getFileInfo` method is used for getting information about a file on an endpoint.
If this method is to meet the functional requirements of the interface then it should return a string that contains information about the file such as; time created, time edited, size etc.
These variables were based on multiple EDR tools and their APIs. 


### _boolean killProcess(String identifier, String pid) throws IOException_

The `killProcess` method is used to kill a process on an endpoint.
The `pid` parameter is the id of the process that should be terminated on the endpoint.
The pid and identifier is all that should be required for an EDR tool to perform process termination.
The method should return `true` if it was able to execute the command, else it should return `false`.

### _List<String> getProcesses(String identifier) throws IOException_

The `getProcesses` method is used to list all running processes on an endpoint.
If this method is to meet the functional requirements of the API then it should be able to return a list of strings where each string represents a process that is currently running.
The only parameters required for an EDR tool is the identifier of the endpoint to get the list of processes running.

## Usage

The EDR Interface is intended to be used as contract.
If a new EDR tools is to be included into MiDSoC it must be able to implement all the methods listed here and have the expected functionality.
