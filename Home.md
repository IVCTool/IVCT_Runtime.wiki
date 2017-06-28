Welcome to the example configuration wiki for the IVCT deployment. This wiki explaines the runtime elements for the IVCT framework, which are [[Interoperability Badge]] definitions and the [[SuT Configuration]] list.

It is recommended to include the executable tools also in the IVCT runtime folder. These are not included in this repository, because they are build and distributed seperately. The requred tools are:
* TC: The test engine for run the executable test cases
* LogSing: The logging and reporting process to created protocol information for the test case executions.
* ActiveMQ: The JMS Broker used for the IVCT internal communication
* Tomcat: Web Application server for the grapical user interface
 
In the current version the global variable IVCT_HOME is used for the test engine bat-file to include the libraries for the test suites.