Welcome to the example configuration wiki for the IVCT deployment. This wiki explains the runtime elements for the IVCT framework, which are [[Interoperability Badge]] definitions, the [[Test Suite Runtime Folder]] depoyments, and the [[SuT Configuration]] list. 

A [[Properties file]] is used to define the required settings. This property file will be located within the user interface component. This can be the bin-folder in the UI deployment, or the bin-folder within the Apache Tomcat installation.

The file structure and the content of the files are currently edited manually. In future versions of the IVCT framework this will be done by the command line and graphical user interfaces. 

It is recommended to include the executable tools also in the IVCT runtime folder. These are not included in this repository, because they are build and distributed seperately. The requred tools are:
* TC: The test engine for run the executable test cases
* LogSink: The logging and reporting process to created protocol information for the test case executions.
* ActiveMQ: The JMS Broker used for the IVCT internal communication
* Tomcat: Web Application server for the grapical user interface
 
The bat files for the test case engine (e.g. TC-0-3.1) need to be extended by the test suite and the RTI libraries. In a given example configuration this would look like:

    set RTI=C:\Program Files\prti1516e\lib\prti1516e.jar
    set IVCT_TS_HOME=c:\IVCT_Runtime\TS_HOME
    set ETC_FRA_Common=%IVCT_TS_HOME%\ETC-Common\ETC_FRA_Common\ETC_FRA_Common\build\libs\ETC_FRA_Common-0.0.1.jar;%IVCT_TS_HOME%\ETC-Common\ETC_FRA_Common\ETC_FRA_Common\libs\*
    set TS_CS_Verification=%IVCT_TS_HOME%\TS_CS_Verification\TS_CS_Verification\build\libs\TS_CS_Verification-0.0.1.jar
    set TS_HLA_Declaration=%IVCT_TS_HOME%\TS_HLA_Declaration\TS_HLA_Declaration\build\libs\TS_HLA_Declaration-0.0.1.jar
    set TS_HLA_Object=%IVCT_TS_HOME%\TS_HLA_Object\TS_HLA_Object\build\libs\TS_HLA_Object-0.0.1.jar
    set TS_HLA_Services=%IVCT_TS_HOME%\TS_HLA_Services\TS_HLA_Services\build\libs\TS_HLA_Services-0.0.1.jar

    set CLASSPATH=%APP_HOME%\lib\TC-0.3.1.jar;%RTI%;%APP_HOME%\lib\MessagingHelpers-0.3.1.jar;%APP_HOME%\lib\slf4j-api-1.7.10.jar;%APP_HOME%\lib\json-simple-1.1.1.jar;%APP_HOME%\lib\activemq-client-5.12.0.jar;%APP_HOME%\lib\logback-classic-1.1.3.jar;%APP_HOME%\lib\logback-core-1.1.3.jar;%APP_HOME%\lib\jcl-over-slf4j-1.7.10.jar;%APP_HOME%\lib\jul-to-slf4j-1.7.10.jar;%APP_HOME%\lib\log4j-over-slf4j-1.7.10.jar;%APP_HOME%\lib\junit-4.10.jar;%APP_HOME%\lib\geronimo-jms_1.1_spec-1.1.1.jar;%APP_HOME%\lib\hawtbuf-1.11.jar;%APP_HOME%\lib\geronimo-j2ee-management_1.1_spec-1.0.1.jar;%APP_HOME%\lib\hamcrest-core-1.1.jar;%ETC_FRA_Common%;%TS_CS_Verification%;%TS_HLA_Declaration%;%TS_HLA_Object%;%TS_HLA_Services%