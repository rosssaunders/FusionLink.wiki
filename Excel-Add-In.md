## Excel Client

The Xll addin needs to be distributed as per your organisations policies.

* [[Setting up FusionLink to load the Xll Addin]]

The Excel client is a Xll addin which needs to be opened or registered in Excel.

## Register Add-In

[How to install an Excel-Addin from Microsoft](https://support.office.com/en-us/article/add-or-remove-add-ins-in-excel-0af570c4-5cf3-4fa9-9b88-403625a0b460)

## Load from FusionInvest

FusionLink can load an instance of Excel with the Xll AddIn loaded to make it convenient for end users.

See [Configuring-the-ribbon-for-FusionLink-in-7.X-and-above](Configuring-the-ribbon-for-FusionLink-in-7.X-and-above) for more information on configuring the UI.

The location of the Xll Add is specified in the config file in the CustomParameters section

```xml
<CustomParameters>
   <clear />
   <add Section="FusionLink" Entry="XllLocation" Value="%LOCALAPPDATA%\FusionLink" />
</CustomParameters>
```

Note: Windows User and System Environment variables are supported.