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

![](https://lh3.googleusercontent.com/u1BhkLx0nT0C6IGx713Gegqfde-37ek3JYdPRWKDmJkv_8MXbEhsqPqe9-pOLz4xQf08eChI_4ttSLbJYl71WWC1vTfeFa_1VGCl9I9j4iFXLYn8kgNtSXk85H0pzYL-cWEwNk8xr_FoeIqwd3_37KaBT6WOJQmTl58QxbsgaoesosONXVDT6BgtpCvsd9zZ9vBfAzNU4XyR2Aa690TfQgmP8VVo3Gznw9tfuzUT-but_T1IZysG0WucSgZ8xfhQlk6JEj8ZmLSl-3lBJIec1KovBum2tWnfhxwU5UwGzVb0OKpm-Mr4y3Ovrn_Yszo3xoLs8WwI0b7ozsvRYdqEQAhTwj8dUQRovQaf_8olEEey-i0mTq2qSZaR7-3_XShajxts8_1qMU_mSTxPSzNfz1LYQGu2YyQZmI7YgXLZL9lb47UDF61CDS86QEeLjtVzsy3_e_pMuUELlxbDu5NYwUJGzkb5TjjGghwvyGetTzUezCuz9IzyQhq1W_78O4U1DsOe49V9OFTs69JQjJhUmK8JNx91B264ZnE58YUiSEWU9rOJDDNxl8VnxHsM0RdGZ9bXh6HBWUky-jEsGEbSm1QCK6IkfsOlFlCQ2tpzRv5-583TVGGkpxboIu7pxBHQfCL9WwNSi0DoDDc7Ua23MECsJMggjmOYqc-rU2gH=w2796-h354-no)

* **Next, we set the device parameters.**

1. Choose a descriptive name for the host.
2. Enter the IP Address.
3. Choose the SNMP version (Version 2 is recommended).
4. Enter the SNMP community (it could be 'puclic,' but I choose 'myCommunity' in my sniped.conf file).
5. Choose Downed Device Detection (i.e., SNMP Uptime).
6. Enter notes about the device (this is optional).

![](https://lh3.googleusercontent.com/low9eoh0XLovdHJ2tP32OxjWREKD5gQYZcEh0NRLeoLQCyBa2yoFiTF6cFESuiUYCvCCRr4dALmcceIQxBp8LTpNLxhNfbg0hK9Ucp1lQnvM5acIGdVa6wfdZJiwtr7je7hHyuRnsS_LRAGwiorFexcRdmrM3vrEpGAnaavkcOM9gbltJK6Zm1B49SpLksVfJo03FGhAOpTmczLVZ0YS8adVy4HFvczu_rf8EIo7KzyQrI3rJ7MbZYZwiyWzxo5qArR1Cs0mWa1G9SYr-tVaSXEUWezhb-CRrBRZPHpdSXn9rrFPC1JJwAoDuI19w0aklh8hGzMWjPTEvqHTzzPVGtP_prP75lOwJXUMsTOnsIGkcnfX0bgzCuDyH8FrK6JBvIa-FgTdKl2MDpQ7wtBfcyrJr9awshNh7yafk8rCRpS_LhwC5qUzftHZ-NYaSTqnXgEc3Dpqpx00NiTb36HDX7s_YmUOJQJOvQjYY9oMc9tCNILzHSjZv9eq3xhRQCFNAMON1UHNwShLHjNgXgg5lGsrGyEJwmuCtoM-N8-jjqWOdEINtLm5U-YEA3ZSImrzbfQN7NcHs6erHhd_9anElCe0VR_-nCs4SVuzuEKRaX6xurfOPaxxfO6AheB9eTUVe35pVKd69jxGhcb8KbepDaiLYxYovErO8iRowWNQ=w1514-h858-no)

* **Now that the device has been added, we specify the graph templates that we want to create. This section can be found on the bottom of the page.**

![](https://lh3.googleusercontent.com/A2xShXrpDG0ovh-Sa1wh9yzCWRRuRbON9aK04c9YNyVvj7owai9-wayK2LO1asmi3T8a6idfgmh83oEFASxD_3miRF-YWVgU7bgQbgGjATfJWsfi2XfF1pLLAQcTtwDQ_9s5N4KFmHPXB868TRZW71B7VIbQLQgXbRrisOunarHqunbRu0lmf7vE1_6rDEvFqS9sqvkDQ7jd0bmXmw2Qrdj6a70VbLaeVjWALkC4wJrUoxTTbJO8Uaxxct2T65dg5AATM7iFgeTXiqZybn1ec89OMGF0PpdsPnLJUkfOC2XwVB56A83MmdVFgqhPIIV8zrc2d6Zi7WTqnSUMPvC5iKIiGAl1q9CA3uB--MooK4vLZKIkwaaSu487wZTNhBlxEFJJgmHB8KQ5418jRcaJyBl5NRPk-F3cJorN9XT6zZEqj47ZCrriQ1keY5pnQ51hv0D59I_HiRmFbJSXpfz3Pd5Goj4012hxU3ZR-wecsbaXJKhqYiNRN_Wr14FkpyWrumdNC2epX5xz1mkMibjxysNjf7ps3XRcDmSuOMj3flc_qE0LogtY2Lz6zqkPuke6f9Wi9hUNLQ74E1pN7wnrrnR4z4RjsiARk2tz67nfp8g-e9CZ6mrQ8uqT2X78KXglkBQWt0T66fYxJ0Pq4Tcdrdx_tiNgqSDHkrnmypFV=w2480-h700-no)

**After specifying the templates you want to use, click 'save.'**

* **Then, we proceed to creating the graphs. Click "Create Graphs for this Device" in the top right corner.**

![](https://lh3.googleusercontent.com/AFgSUh-szYnl3c2WjzWoIXsGFg7dNVyOJ5Ey_1aq_06EpUB6WPw65Lts3MXOgpOYNR3goIWH1a8dpOlpmliwiD4aZ6WdGSsB7Uf6dLhdgN_GS0dwuJOV-oQoXY5fPtruaG0mN94ZPDE67R4Wqhjubb29xaa6WX11r2UFWHT-QoR6w2k_GYCctJJByuA8G3f_4oprnSD1r2MqvBSMu_ordwlm47ZtdgU4Ap9106h97DAQdp7a_-CkHWuqnsexSalFavPuDxzUZdf7V5_2Bf3xo3HdkC7UeO1CLOPanlzbVCFuEGk0zjM04b4RTfGmL58ihEJWkXbFHzAQGNiEjwiLxmam8ir8qunyKG-3pgr5ZSfUCrz21QkmcLUlZZQhrFQc7u3dd2JKBwzQTPLygGmMWczhaJODXR-tcGJrXE3lIo0XUUUcTgViiqCiDkQGo9G06RVI8UdTiswks9upFFQLeXPG831Hso4it2XKcZ-6dRv32qa1j60kx5cx1XvweNVRFVXUK6dwvogjfPgRYJEn8fO8uZRi3hiyMyIqdOV36WCrelBFE76RqLWL1hTa34u4x5mcScORUjtzqs6IOsZSJdgjzOlrGjlgPgiottF6DTkCbMHqfPTBpcfTh91yzkQqn5C-oA2E13ayHAf9YSwf5Cn2jWrjpdhqXhxSDp5t=w588-h276-no)

* **Now, we create graphs for load average, RAM and hard disk, processor. (They are highlighted in a lighter color in the picture)**

![](https://lh3.googleusercontent.com/LW5ARvJYm4RgLM066KCa2sVdMpjYry4s46asAlY5FXYgcepu9-pWbURX4plr2OtiRbM0YV659rpjK8rgf4PPlQs9TrlTWXedtNEYUUIuAaXf2zKHV_PD1kIFdcbMn1gaFzfEhMOuZd5lpjcjgawtOshln0uaijZu7MR6F6XradSrPEgmew3jxOQ546PRxRJGG_C2MrvuUHt_3TT1D3XdCESm1bz28r7_ubWIDFizP_27hCYOwMSJxhp1gML1_yotBF5Roas5hgVi96472RuTAGgKhvAJPvCX1tlZ4tmAJxc3Vpl1wxeAOwADWod4t-a8BlJmCZUK_18KwjU2tKvTvHyw7DRDDbZsE87KdIZWzSMInnOIWEWMW0wV-1UbjrHbWxS95f73TzfY2BoekPMra9CFt9BYqBVOIV6AoO7_qoOKweCsTVZQj7YoMKd3vPNlOgwe8afvSHqclKyyZeCxoaWRwhPq3DrvYptv3vGoOYHEhu_DpsnMK0AHnG9pG579JZGML0MwH7dWHig6yL3M1muqHA1RmKXLfupGUv-Vd1jC2vCDIGS70DM1MExsXZwEny0oibBOOvRwEJdhu8ZwFaZ1RTRQAA3PdGSKxo3tEageCaJbYU8qx5TweqfLWaQ4j6BTzpzbFj9LhZBrnsQmtX536dPmN1GeWEnBxcCB=w2476-h1522-no)

**You can also monitor the ethernet interface by clicking the last checkbox at the bottom of the screen. Click 'save.'**

* **You can add your graphs to the trees for easy viewing by clicking trees in the left console sidebar. Console > Trees**

![](https://lh3.googleusercontent.com/hmGV_fO0LBxilKnE5_VpvnmkPTrLG1Q9FwiEi-j-YxyYC3IVyRzy_A5UMu3QNiWiRkv9onqYqrowkuVdM3QHJMPIbZRpSdRoZsS7HodwOe5mQ0qW5qrOKF7_u5b7v8J8bkiyKezOb1pq_JYU84XYe0KbRKqlG2e042ptd0A3q2fD04boYFgWc0Yhkn4S9OOJHHhn_LGypobbAbOLEyKijquLSYqu7u1lYedTn-KMjuE9NWSbCkLSKonjz8VT25F29U1Zvu6vvWzbpWJprm36jMDvqJ_0JxGLWrV7G3wzMVWx9xQCRM_dKl9gp3h0T2RPcYKpIxfunt4axCibmwghRhnrA2sMtYddxn_r4UFq32lfLPWAlxVS7LGSi7RHL-bqVzFUTUnFOovSL8QaIZa1ZWSLEwdf2mqRturBgXdP-Zo_TADBcqO_DfG0Uz5-1y-83uxwzN2gWX904Nv7ZhuotoZ07m3rtGVHArGF6KthsEh0wNWL5qqzdXy6AnlR-p6vplbXiHrBG_lGikgGsag1vjJMzXF01nLq4TUvMPeU_VpjLKkQFU0Z0V3AN4Gbb9GMgAZTJL3wClLEj8rq9ytH3-kFFKim_chbFw4Z2JxrNKAdp1oN--ATFSCj6R8hOz9nS794TahyROKWJk4OZNJzIiiaj23tAN5bbEJwi_yY=w2798-h1622-no)

* **Finally, you can see your graphs by clicking 'Graphs' above the sidebar. The graphs will take a while to populate and there is no way to speed this up. Patience is a virtue....**

![](https://lh3.googleusercontent.com/1464ADlBnLJtK6Qt3uySKyGd0f7uw2ysMVqCQLZd9IJ_Aio87_zKdei4a6CDQmgKX-iQS9RNHiH-TwltCWcuiEwPD4DYvkKII9AtFVSq3GivnKc5aNflTodCaQEmznG--9JR9jk-pU0oZJze7IUrMABRIH_2A6leNXGbYjaDQHKBu3cygd5C9a8IpLJCLPSjP50h9W-X8R0ka0JEFsYEV937KIulwHiloDf2fHVRk21RD71SzjcCSjP3qjphEzn7EQEvqmZUjDzizfvyvWw5iA8L-5BClGSXpqb5t_EZpBtZ91hxPxYWxQjbA8G0eRUnS-8C3rEbfMTxeqYk__G6gnewPJwQjhR4XQPBhBi1KkI1Z1gF2CAoq7WipRQ4xu-c-Z9DJIsEm4fMNt4Jl9pjfgDVf5IIGmsRuEy6146DdsobTgeqdR6R33YXal3_vo2bjzXVd8tQlWs2XF_SDEyh07GhDBOMV2NAbeimu8SgwkUXlMENYx7utDHY8YHIstLW7SmzYp_COLPmJT0qi81GaOJpjim_erFJB2QPLYb_vz8KkN3z8mtVlI5MwyAfkM2EGJizX6nBarHO4Ptf2tVCJrceSr9KsUijViAg16qHCfRI2gdi1vS_obc3N9Eep2mM-4AGh_NPy3_g6Nib3bE0QGo-3drmoMn41YdxEtQt=w2788-h1574-no)
