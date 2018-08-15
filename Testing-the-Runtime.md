# Prerequisites
The software has been downloaded from https://github.com/MSG134/IVCT_Runtime.

The IVCT_Runtime/IVCT.properties file has been configured. See https://github.com/MSG134/IVCT_Framework/wiki/IVCT_Configuration.

An RTI has been installed e.g. MAK or Pitch - the instructions to install such products is specific to each RTI.

The RTI must also be running and be accessable from the test system.

# Test Instructions

There are two ways to use the IVCT: GUI (Graphical User Interface) or UI (User Interface).

Using GUI is the most comfortable way to operate the IVCT test system and will be described first.

### GUI Test Instructions

To start the GUI see the Web Application Startup Procedure in https://github.com/MSG134/IVCT_Runtime/wiki

Also start the **HelloWorld** SUT (another SUT may be used if desired, but means small changes in the following steps to reflect the SUT) as follows:

Windows Installation
%IVCT_CONF%\HelloWorld-1.0.1\bin\HelloWorld

Linux Installation
$IVCT_CONF/HelloWorld-1.0.1/bin/HelloWorld

If there are any problems starting the above processes, the cause must be found and resolved before continuing with the following.

1) Click on the Capability Badges field on the left. On the right a table of badge information appears.
If no badge names are shown, edit the Windows %IVCT_CONF%\IVCT.properties file or Linux $IVCT_CONF/IVCT.properties file and check if the value of the path IVCT_BADGE_HOME_ID exists and contains badges. If not, adjust the IVCT_BADGE_HOME_ID  path to point to the folder where the badges are installed and try this step again.

2) Click on the System under Test on the left. On the right a table of SUT information appears.
If no SUTs are shown, edit the Windows %IVCT_CONF%\IVCT.properties file or Linux $IVCT_CONF/IVCT.properties file and check if the value of the path IVCT_SUT_HOME_ID  exists and contains SUTs. If not, adjust the IVCT_SUT_HOME_ID path to point to the folder where the SUTs were installed and try this step again.

3) Click on SUT **hw_iosb** and click on Capability Table Page to show the badges to be tested for this SUT.

4) Click to focus on a badge **HelloWorld-1.0.1** and then click on TC_execute to start the badge. The test cases associated with this badge will be run and will produce a verdict, at the end of the test case execution this verdict will be displayed in the Test column.

If problems occur, see the section Configuration and Runtime Problems below for ideas on how to understand and resolve problems.

### UI Test Instructions

To start the UI see the Command Line Startup Procedure in https://github.com/MSG134/IVCT_Runtime/wiki

Also start the **HelloWorld** SUT (another SUT may be used if desired, but means small changes in the following steps to reflect the SUT) as follows:

Windows Installation
%IVCT_CONF%\HelloWorld-1.0.1\bin\HelloWorld

Linux Installation
$IVCT_CONF/HelloWorld-1.0.1/bin/HelloWorld

If there are any problems starting the above processes, the cause must be found and resolved before continuing with the following.


1) Go to the Command Prompt/shell where the UI is running.
2) Enter the command **lbg** to list available badges. In the current release, following badge names should appear:

CWIX-ENTITY-2017

HLA-BASE-2017

HLA-Declaration-2017

HLA-Object-2017

HLA-Services-2017

HLA-Verification-2017

TS_HLA_EncodingRulesTester-2017

DeadReckoning

HelloWorld-1.0.1

Warfare

Different output is possible in the future as the system is expanded. If no badge names are shown, edit the Windows %IVCT_CONF%\IVCT.properties file or Linux $IVCT_CONF/IVCT.properties file and check if the value of the path IVCT_BADGE_HOME_ID exists and contains the badges mentioned. If not, adjust the IVCT_BADGE_HOME_ID  path to point to the folder where the badges are installed and try this step again.

3) Enter the command **lsut** to list the SUTs. In the current release, if the IVCT_Runtime has not been changed since checkout from GitHub, then the following SUTs should appear:

 	hw_iosb

	rtiSimple4etcFra

If no SUTs are shown, edit the Windows %IVCT_CONF%\IVCT.properties file or Linux $IVCT_CONF/IVCT.properties file and check if the value of the path IVCT_SUT_HOME_ID  exists and contains the SUTs mentioned. If not, adjust the IVCT_SUT_HOME_ID path to point to the folder where the IVCT_Runtime was installed and try this step again.

4) Enter the command **ssut hw_iosb** to set the active SUT. The test sytstem will check the conformance statement and badges for this SUT and report any problems. These problems have to be fixed before continuing.

5) Enter the command **lts** to list the badges that apply to this SUT. The output will show a list of badge names as follows:

HelloWorld-1.0.1

TS_HLA_EncodingRulesTester-2017

6) Enter the command **sts HelloWorld-1.0.1** (badge name from the output of the lts command above) to start the tests specified by the badge. The test cases corresponding to a badge may have long runtimes: several minutes are possible.
If problems occur, see the section Configuration and Runtime Problems below for ideas on how to understand and resolve problems.



# Configuration and Runtime Problems
The Conformance Statement does not reflect the SUT capabilities: should not occur with the sample SUTs contained in the Runtime test system. In other cases, the Vendor or his developer has to correct the Conformance Statement to reflect the capabilities of the SUT.

The TC parameter files do not reflect the values used by the SUTs: should not occur with the sample SUTs contained in the test system. In other cases, the Vendor or his developer has to correct the parameter files to reflect the values used by the SUT.

The access to the RTI is not correct: the network access and RTI configuration must be checked by some knowledgeable person.

The SUT has to be running before starting the test case or vice versa: these are test case specific steps - refer to the test case documentation.

# SUT Problem

This is detected by a test case (it is actually the purpose of the test case). Such a problem can be solved by a Vendor or his developer. This may be a software error or a timing problem. The log files produced by the test system may be used to search for the problem.

The SUT may have been started with a wrong configuration file and thus have different capabilities to what is stated in the Conformance Statement.

N.B. These problems do not imply that the test system is incorrectly installed.
