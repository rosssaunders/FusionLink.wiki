# Installation

The following is a technical guide for System Administrators on how to install FusionLink in your environment

## Permissions ##

In order to control access to FusionLink a new user permission has been added which will enable / disable the Toolkit from starting up. To add the permission to your FusionInvest installation, please run the following.

### Oracle

INSERT INTO USER_RIGHT_TABLE (NAME, CATEGORY, RIGHT_TYPE, RIGHT, IDX, COMMENTS) VALUES ('FusionLink', 'SDK Rights', 2, -1, (SELECT MAX(IDX)+1 FROM USER_RIGHT_TABLE), 'Access FusionLink');  

### Managing users and groups

The SQL above will add a new permission to FusionInvest which will allow you to grant access to FusionLink on a group or user basis. Under "SDK Rights", the permission "FusionLink" needs to be set to "Yes"

After enabling FusionLink for a user or group, that user will need to restart their client in order to load the Toolkit.

## FusionLink Toolkit ##

## Building the binaries

Either download the latest release from [[https://github.com/RXDSolutions/FusionLink/releases]] or build the source code. 
Please refer to the Readme.md in the root of the repo for instructions on how to build the project.

### Toolkit installation

1. Add all the output files to your Toolkit distribution directory.
2. Add FusionLink to the AssemblyDLLs section of your config file.

### Configuration Options

Within the Custom Parameters section of the Risk.Config file the following configuration options are available

* DefaultMessage = Allows you to customise the message initially returned to Excel when subscribing to data
* XllLocation = The location of the xll Excel Addin for use by the "Open FusionLink in Excel" scenario which can be added to the FusionInvest ribbon.

## Excel Add-In ##

## Excel Client

The Excel client is an Xll add-in which needs to be distributed for the end users PC's. This can be done is many different ways depending on your organisation setup. 

## Register Add-In

The Excel client is a Xll addin which needs to be opened or registered in Excel.

[How to install an Excel-Addin from Microsoft](https://support.office.com/en-us/article/add-or-remove-add-ins-in-excel-0af570c4-5cf3-4fa9-9b88-403625a0b460)

## Loading from FusionInvest

FusionLink can load an instance of Excel with the Xll AddIn loaded to make it convenient for end users.

See [Configuring-the-ribbon-for-FusionLink-in-7.X-and-above](Configuring-the-ribbon-for-FusionLink-in-7.X-and-above) for more information on configuring the UI to support this.

The location of the Xll Add is specified in the config file in the CustomParameters section

```xml
<CustomParameters>
   <clear />
   <add Section="FusionLink" Entry="XllLocation" Value="%LOCALAPPDATA%\FusionLink" />
</CustomParameters>
```

Note: Windows User and System Environment variables are supported.

## Installation in a Citrix / Terminal Services environment.

Please see here [[Running FusionLink in Citrix / RemoteApps / Terminal Services]]
