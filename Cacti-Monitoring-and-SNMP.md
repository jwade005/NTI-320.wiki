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


