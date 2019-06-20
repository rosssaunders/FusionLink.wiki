# Overview

FusionLink enables the user to request data from their FusionInvest clients directly into Excel. Both Real-Time and On-Demand data can be requested.

## How it works

It works by adding a Toolkit which exposes a service which Excel communicates with to subscribe to and receive data.

## Sample

FusionLink can be used to augmenting existing spreadsheets to building complete real-time dashboards. The following video shows Excel updating in real-time in line with FusionInvest.

![Dashboard Demo](images/RealTimeDemo.gif)

## Restrictions

The communication between Excel and FusionInvest / FusionCapital only works on the same machine due to data licensing restrictions.

If you are running FusionInvest / FusionCapital via Citrix / RemoteApp, Excel must be running on the same server.