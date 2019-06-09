FusionLink can load an instance of Excel with the Xll AddIn loaded to make it convenient for end users.

See [Configuring-the-ribbon-for-FusionLink-in-7.X-and-above](Configuring-the-ribbon-for-FusionLink-in-7.X-and-above) for more information on configuring the UI.

The location of the Xll Add is specified in the config file in the CustomParameters section

```xml
<CustomParameters>
   <clear />
   <add Section="FusionLink" Entry="XllLocation" Value="%LOCALAPPDATA%\FusionLink\UAT" />
</CustomParameters>
```

Note: Windows User and System Environment variables are supported.