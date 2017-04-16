![](https://www.netinternet.com.tr/img/logos/cacti.png)

# Cacti and SNMP

## 1) What is SNMP?  How is it used by Cacti?

SNMP is the Simple Network Management Protocol. It is part of the TCP/IP networking suite and is an application layer protocol. SNMP processes the transfer of management information between devices. It helps network administrators to manage network performance, find and solve problems, and plan for growth. The Cacti Monitoring Server is capable of using SNMP versions 1, 2, and 3. Version 1 is very simple, but offers limited capabilities. Version 2 is flexible, easy to implement, and offers a variety of management options. Version 2 is recommended by the Cacti Group. Finally, version 3 is similar to version 3, but also allows for a secure and authenticated methods.


## 2) What command would you use to see all SNMP oids on a server?

OIDs or Object Identifiers uniquely identify manged objects in a Management Information Base hierarchy. MIBs are accessed using SNMP. This can be depicted as a tree, the levels of which are assigned by different organizations. Top level MIB object IDs (OIDs) belong to different standard organizations. Vendors define private branches including managed objects for their own products.

The following command can be used to view the OIDs on a server with net-snap tools installed:

    snmpwalk -v 2c -c public <server.ip.address> | grep oid

### For more information on the 'snmpwalk' command visit: 

http://www.net-snmp.org/docs/man/snmpwalk.html


## 3) Creating graphs in Cacti:


