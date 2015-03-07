### Wiznet W5100 Ethernet Driver
Version: 0.7

**Filename**: EthernetLibrary.c  
**Dependencies**: `avr/io.h`, `string.h`, `stdio.h`, `util/deal.h`, `avr/interrupt.h`, `EthernetLibrary.h`  
**Author(s)**: Brandon Pfeifer  
**Date Started**: 2/10/2015

###Example Code 

###Method Documentation 

**Function**: `void Ethernet_Init(uint8_t *mac_addr, uint8_t *local_ip_addr, uint8_t *sub_mask, uint8_t *gtw_addr)`

__________________________________________________________________________________________________________________
**Function**: `int Server_Connect(uint8_t socketMode, uint8_t *server_ip_addr, uint8_t *server_port, uint8_t *source_port)`  
**Author(s)**: Brandon Pfeifer  
**Purpose**: Establishes connection to Wi-Pro server over socket 0 using the mode specified by the `socketMode` parameter.   
**Parameters**:
 
Name          | Defined Values| Description |
------------- | ------------ | ----------- |
socketMode  |  TCP_MODE, IPRAW_MODE | Specifies which mode to open socket 0 in     |
server_ip_addr | N/A | Specifies which IP the module is connecting to |
server_port | Ex: 0080 | Specifies which port the module is connecting to | 
source_port | Ex: 0080 | Specifies which port is being opened on the Ethernet Module | 

**Return Value**: Returns 1 if connection is successful, 0 otherwise. 
__________________________________________________________________________________________________________________
Memory_Init() 

SendData()

ReceiveData()

ReceiveSize()

SocketCommand()

SocketDisconnect()

EnableEthernetInterrupt()

ResolveIP() 

Ethernet_Init()


