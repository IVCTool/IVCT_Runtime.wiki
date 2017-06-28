A simulation system which is being tested by the IVCT is called a System under Test (SuT). Each SuT is represented by a subfolder with the name of the SuT. Inside this subfolder a file with the conformance statement of the SuT is located. This file is called "CS.json". 

The conformance statement of an SuT contains the unique identification of the SuT ("id"), a description of the system ("description"), a reference to the responsible vendor of the SuT ("vendor"), and finally the compliance statement as a list interoperability badges ("badge").

The conformance statement for the helloWorld federate looks like:

    {
        "id"           : "hw_iosb",
        "description"  : "HellowWorld system under federate for IVCT demonstration",
        "vendor"       : "Fraunhofer IOSB",
        "badge"        : ["HelloWorld"]
    }

For each interoperability badge given in the compliance statement, there needs to be subfolder with the name of the badge inside the SuT folder. For the helloWorld example this would be the `HelloWorld` folder. Inside the SuT badges folders are will be the test case parameter file. This is again a JSON file named `TcParam.json`.
