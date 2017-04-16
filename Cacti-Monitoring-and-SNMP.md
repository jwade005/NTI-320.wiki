![](https://www.netinternet.com.tr/img/logos/cacti.png)

# Cacti and SNMP

## 1) What is SNMP?  How is it used by Cacti?

SNMP is the Simple Network Management Protocol. It is part of the TCP/IP networking suite and is an application layer protocol. SNMP processes the transfer of management information between devices. It helps network administrators to manage network performance, find and solve problems, and plan for growth. The Cacti Monitoring Server is capable of using SNMP versions 1, 2, and 3. Version 1 is very simple, but offers limited capabilities. Version 2 is flexible, easy to implement, and offers a variety of management options. Version 2 is recommended by the Cacti Group. Finally, version 3 is similar to version 3, but also allows for a secure and authenticated methods.


## 2) What command would you use to see all SNMP oids on a server?

OIDs or Object Identifiers uniquely identify manged objects in a Management Information Base hierarchy. MIBs are accessed using SNMP. This can be depicted as a tree, the levels of which are assigned by different organizations. Top level MIB object IDs (OIDs) belong to different standard organizations. Vendors define private branches including managed objects for their own products.

The following command can be used to view the OIDs on a server with net-snap tools installed:

    snmpwalk -c public <server.ip.address> -v2c | grep oid

### For more information on the 'snmpwalk' command visit: 

http://www.net-snmp.org/docs/man/snmpwalk.html


## 3) Creating graphs in Cacti:

### To install SNMP tools and libraries, run the following command.

    sudo yum install net-snmp

### Then edit an SNMP config file like the following.

    vim /etc/snmp/snmpd.conf


    # A user 'myUser' is being defined with the community string 'myCommunity' and source network 10.138.0.0/24
    
    com2sec myUser 10.138.0.0/24 myCommunity

    # myUser is added into the group 'myGroup' and the permission of the group is defined
    
    group    myGroup    v1         myUser
    group    myGroup    v2c        myUser
    view all included .1
    access myGroup    ""    any    noauth     exact    all    all    none

### Restart snmpd service, and add it to startup service list

    service snmpd restart
    chkconfig snmpd on

### Testing SNMP
SNMP can be tested by running the snmpwalk command. If SNMP has been successfully configured, this command will generate a ton of output.

    snmpwalk -c myCommunity <server.ip.address> -v2c

This command will generate a lot of output. This is a sample from the beginning of the output:

    SNMPv2-MIB::sysDescr.0 = STRING: Linux cacti-a 3.10.0-514.10.2.el7.x86_64 #1 SMP Fri Mar 3 00:04:05 UTC 2017 x86_64
    SNMPv2-MIB::sysObjectID.0 = OID: NET-SNMP-MIB::netSnmpAgentOIDs.10
    DISMAN-EVENT-MIB::sysUpTimeInstance = Timeticks: (9932560) 1 day, 3:35:25.60
    SNMPv2-MIB::sysContact.0 = STRING: root@localhost
    SNMPv2-MIB::sysName.0 = STRING: cacti-a
    SNMPv2-MIB::sysLocation.0 = STRING: Unknown
    SNMPv2-MIB::sysORLastChange.0 = Timeticks: (4) 0:00:00.04
    SNMPv2-MIB::sysORID.1 = OID: SNMP-MPD-MIB::snmpMPDCompliance
    SNMPv2-MIB::sysORID.2 = OID: SNMP-USER-BASED-SM-MIB::usmMIBCompliance
    SNMPv2-MIB::sysORID.3 = OID: SNMP-FRAMEWORK-MIB::snmpFrameworkMIBCompliance
    SNMPv2-MIB::sysORID.4 = OID: SNMPv2-MIB::snmpMIB
    SNMPv2-MIB::sysORID.5 = OID: TCP-MIB::tcpMIB
    SNMPv2-MIB::sysORID.6 = OID: IP-MIB::ip
    SNMPv2-MIB::sysORID.7 = OID: UDP-MIB::udpMIB
    SNMPv2-MIB::sysORID.8 = OID: SNMP-VIEW-BASED-ACM-MIB::vacmBasicGroup
    SNMPv2-MIB::sysORID.9 = OID: SNMP-NOTIFICATION-MIB::snmpNotifyFullCompliance
    SNMPv2-MIB::sysORID.10 = OID: NOTIFICATION-LOG-MIB::notificationLogMIB
    SNMPv2-MIB::sysORDescr.1 = STRING: The MIB for Message Processing and Dispatching.
    SNMPv2-MIB::sysORDescr.2 = STRING: The management information definitions for the SNMP User-based Security Model.

### Log in to Cacti and Add a Device

![](https://lh3.googleusercontent.com/ZrsbQmPT_NQ2FXhsW-KoBRJ1GqYPiP1ZEpO0LxPD-DmE0X1MHnp2fAEHklukGz2oolxBFC_fmx-FoCjpcl0j9-Sk8NVHt-HYr5R_ppVZiS_p0uzusJDPfYrsP0ywrDaXPbFR8NpBxc1VjcKv6XkG2A5bjybDXbyPW1Uq2cSzGXyvQyNYv_g_WZGUSQEShaOmCtARnLasx1zWUYNgkOfjTWBsXS1gdzGtyoa5jiOgiUL29i7i8u8-xTEAealJ9bwVIUZXDN_-zhGvF4ds67X8HjCUSNyID5gGWGPkzeV54cQ43FSsO4_ZhZZlSeZjiVY4jECsEZ12CMVTiibrn0JsPF6QvneH5t6-qrX-u3eXYN1xQaGnkazOZET5VGUaHVnpSOD7aKo5506SYem_f0tDO-QiL_hNrAAAOlXWp7XwqoxcMw7lK9q1YGY4fXGApD5y1-SVzn9WR9ngV4U36qccKTpGdYHDJbm0QzcudV7yFwpoZK5Xcp3jeUHXAzyeQPBUHU5KmQ5E1il8JxiQtOTKaryxZD_OkhM8ytltjMepPqnDP5KBTffES8toWOkwQwqmUrS4KhcKLYuxFfnjNlqqoLi0fV4AvIG5aLooqOEa5wyU1uj9QJM=w1920-h1080-no)