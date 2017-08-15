Inside the IVCT runtime folder there is a folder with the name 'Badges'. This folder contains a list of all known interoperability badges. Each badge is defined by a json file, where the file name is <badge-id>.json. This looks like:

* HelloWorld.json
* HLA-BASE-2016.json
* HLA-Declaration-2016.json
* HLA-Object-2016.json
* HLA-Services-2016.json
* HLA-Verification-2016.json
* RPR-AGG-2016.json
* RPR-ENTITY-2016.json

The badge files are containing the unique identifier for a badge ("id"), a short name describing the badge ("name"), a desription of the purpose ("description"), the name of a picture file used as visual key for the badge ("graphics"), the run time folder where the test cases for this badge are to be executed ("tsRunTimeFolder"), a list of dependend badges ("dependency"), and finally a list of interoperability requirements included in the badge ("requirements").

The badge for the HelloWorld example looks like:

    {
        "id"              : "HelloWorld",
        "name"            : "HelloWorld Tutorial Badge",
        "description"     : "This is a simple example for capability badge to thest the compliance of an federate to the hello world federation.",
        "tsRunTimeFolder" : "TS_HelloWorld\\TS_HelloWorld\\bin",
        "tsLibTimeFolder" : "TS_HelloWorld-0.4.1/lib",
        "dependency"      : ["HLA-BASE-2016"],
        "requirements"    : [
            {
                "id"            : "IR-HW-0001",
                "description"   : "Test population growing rate",
                "TC"            : "de.fraunhofer.iosb.tc_helloworld.TC0001"
            },
            {
                "id"            : "IP-HW-0002",
                "description"   : "Test inter-country communication",
                "TC"            : "de.fraunhofer.iosb.tc_helloworld.TC0002"
            }
        ]
    }

This badge has 2 explicitly defined interoperability requirements ("IR-HW-0001" and "IR-HW-0002") and the implicitly defined requirements from the dependend badge ("HLA-BASE-2016).

Please note that this is a serialized JSON representation. That means that escape characters need to be quoted. Each interoperability requirement is defined by a unique identification ("id"), a description of the requirement ("description") and the fully qualified name of the executable test case class to test the requirement ("TC"). 
