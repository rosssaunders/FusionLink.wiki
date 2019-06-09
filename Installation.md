The following guide is for technical staff on how to install and configure FusionLink.

# Overview

All FusionInvest / FusionCapital Toolkits must be complied against your specific version to ensure compatibility. 

## Building the binaries

Please refer to the Readme.md in the root of the repo for instructions on how to build the project.

Note: Building the FusionLink toolkit requires knowledge of Toolkit development. 

## Excel Client

The Xll addin needs to be distributed as per your organisations policies.

## FusionLink 

### Toolkit

1. Add all the output files to your Toolkit distribution directory.
2. Add FusionLink to the AssemblyDLLs section of your config file.

### Oracle

Run the following against your database

INSERT INTO USER_RIGHT_TABLE (NAME, CATEGORY, RIGHT_TYPE, RIGHT, IDX, COMMENTS) VALUES ('FusionLink', 'SDK Rights', 2, -1, (SELECT MAX(IDX)+1 FROM USER_RIGHT_TABLE), 'Access FusionLink');  


* [[Installing the FusionLink Excel client]]
* [[Setting up FusionLink to load the Xll Addin]]
* [[Permissions]]
