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

* To add devices, we login as admin and go to console in the Cacti admin panel. We click Console > Devices. (Highlighted here in green)

![](https://lh3.googleusercontent.com/1X4zS73aEFnnI7DZMmp2szIVRZRexdff4K4eLrjrXQNWyhVp8DCFVvweKYbaONru7ktFaqfA72LAM0lt8I8ofgwF4NShDBK9LQ0XjtyxzzfcmOiXJNWqpY-hMXnWDVq3Az2HmdB3eGmlwdAtltbFY4F0bKLiKXoAi06iKz5zWBnZJlmGInF4kxXmdJEwUoIxG3xSxDwMb3SpWwrLamhsNHua8iBy_VT3ki9haCesAGadWEyrsHdAFkOXsxGshgqtXKhCqeH_Vc5z4q1PK-RtHXsTuYRja2tx664o5c2bnYX0qvYgY08zLDxr-KzAkeFz6J9qL7aTqC8B1dSqRW-WB-29v2jSRLSjjGtFFeQV7PqDTRWRey4nVaVfhb-ypCNAY0yo2FbUv3ZvnRjesrFlF8xWCJAe4sFmRDGUIwXxukuGblO6dFKA0GQ5lPY9vhFGarSgCBQAn0ZSH9EHKn35_j9nBxpHfqne73i7FpegMV0F12kH73qEY7I3p1-0i8WodfKmwuTxRXDmk2qtzLTR0uR-nDgdGtMH9wjr6R6QPFjqzi3gotZqGzRmqeRU9VPg3iiBmkqXT_HUFVYYuBY2RCFJfxsVlDiADnIqxwYW8TjariXBAho=w2796-h354-no)

* Next, we set the device parameters.

1. Choose a descriptive name for the host.
2. Enter the IP Address.
3. Choose the SNMP version (Version 2 is recommended).
4. Enter the SNMP community (it could be 'puclic,' but I choose 'myCommunity' in my sniped.conf file).
5. Choose Downed Device Detection (i.e., SNMP Uptime).
6. Enter notes about the device (this is optional).

![](https://lh3.googleusercontent.com/m8bsUMHu84KLlRMPU87GubniSmWTTGcbQs5PSLnk8UL9X34qXgabBGwVcu9gOZ2g5MYTmj2OQm-atmt_CpCcGJROU_-E-qyzPgI9Okqxuku70khgtRQlSuQ-jtpgLu2SGMN7GXGDwQS-PUHSqqaSQgqHDYTj5K92Z8SRi7ShsPisxpIUDGtWLpMj6WNfqZXyC1pIgCN33g-O1k3VR9Nhfn83byQAHFay58hoUkNTPYVuf4UxbbX63llx0rGSqNbOjtPQNLC3tL9wEDX3Yin_il4B42jgiTuFiumlwXFBWoUdjHAq7g3HO4wo0WSbQenbYNdXh6GBbbdS15m_9NdMNuwfIJqgcsSxvn1tn38850xfxfbZkggXixurisfJvwWQqQvrI-J_-zawtWnwnZK-N_GqrLJt481mv4LZ3wPtP4Lv4mit3JU1m2FnVUHUHVyRvW_mLk-cgCWIjf-DEMzkaLf_UGkckefoyqY0VP5zKFpUTMFIVG7qJlLggfLix040PJwvrnQdcwN3Ye-XMOuCkCD7JdO4fQTq4iQ_DJKYMHRwPaJfP_tovHqxw5WFXXLjfRwC7Sd5MeJLCMww-bGt0VpVLjW9gIW-mGl7X5Fd9KUc1DqkK3c=w1514-h858-no)

* Now that the device has been added, we specify the graph templates that we want to create. This section can be found in the bottom section of the page.

![](https://lh3.googleusercontent.com/U1Bm50cNq--ZaICidivPtJjRTARphnUzEqplOxEFYCAL2au6WEHZlYe9Z45KewPF75QM_1frO3-4lKBBYxa4k4FQpJkCWD1_ic1Ozxpq48MKgPoH3cCXQwtVx7vtgT86RWYiSf2A1gYZ19PoK_WjKaHcS7bowy06XaoWFPyktOQws0-ns-r_scLqB9lJ-SDfepzSONvS9B3_M_nxPYKErFYHPEzH1b21vBfdzBZ8fIodsuPMgQbpH9xNKNja76OvbR-816wy1BsWA9yxfrNLdccttP5vqObNK7FNHYq8W83JZDS8acRsLJ2sj9EyXw9EYckOHjOpJ20q41b3tBQ-JppHn1j9GSFvuogawqcHE-saeDBcqLAaGZGVvLyb2kbvc4fs7fsYL6yE6NWNs_H6dn2X-9cEjflFEt1G3uqlGhIMe7KB5EB4AbPJ4SfsGf0vsWqj9FBrn91bmPABJfQnWb8Aek-6LPKnyq9LWHCjnu2qP0y6ei7ItEX-o4FHOtp7Dk2kjTiRmG4NQc3VAMQcwam7Es0x86K0xdpUnLNMBA5JbTc4njuKl69AIwUqQuhOemJMdthfauzXfUSNct3BIslewK4W322Qry8T7w1BEgKNbAg=w2480-h700-no)

After specifying the templates you want to use, click 'save.'

* Then, we proceed to creating the graphs. Click "Create Graphs for this Host" in the top right corner.

![](https://lh3.googleusercontent.com/ibSYOGv3qyIKOTlJWj82F_l6WtB6qfzzYatbxbGXxWz9C4Tsp5bkH0QevMPwuxWO9pcjO8pFoofpi2GF55kPdcrg7spDv-7mogGAXsHPdj39ktvZC9wRz3jkjBZHRn5MyNn8MrEnKKY0YPAu1EtNFp_l1y5geGouhYGBz79dRaGfOzjMSvC3a5PghsR_9YcwlGflx-DcxWWohMb3KRMixEmQAiwUFYOZ42Hp_pzpwuKf39CQ_s5LPt8Ocg9YjRfQDw8w-zgDx7_oqVfXN2FZmin08w4fNJkUdR1FlqirlG3t5w_dNJB_3ka5T9W4cjgn54BqNppRKoWdN0PrPwveIhKSLY_D5I8twZ7Z2msgBqOLw4EZnIr0v6o3D5mjnTmJgjGqzZnbomhtG-fwyZPIPu-RKbxiE3foz0A5ouRexJ_mxY2TGiFE00avGCiqw3hUEOOz5B3aAnRwVtlTKlBKIDAEF1QtQk7CT3TnJS4nXCjbPr5vRm25b0XDrJju81i_n3pZfIjkhCmS7KSNGZugO5TAGa5jZWIcKSu43WdmPADHROAFAAThso7_17OrpFz8GHmciiJJzgwQZnAcswzTRN0u1wk0ABDhOLU3AQHOaqPD8sA=w588-h276-no)

