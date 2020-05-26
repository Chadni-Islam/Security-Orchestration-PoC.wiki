
## Communication

Depending on the IRP several interactions can be possible among the security tools. Following we have provided a set of  communication processes between Limacharlie and Splunk. 

### Receive Splunk Outputs
To enable the interoperability between Splunk and LimaCharlie, the system needs to be able to automatically collect and read outputs produced by Splunk actions and alerts.

### Receive LimaCharlie Outputs
To initiate an action performed in Splunk, the system needs to be able to automatically collect LimaCharlie outputs.

### Send Commands to Splunk
The system needs to support a method for sending commands to Splunk.

### Send Commands to LimaCharlie Sensors
The system needs to support a method for sending commands to LimaCharlie sensors

### Send Commands to LimaCharlie Cloud
The manage and declare new detection and response rules, the system needs to support sending commands to the LimaCharlie Cloud

### Real-time Output Collection
To ensure fast communication between the two tools, output collection must occur in near real-time.

### Simultaneous Output Collection
The collection of Splunk outputs should be performed in parallel to LimaCharlie output collection.

### Input constructors for Splunk
Given a Splunk Enterprise action to perform, the system must be capable of constructing the appropriate input to send to Splunk Enterprise.

### Input constructors for LimaCharlie
Given a LimaCharlie action to perform, the system must be capable of constructing the appropriate input to send to LimaCharlie.
