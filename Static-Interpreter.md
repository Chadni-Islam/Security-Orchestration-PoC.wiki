# StaticInterpreter 

## UML
![](https://user-images.githubusercontent.com/15014598/47697372-b4020a00-dc5a-11e8-8311-2398def8e504.png)

## Methods

### _StaticInterpreter()_

Creates the static interpreter object.  
Populates the search fields that are used to extract the necessary information from a Splunk search.  
These fields are stored in the private variables, `FILES_SEARCH_FIELDS` and `PROCESS_SEARCH_FIELDS`.

### _void populateHashMaps(HashMap<String, String> headers, String source)_

This method is used to populate a HashMap with the necessary fields.

### _ArrayList<HashMap<String, String>> interpret(String filePath, String toolFrom)_

This method is the entry point to the StaticInterpreter.  
It is given a file path which is the location of the file to be interpreted. The tollFrom variable specifies what tool this file has been created by.
It will then return a list of actions that should be performed based on its interpretation of the file.  
**Returns** ArrayList of actions to perform which are represented by HashMaps.

### _ArrayList<HashMap<String, String>> interpretSplunkOutput(String filePath) throws IOException_

This method is used to interpret Splunk files. It will return a list of actions to perform based on the type of splunk output.  
**Returns** ArrayList of actions to perform which are represented by HashMaps.
**Throws** IOException if the file cannot be opened

### _ArrayList<HashMap<String, String>> interpretLimaCharlieOutput(String filePath)_

This method is called when the toolFrom is LimaCharlie. It interprets the LimaCharlie data passed to it, using the two methods `isLimaCharlieLog` and `isLimaCharlieDR`. It will return a list of actions that should be performed based on the type of output from LimaCharlie. It returns a list because there could be more than one action to perform, which is the case when the output is of the detection form.  
**Returns** ArrayList of actions to perform which are represented by HashMaps.

### _ArrayList<JsonElement> parseLimaCharlieDR(String filePath)_

This method parses LimaCharlie Detection and Response Data. For each event in the data it will add it to an ArrayList as a JSON object.  
**Returns** ArrayList of events as Json elements.

### _Boolean isLimaCharlieLog(String filePath)_

This method attempts to interpret the file as if it was LimaCharlie log data. If it cannot parse it a LimaCharlie log data it will stop and return false indicating it is not LimaCharlie log data. It does this using the `LC_ROUTING_HASH_KEYS` variable and makes sure the log data contains all these keys inside the **routing** hash.  
**Returns** True if the file is LimaCharlie log data, else it returns False.

### _Boolean isLimaCharlieDR(String filePath)_

This method attempts to interpret the file as if it was LimaCharlie Detection and Response data. If it cannot parse it a LimaCharlie Detection and Response data it will stop and return false indicating it is not LimaCharlie Detection and Response data. It does this using the private variables, `FILES_SEARCH_FIELDS` and `PROCESS_SEARCH_FIELDS`.  
**Returns** True if the file is LimaCharlie Detection data, else it returns False.

## Usage

This class is used by the `OutputHandler` to interpret the output that was collected by the `OutputCollector`. The `OutputHandler` will give the filePath and toolFrom to the `StaticInterpreter` in order to get a list of actions. The `StaticInterpreter` will then attempt to interpret the file and return the list of actions that should be performed by MiDSoC based on the type of data it had just interpreted.