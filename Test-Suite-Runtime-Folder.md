In order to start test cases, the IVCT needs the implementation libraries and in some cases also additional runtime resources. All test cases are organized within test suites and all test suites are collected within one folder. This folder is called the IVCT_TS_HOME_ID folder and its location is given in the [[Properties file]]. 

In an example configuration such a folder would contain the following test suite installations:

    ETC_FRA_Common-0.0.1/  
    TS_CS_Verification-0.0.1/  
    TS_HelloWorld-0.4.1/  
    TS_HLA_Declaration-0.0.1/  
    TS_HLA_Object-0.0.1/  
    TS_HLA_Services-0.0.1/

Pleae note that the folders are containing a release number, to allow the distinuish between different version. It is recommended to use the deployment packages created by the Gradle build process for these installations. They will typically contain a "lib" folder with all implementation jar files, and a "bin" folder with additional resource files.

For the HelloWorld test suite this would look like:

    bin:
        HelloWorld.xml
    lib:
       TS_HelloWorld-0.4.1.jar

