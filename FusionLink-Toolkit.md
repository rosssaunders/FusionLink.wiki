## Building the binaries

Please refer to the Readme.md in the root of the repo for instructions on how to build the project.

Note: Building the FusionLink toolkit requires knowledge of Toolkit development. 

### Toolkit installation

1. Add all the output files to your Toolkit distribution directory.
2. Add FusionLink to the AssemblyDLLs section of your config file.

### Configuration Options

Within the Custom Parameters section of the Risk.Config file the following configuration options are available

* DefaultMessage = Allows you to customise the message initially returned to Excel when subscribing to data
* ShowDebug = Show optional debug information in the Caption bar about the number of subscriptions
* XllLocation = The location of the xll Excel Addin for use by the "Open FusionLink in Excel" scenario which can be added to the FusionInvest ribbon.