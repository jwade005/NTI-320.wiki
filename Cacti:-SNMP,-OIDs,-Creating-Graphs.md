![](https://www.netinternet.com.tr/img/logos/cacti.png)

# Cacti and SNMP

## 1) What is SNMP?  How is it used by Cacti?

SNMP is the Simple Network Management Protocol. It is part of the TCP/IP networking suite and is an application layer protocol. SNMP processes the transfer of management information between devices. It helps network administrators to manage network performance, find and solve problems, and plan for growth. The Cacti Monitoring Server is capable of using SNMP versions 1, 2, and 3. Version 1 is very simple, but offers limited capabilities. Version 2 is flexible, easy to implement, and offers a variety of management options. Version 2 is recommended by the Cacti Group. Finally, version 3 is similar to version 3, but also allows for a secure and authenticated methods.


## 2) What command would you use to see all SNMP oids on a server?

OIDs or Object Identifiers uniquely identify manged objects in a Management Information Base hierarchy. MIBs are accessed using SNMP. This can be depicted as a tree, the levels of which are assigned by different organizations. Top level MIB object IDs (OIDs) belong to different standard organizations. Vendors define private branches including managed objects for their own products.

The following command can be used to view the OIDs on a server with net-snmp tools installed:

    snmpwalk -c public <server.ip.address> -v2c | grep oid

### For more information on the 'snmpwalk' command visit: 

http://www.net-snmp.org/docs/man/snmpwalk.html


## 3) Creating graphs in Cacti on a new client:

### To install SNMP tools, run the following command.

    sudo yum install net-snmp

### Copy snmp file and create a new one.

    mv /etc/snmp/snmpd.conf /etc/snmp/snmpd.conf.orig
    touch /etc/snmp/snmpd.conf


### Then edit an SNMP config to look like the following.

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

* **To add devices, we login as admin and go to console in the Cacti admin panel. We click Console > Devices. (Highlighted here in green)**

![](https://goo.gl/photos/dJ9FWq7Z43ERSV1W9)

* **Next, we set the device parameters.**

1. Choose a descriptive name for the host.
2. Enter the IP Address.
3. Choose the SNMP version (Version 2 is recommended).
4. Enter the SNMP community (it could be 'puclic,' but I choose 'myCommunity' in my sniped.conf file).
5. Choose Downed Device Detection (i.e., SNMP Uptime).
6. Enter notes about the device (this is optional).

![](https://lh3.googleusercontent.com/low9eoh0XLovdHJ2tP32OxjWREKD5gQYZcEh0NRLeoLQCyBa2yoFiTF6cFESuiUYCvCCRr4dALmcceIQxBp8LTpNLxhNfbg0hK9Ucp1lQnvM5acIGdVa6wfdZJiwtr7je7hHyuRnsS_LRAGwiorFexcRdmrM3vrEpGAnaavkcOM9gbltJK6Zm1B49SpLksVfJo03FGhAOpTmczLVZ0YS8adVy4HFvczu_rf8EIo7KzyQrI3rJ7MbZYZwiyWzxo5qArR1Cs0mWa1G9SYr-tVaSXEUWezhb-CRrBRZPHpdSXn9rrFPC1JJwAoDuI19w0aklh8hGzMWjPTEvqHTzzPVGtP_prP75lOwJXUMsTOnsIGkcnfX0bgzCuDyH8FrK6JBvIa-FgTdKl2MDpQ7wtBfcyrJr9awshNh7yafk8rCRpS_LhwC5qUzftHZ-NYaSTqnXgEc3Dpqpx00NiTb36HDX7s_YmUOJQJOvQjYY9oMc9tCNILzHSjZv9eq3xhRQCFNAMON1UHNwShLHjNgXgg5lGsrGyEJwmuCtoM-N8-jjqWOdEINtLm5U-YEA3ZSImrzbfQN7NcHs6erHhd_9anElCe0VR_-nCs4SVuzuEKRaX6xurfOPaxxfO6AheB9eTUVe35pVKd69jxGhcb8KbepDaiLYxYovErO8iRowWNQ=w1514-h858-no)

* **Now that the device has been added, we specify the graph templates that we want to create. This section can be found on the bottom of the page.**

![]()

**After specifying the templates you want to use, click 'save.'**

* **Then, we proceed to creating the graphs. Click "Create Graphs for this Device" in the top right corner.**

![](https://lh3.googleusercontent.com/ibSYOGv3qyIKOTlJWj82F_l6WtB6qfzzYatbxbGXxWz9C4Tsp5bkH0QevMPwuxWO9pcjO8pFoofpi2GF55kPdcrg7spDv-7mogGAXsHPdj39ktvZC9wRz3jkjBZHRn5MyNn8MrEnKKY0YPAu1EtNFp_l1y5geGouhYGBz79dRaGfOzjMSvC3a5PghsR_9YcwlGflx-DcxWWohMb3KRMixEmQAiwUFYOZ42Hp_pzpwuKf39CQ_s5LPt8Ocg9YjRfQDw8w-zgDx7_oqVfXN2FZmin08w4fNJkUdR1FlqirlG3t5w_dNJB_3ka5T9W4cjgn54BqNppRKoWdN0PrPwveIhKSLY_D5I8twZ7Z2msgBqOLw4EZnIr0v6o3D5mjnTmJgjGqzZnbomhtG-fwyZPIPu-RKbxiE3foz0A5ouRexJ_mxY2TGiFE00avGCiqw3hUEOOz5B3aAnRwVtlTKlBKIDAEF1QtQk7CT3TnJS4nXCjbPr5vRm25b0XDrJju81i_n3pZfIjkhCmS7KSNGZugO5TAGa5jZWIcKSu43WdmPADHROAFAAThso7_17OrpFz8GHmciiJJzgwQZnAcswzTRN0u1wk0ABDhOLU3AQHOaqPD8sA=w588-h276-no)

* **Now, we create graphs for load average, RAM and hard disk, processor. (They are highlighted in a lighter color in the picture)**

![](https://lh3.googleusercontent.com/1JI78aZRMvKxNVTAjmzsuB8D0EfXEw-qHVC88VXANxrF1QcKplYQT6GDY1zhhF-Tfu3dNuXvfVDxVIFh8zyk_4iMpP1QztBtyhDqPYY4Qk1LEn0XoHKOTs_0DNOQ9aJXJMmVjCVPzsxcHaNSySzDpbZ6991n32acSGMtMEUCX78gxKEeEA9UC8IJMq69Gp7oXl1PMHDbRxJiQlIQ5_wlF3T15LfirYvjYNBSkhs5fq_nalWGL4bOM5L9krxWLfzBnONxFXSbKyI64AcoB6ZwEAkhZTX29xUk9XJefWJ0wSzVXr99zvNE_tRaX0DG3LIOkpJzOXQd1EDCoQFEy_2laAQD31wxF6DqC-C33EfpIFpRaCVWU2948W30rGCSNlf7fSeBph2ZYI5KWBxS6vCllVqUCZUBvXFYkQaWXKcfkvpt6iXLdyi8hqMiMK_aN-OBFHHhwB3iHgp7xdv2RpBh7ZWtFZSrtcU8nYzOQgOkuIxBzmeukxT1bI_1CT9igwxH6WN73-RgJG35FYsNUjEY_HeQuM7BjoVJ37JPX66KPjkKp3xaFWr84eeb8JGtXODsuHSHvH4Nd2tvjzUyRPDK--hnokv5FazjvLqkep3MWow9avc=w2476-h1522-no)

**You can also monitor the ethernet interface by clicking the last checkbox at the bottom of the screen. Click 'save.'**

* **You can add your graphs to the trees for easy viewing by clicking trees in the left console sidebar. Console > Trees**

![](https://lh3.googleusercontent.com/eorU69KcfL415CMAhApRLBI0oQPNWUeanI4nE1CFRTd79Ht86SB3MRNtD4E9US5GUrAYD2wl1W6Qzc_hMwr-nemdGgJY9vbv81zWmMTHJxq86zYMZp63xxqm_nRU2bSUCUlSVRmbQ__eb3aLm2cjuSXBqyzFlm_eJa7VVCHZ9VtZPJ7Qa0q1HR0nQZLnH71jYjmVh_NP6ZOdV10TYEw3BiyZXiy9P2UGztcN6RHmLqY2C7wwwu9sCgIyS55yWQ_mlqiUNqaPuD2w5dUM-Xuz0s9Lg3LonQtHDimSWCEcrhQQ3RMpaWSpkGmt7X61NotMtF8xChpdwF8TBtTLwkTLgvJ4cFc1IeBau-xNK5yxwt2G2HGgFegS5Vx4xpyDey7tGLKclylqoL22IBek1SZqB3RXwqIRo2lIPEP-sDyCaF2G28klCcy2WcpMU6CWk1Vo9aLYNXc9ETe08TrruNTCYedGvVbXYFjdUocZJAFrYyJrejGXa_A9lC2Y6G9Gw8a6D9Jzizamz3I3pv-aeTEdXNA1HzwdB8Qhb-ed9u6iNQquuj0hA8tu5ea5NsWcB4qf3AY5Lurud-j-OFWKAqII0pXVgp9lt7ZFwqq8r_j34qOCVQPERqA=w2798-h1622-no)

* **Finally, you can see your graphs by clicking 'Graphs' above the sidebar. The graphs will take a while to populate and there is no way to speed this up. Patience is a virtue....**

![](https://lh3.googleusercontent.com/tKvhvnxP_zwtU6er6TcLnpkXFd2ok7nej63Pm0KT_fcmWfMIrpwLT_dKwy9gsWo5sLI6WX6WnAV-JNVwMRFym-p9dCuzvMkymwRtnli2cvcI7lhY-GIeBD0YMQFyZYgTVVe1IysPKj_ZdkChochnfa9RYk64RnFLh39ZvK4xWm0Jqmq_VoPiv_KVFVU3yIkeCbqIaV2k01DuXBBDirBEZPGPF6WXKsNA0Ph_qf3Cm6pG_Wnp7dzVf1wNgJLQw43x9DOOqUOllGKMbOsOcS9zqViD4Wf1WuNL4Lv0IItMZd761lE_P9L78UfkNBeiA88_-9pm_rxf5Jmet9gBVFzHzD_Df6ixHOAsQPGNnaghLB50KqMlriJkjcxpVbbOy12JdC_lqKWEIFSBBE2gI-HzF7aH_KK7FHBx47fP0w9eY-AYt5-Hl-QRyKUCVUSsWlnEYM7J78_v28mOhC5mxBz14G1u0n_FdrfPo0Izr8aMAaeJZE58uRTQZyMz2XL4-ur7lktB6NAhWLCPHS0OSvDx3gVQL5B2pfKCj7JDbJFCPdlgVa-emLj8avSeSMCS6QEdXZgR6i55G7fOB7J8Me9tTBqmYdF6mQxiPlP-lWuPRd_SlqMt3pw=w2788-h1574-no)

