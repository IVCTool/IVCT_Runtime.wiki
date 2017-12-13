Welcome to the example configuration wiki for the IVCT deployment. This wiki explains the runtime elements for the IVCT framework, which are [[Interoperability Badge]] definitions, the [[Test Suite Runtime Folder]] depoyments, and the [[SuT Configuration]] list. 

A [[Properties file]] is used to define the required settings. This property file will be located in the IVCT run time folder as defined by the environment variable $(IVCT_CONF).

The file structure and the content of the files are currently edited manually. In future versions of the IVCT framework this will be done by the command line and graphical user interfaces. 

It is recommended to include the executable tools also in the IVCT runtime folder. These are not included in this repository, because they are build and distributed seperately. The requred tools are:
* TC: The test engine for run the executable test cases
* LogSink: The logging and reporting process to created protocol information for the test case executions.
* ActiveMQ: The JMS Broker used for the IVCT internal communication
* Tomcat: Web Application server for the grapical user interface
 
