### Wiznet W5100 Ethernet Driver
Version: 0.7

**Filename**: EthernetLibrary.c  
**Dependencies**: `avr/io.h`, `string.h`, `stdio.h`, `util/deal.h`, `avr/interrupt.h`, `EthernetLibrary.h`  
**Author(s)**: Brandon Pfeifer  
**Date Started**: 2/10/2015

###Example Code 

###Method Documentation 

Function: W5100_Init()


Function: `int Server_Connect(uint_8 socketMode)`

Parameters: 

socketMode: Pass either TCP 

***

Description: Establishes connection to Wi-Pro server over socket 0 using the mode specified by the `socketMode` parameter. 

Memory_Init() 

SendData()

ReceiveData()

ReceiveSize()

SocketCommand()

SocketDisconnect()

EnableEthernetInterrupt()

ResolveIP() 

Ethernet_Init()


