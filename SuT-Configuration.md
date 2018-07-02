A simulation system which is being tested by the IVCT is called a System under Test (SuT). Each SuT is represented by a subfolder with the name of the SuT. Inside this subfolder a file with the conformance statement of the SuT is located. This file is called `CS.json`. 

The conformance statement of an SuT contains the unique identification of the SuT ("id"), a description of the system ("description"), a reference to the responsible vendor of the SuT ("vendor"), and finally the compliance statement as a list interoperability badges ("badge").

The conformance statement for the helloWorld federate looks like:

    {
        "id"           : "hw_iosb",
        "description"  : "HellowWorld system under federate for IVCT demonstration",
        "vendor"       : "Fraunhofer IOSB",
        "badge"        : ["HelloWorld-1.0.1", "TS_HLA_EncodingRulesTester-2017", "HLA-BASE-2017"]
    }

For each interoperability badge given in the compliance statement, there needs to be subfolder with the name of the badge inside the SuT folder. Inside the SuT badges folders will be the test case parameter file. This is again a JSON file named `TcParam.json`. This file contains the parameters required by the badge as a serialized JSON object. for the HelloWorld badge is looks like:

    {
        "federationName" : "HelloWorld",
        "rtiHostName" : "localhost",
        "rtiPort" : "8989",
        "sutFederateName" : "A"
    }

For the helloWorld example the folder structure would look as follows:

    |-- $(IVCT_TS_HOME_ID)/hw_iosb
        |-- CS.json
        |-- HelloWorld-1.0.1
            |-- TcParam.json
        |-- TS_HLA_EncodingRulesTester-2017", 
            |-- TcParam.json
        |-- HLA-BASE-2017
            |-- TcParam.json
