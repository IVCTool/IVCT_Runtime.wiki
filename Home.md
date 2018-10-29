Welcome to the example configuration wiki for the IVCT deployment. This wiki explains the runtime elements for the IVCT framework, which are [[Interoperability Badge]] definitions, the [[Test Suite Runtime Folder]] depoyments, and the [[SuT Configuration]] list. 

# Configuration

A [[Properties file]] is used to define the required settings. This property file will be located in the IVCT run time folder as defined by the environment variable $(IVCT_CONF). You need to adapt the location the folders to your actual location. 

The required *.jar files for the RTI have to be set in the $(LRC_CLASSPATH) environment variable.

An example for the Pitch RTI is:

set LRC_CLASSPATH=C:\Program Files\prti1516e\lib\booster1516.jar;C:\Program Files\prti1516e\lib\ewert.jar;C:\Program Files\prti1516e\lib\prti1516e.jar;C:\Program Files\prti1516e\lib\prticore.jar;C:\Program Files\prti1516e\lib\sigar.jar;C:\Program Files\prti1516e\lib\webgui2-protocol.jar;C:\Program Files\prti1516e\lib\wrapper.jar

The file structure and the content of the files are currently edited manually. In future versions of the IVCT framework this will be done by the command line and graphical user interfaces. 

It is recommended to include the executable tools also in the IVCT runtime folder. These are not included in this repository, because they are build and distributed seperately. The requred tools are:
* TC: The test engine for run the executable test cases
* LogSink: The logging and reporting process to created protocol information for the test case executions.
* ActiveMQ: The JMS Broker used for the IVCT internal communication
* Tomcat: Web Application server for the grapical user interface

# Command Line Startup Procedure
To enable the internal communication between all IVCT components, the JMS broker need to be started first. This is done from the ActiveMQ folder by the following command:

    .\apache-activemq-5.14.5\bin\activemq start

After this initialization all the IVCT components may be started by their batch files.

    start .\TC.exec-1.0.0\bin\TC.exec.bat
    start .\LogSink-1.0.0\bin\LogSink.bat
    start .\UI-1.0.0\bin\UI.bat

Alternativly the respective bat-files may be started directly from within the file explorer.

# Web Application Startup Procedure
Like the command line startup, also the web application needs the ActiveMQ for the communication between the IVCT components:

    .\apache-activemq-5.14.5\bin\activemq start

The next step is to start the tomcat server. All the IVCT components are already deployed within this installation. The tomcat server will started by the command:

    cd .\apache-tomcat-7.0.78\bin\
    startup.bat

When the tomcat server is up and running, all required IVCT components are ready als well. You can test the installation by starting the application manager with your prefered browser (the default user credentials are user: admin, password: admin): 

    http://localhost:8080/manager/html

Within the Tomcat Web Application Manager, you will see the IVCT components deployed as web applications. These are:
* LogSink.webApp: This is simple interface for the report generator
* TC.webApp: This is test case execution engine to run the tests
* nato.ivct.gui.nato.ivct.gui.server: This is a backend server application to connect IVCT runtime with the tomcat installation. This component does not have a user interface
* nato.ivct.gui.nato.ivct.gui.ui.html: This is the graphical user interface to be used to operate the IVCT

To start the grapical user interface, you use the ULR:

    http://localhost:8080/nato.ivct.gui.nato.ivct.gui.ui.html/

This will bring you to the login screen with the user/password admin/admin. Please not that in the current version of the tool no user roles are defined. The login mechanism is included for future version.

After login you will see the following page:
![](StartScreen.png)