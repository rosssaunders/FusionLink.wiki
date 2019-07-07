# Description

Returns a system value.

This is an real-time function so will update automatically.

# Syntax

GETSYSTEMVALUE(property)

The GETSYSTEMVALUE function has the following arguments

* **property** Required. The system value to return. 
 - IsRealTimeEnabled 
 - PortfolioDate (same as [[GETPORTFOLIODATE](Get-Portfolio-Date)])

# Example

| Formula  | Result |
| ------------- | ------------- |
| =GETSYSTEMVALUE ("PortfolioDate")  | 41345 |
| =GETSYSTEMVALUE ("IsRealTimeEnabled ")  | TRUE |
