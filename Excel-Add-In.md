## Excel Client

The Excel client is an Xll add-in which needs to be distributed for the end users PC's. his can be done is many different way depending on your organisation setup. 

Note: Your organisation may have policies about how to distribute Excel Add-Ins to workstations. 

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