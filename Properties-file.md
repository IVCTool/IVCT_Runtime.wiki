The IVCT user interfaces (UI and GUI) are using a property file called IVCT.properties to configure the location of the definition files. An example of this file looks like:


    #IVCT Properties File
    #Mon May 08 14:06:01 CEST 2017
    RTI_ID=pRTI
    IVCT_SUT_HOME_ID=C:/IVCT_Runtime/IVCTsut
    IVCT_TS_HOME_ID=C:/IVCT_Runtime/TS_HOME
    IVCT_BADGE_HOME_ID=C:/IVCT_Runtime/Badges

    ivctcommander.queue=commands
    messaging.user=admin
    messaging.password=password
    messaging.host=localhost
    messaging.port=61616
    jmstestrunner.queue=commands

Please note, if you want to use the Windows style file separator '\\', you need to use the escape char (e.g. C:\\\\IVCT_Runtime\\\\Badges).