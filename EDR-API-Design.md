# Version 0.3

## Node methods
```
boolean isolateNode(String identifier)
```
Isolate the node based on the identifier passed to the function  
Returns `true` is node was isolated/command successfully sent  
Returns `false` if error or could not send command  

```
boolean rejoinNode(String identifier)
```
Allows a node to rejoin the network  
Returns `true` if command sent successfully  
Returns `false` otherwise  

## Detection Rule Methods
```
boolean newDetectionRule(String rule)
```
Creates a new detection rule which is passed as a string  
Returns `true` is node was isolated/command successfully sent  
Returns `false` if error or could not send command  

## File methods

```
boolean deleteFile(String identifier, String fileName)
```
Deletes a file (**fileName**) from node (**identifier**)
Returns `true` if able to send command
Returns `false` otherwise

```
String getFileInfo(String identifier, String fileName)
```
Gets information about a file (**fileName**) from node (**identifier**)  
Returns information about file as a string  
Returns "failure" if not able to retrieve information about file  

```
File getFile(String identifier, String fileName)
```
Gets file (**fileName**) from node with identifier  
Returns the File if found  
Else returns Null if no file  

## Process Methods

````
List<String> getProcesses(String identifier)
````
Gets the list of running processors on a given sensor (**identifier**)  
Returns list of process ids (empty if none)  
Returns null if failures  

```
boolean killProcess(String identifier, String pid)
```
Kills process with **pid** on sensor (**identifier**)  
Returns `true` if command sent successfully  
Returns `false` otherwise  
