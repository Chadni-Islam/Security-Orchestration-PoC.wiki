# Splunk
The following information is primarily about Splunk as a SIEM tool, but this can be used to learn about the capabilities of SIEM tools in general.
## Features
#### Monitoring and Alerting
Splunk is capable of continuously monitoring events, conditions and critical Key Performance Indicators (KPIs) of multiple devices and endpoints. It does this by collecting and analysing logs from multiple sources and using visualisations to provide additional visibility to its users. Splunk alerts can be used to signal real-time critical events to its users as well as impending conditions before they occur. Alerts function by analysing incoming events against defined conditions and triggering a customised response, whether it be in the form of an email, an output file or executing a remediation script to mitigate the potential damage. These alerts and alert actions are customisable to fit the needs of its users.
#### Dashboards and Visualisations
Splunk can create dashboards that present charts, reports and views of event data to aid in the identification of opportunities and potential problems and issues.

## Inputs
Splunk accepts almost any type of data but primarily works with streaming and historical data. This data will typically come from event logs, web logs, live application logs, network feeds, system metrics, change monitoring, message queues and archive files as well as almost any other type of log file [[1](http://docs.splunk.com/Documentation/Splunk/7.1.2/SearchTutorial/AboutgettingdataintoSplunk)].
#### Data Sources
- Input Data Sources
- Files & Directories
- Network Events - index remote data from any network port and SNMP events from remote devices
- Windows Sources - Windows Event Log, Windows Registry, WMI, Active Directory, Performance Monitoring (and others?)
- Other Sources - FIFO queues and scripted inputs for getting data from APIs, other remote data interfaces
#### Common Data Sources
- Structured Data - CSV, JSON, XML
- Web Services - Apache, IIS
- IT Operations - Nagios, NetApp, Cisco UCS
- MS Infrastructure - Exchange, Active Directory, Sharepoint
- Database Services - Oracle, MySQL, MS SQL Server
- Virtualization - VMWare, Xen Desktop, XenApp
- Network & Security - Syslog & SNMP, Cisco Devices, Snort
- Cloud - AWS Cloudtrail, Amazon S3, Azure
- App Services - JMX & JMS, WebLogic, WebSphere
#### Configuring Inputs
It is possible to configure Splunk inputs in at least 2 ways (that we've found): through the web interface and through the inputs.conf file. To configure Splunk to stream data from a local directory, it needs a file in the directory `/opt/splunk/etc/apps/search/local/inputs.conf`, which contains the information needed. To setup inputs from LimaCharlie using SFTP, we needed to add the following text to the inputs.conf file, where `/var/sftp/uploads` is the directory where LC is sending data.
```
[batch:///var/sftp/uploads]
disabled = false
sourcetype = limacharlie
move_policy = sinkhole
```

## Outputs
One of Splunk's primary methods of outputting is through _Alerts_. Splunk can also produce reports and visualisations of data, but this is not entirely useful for us in this project [[2](http://docs.splunk.com/Documentation/Splunk/7.1.2/Alert/Aboutalerts)].

#### Alerts
Alerts are generated whenever an event is discovered that meets certain specified conditions during a search. Searches can either be scheduled or performed in real-time where events are parsed as they are received. Whenever a search result meets specific conditions, an alert can be generated. Alerts can also trigger _Alert Actions_ when called.<br>

#### Workflow
What to search for? -> How often to search? -> How often to trigger alert? -> Action when alert triggers?<br>

#### Default Alert Actions
- Email Notification
- Message to Webhook
- Output to CSV lookup
- Log events send to Splunk for indexing
- Add to Triggered Alerts list for later review

#### Custom Alert Actions
It is possible for Splunk to run a script as an alert action, however it is officially deprecated and has been replaced by the custom alert action framework [[3](http://docs.splunk.com/Documentation/Splunk/7.1.2/AdvancedDev/ModAlertsIntro)].


[1] Splunk Inputs: http://docs.splunk.com/Documentation/Splunk/7.1.2/SearchTutorial/AboutgettingdataintoSplunk<br>
[2] Splunk Alerts: http://docs.splunk.com/Documentation/Splunk/7.1.2/Alert/Aboutalerts<br>
[3] Splunk Custom Alert Actions: http://docs.splunk.com/Documentation/Splunk/7.1.2/AdvancedDev/ModAlertsIntro<br>