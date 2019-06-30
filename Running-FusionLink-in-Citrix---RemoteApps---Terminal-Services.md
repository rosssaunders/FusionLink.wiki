# Running on Citrix / RemoteApps

FusionLink is able to run on a Citrix / RemoteApp server with one restriction. The instance of Excel must also be running on the same Citrix host as well. The communication between Excel and FusionLink takes place over an IPC protocol for performance but also to ensure compliance with data licensing.

Note: If you think that running FusionLink on a Citrix box and streaming the data back to a desktop over TCP would be in compliance please let me know. I know it's a scenario that a lot of people will be looking for however I want to be sure that it's all ok.

## Session / Process isolation

When running on Citrix there will be multiple users running FusionLink on the same box so in order to ensure that information cannot be taken some a different users FusionLink instance, only connections from an Excel process running under the same windows user account is permitted.
