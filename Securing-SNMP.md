# Securing SNMP Agents Below Version 2

Implemented a method for dealing with brute force attacks. 
This simple feature allows us to defend against requests oriented to obtain the community (brute force attacks) by sending false response messages. The intruder should thus work more to find out which of the messages sent is correct.

**The generateFakeVarBinds function needs to be improved to know if the OID to which the request is made is in our list of MIBs or exists**

```
response = new SNMPPacket(obj.version,obj.community,new PDU(
    snmp.PDU_TYPES.ResponsePDU, 
    obj.pdu.reqid,
    0,
    0,
    generateFakeVarBinds(obj)
));
```
