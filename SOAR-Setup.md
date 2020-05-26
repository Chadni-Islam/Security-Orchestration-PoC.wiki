# SOAR Setup

## Overview
This guide is provided to explain how we ran SOAR for testing and demonstration purposes. This guide is in no way intended as a comprehensive description of how the final project _should_ be deployed or delivered, but is more just a helpful way of describing how we worked with it during development for future developers working on this project. We used **IntelliJ IDEA Community 2017.2.1** for all of our Java development and building. All Java code was developed for Java 8, so the project SDK needs to be set to 1.8, including the Project Language level set to 8. This project also includes a Maven project that makes building significantly easier. All dependencies are listed in the file `src/pom.xml`. To build using IntelliJ, simply clone the repository and open the cybersecurity2 project, import any Maven changes, ignore any cybersecurity2 packages and build the project.

## How to run
### Example to Run SOAR with Splunk and LimaCharlie
The SOAR class is the driver class and it expects 2 arguments - the paths to watch for Splunk and LC outputs. It is expected that LimaCharlie outputs can be found in args[0] and Splunk outputs can be found in args[1]. If the Splunk and LimaCharlie guide were followed correctly, these arguments should be `/var/sftp/uploads` and `/opt/splunk/etc/apps/search/lookups` for args 1 and 2 respectively. Once MiDSoC is running, it will collect any outputs produced in either of these 2 directories, interpret them, and issue commands based on the output.

## Tips & Useful Information
- It is a good idea to clean /var/sftp/uploads of any files before running SOAR. It is also recommended to clean /opt/splunk/etc/apps/search/lookups of `harmfulFiles.csv` and `harmfulProcesses.csv`, but in there originally.
- SOAR is expected to run with sudo permissions, this means if running through IntelliJ, that IntelliJ also needs to have sudo permissions.