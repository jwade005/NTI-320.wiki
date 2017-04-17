![](https://www.theurbanpenguin.com/wp-content/uploads/2016/09/nagios-core.png)


## Read section 1.4.2 of the Nagios book and document how you would test a nagios plugin on a remote host.

Each Nagios plugin is an independent and executable program. They can be run from the command line using `./`.

An important plugin for Nagios is the `check_icmp` plugin. It checks whether another computer can be reached via ping, and it is the only plugin to be used both as a service check and a host check. If it is not working correctly, Nagios will not work correctly either, since the system cannot perform any service checks as long as it categorizes a host as "down."

To test the `check_icmp` plugin, navigate to the plugin directory:

`cd /usr/lib64/nagios/plugins`

Then, use the following command:

`./check_icmp -H <remote.client.ip.address>`

Example output:

    [root@nagios-a plugins]# 
    [root@nagios-a plugins]# ./check_icmp -H 10.138.0.4
    OK - 10.138.0.4: rta 0.335ms, lost 0%|rta=0.335ms;200.000;500.000;0; pl=0%;40;80;; rtmax=1.117ms;;;; rtmin=0.124ms;;;; 
    [root@nagios-a plugins]# 

The -H flag tells `check_icmp` that a host target is specified by IP address. You can see more options by using this command to display a limited help:

`./check_icmp -h`

    [root@nagios-a plugins]# ./check_icmp -h
    Copyright (c) 2005 Andreas Ericsson <ae@op5.se>
    Copyright (c) 2005-2008 Nagios Plugin Development Team
    	<devel@nagios-plugins.org>



    Usage:
     check_icmp [options] [-H] host1 host2 hostN

    Options:
     -h, --help
        Print detailed help screen
     -V, --version
        Print version information
     --extra-opts=[section][@file]
        Read options from an ini file. See
        https://www.nagios-plugins.org/doc/extra-opts.html
        for usage and examples.
     -H
        specify a target
     -w
        warning threshold (currently 200.000ms,40%)
     -c
        critical threshold (currently 500.000ms,80%)
     -s
        specify a source IP address or device name
     -n
        number of packets to send (currently 5)
     -i
        max packet interval (currently 80.000ms)
     -I
        max target interval (currently 0.000ms)
     -m
        number of alive hosts required for success
     -l
        TTL on outgoing packets (currently 0)
     -t
        timeout value (seconds, currently  10)
     -b
        Number of icmp data bytes to send
        Packet size will be data bytes + icmp header (currently 68 + 8)
     -v
        verbose

    Notes:
     The -H switch is optional. Naming a host (or several) to check is not.

     Threshold format for -w and -c is 200.25,60% for 200.25 msec RTA and 60%
     packet loss.  The default values should work well for most users.
     You can specify different RTA factors using the standardized abbreviations
     us (microseconds), ms (milliseconds, default) or just plain s for seconds.

     The -v switch can be specified several times for increased verbosity.

    Send email to help@nagios-plugins.org if you have questions regarding use
    of this software. To submit patches or suggest improvements, send email to
    devel@nagios-plugins.org


**These procedures can be used to test any Nagios Plugin on a remote host.**

## Read all of Chapter 2 and outline how you would design your object/config files for a large site.  What components will you need?

This is my current `/etc/nagios` directory:

    [root@nagios-a nagios]# tree
    .
    ├── cgi.cfg
    ├── conf.d
    │   ├── cacti-a.cfg
    │   └── test-1-nti320.cfg
    ├── nagios.cfg
    ├── nrpe.cfg
    ├── objects
    │   ├── commands.cfg
    │   ├── contacts.cfg
    │   ├── localhost.cfg
    │   ├── printer.cfg
    │   ├── switch.cfg
    │   ├── templates.cfg
    │   ├── timeperiods.cfg
    │   └── windows.cfg
    ├── passwd
    └── private
        └── resource.cfg

For simplicity, I have placed the `.cfg` files in the `/etc/nagios/conf.d` directory to be read by Nagios. So far, I have the `cacti-a.cfg` and `nagios.cfg` files for the remote hosts on my network. The `localhost.cfg` is in the `/etc/nagios/objects` directory for monitoring nagios.

## For larger organizations, there are configuration options for a more organized structure. This makes it easier to keep track of files and the locations both physically and in the directories of Nagios itself. 

Inside the `/etc/nagios/nagios.cfg` file, there is a section like the following:

    # OBJECT CONFIGURATION FILE(S)
    # These are the object configuration files in which you define hosts,
    # host groups, contacts, contact groups, services, etc.
    # You can split your object definitions across several config files
    # if you wish (as shown below), or keep them all in a single config file.

    # You can specify individual object config files as shown below:
    cfg_file=/etc/nagios/objects/commands.cfg
    cfg_file=/etc/nagios/objects/contacts.cfg
    cfg_file=/etc/nagios/objects/timeperiods.cfg
    cfg_file=/etc/nagios/objects/templates.cfg

    # Definitions for monitoring the local (Linux) host
    cfg_file=/etc/nagios/objects/localhost.cfg

    # Definitions for monitoring a Windows machine
    #cfg_file=/etc/nagios/objects/windows.cfg

    # Definitions for monitoring a router/switch
    #cfg_file=/etc/nagios/objects/switch.cfg

    # Definitions for monitoring a network printer
    #cfg_file=/etc/nagios/objects/printer.cfg


    # You can also tell Nagios to process all config files (with a .cfg
    # extension) in a particular directory by using the cfg_dir
    # directive as shown below:

    #cfg_dir=/etc/nagios/servers
    #cfg_dir=/etc/nagios/printers
    #cfg_dir=/etc/nagios/switches
    #cfg_dir=/etc/nagios/routers

    cfg_dir=/etc/nagios/conf.d

It allows you to specify locations for your object, host, and command definitions. You can also specify directories for types of hosts to be monitored and even locations with host subdirectories. Here is an example of the organized directory structure with locations in Atlanta and Seattle:

    [root@nagios-a nagios]# tree
    .
    ├── cgi.cfg
    ├── conf.d
    │   ├── cacti-a.cfg
    │   └── test-1-nti320.cfg
    ├── nagios.cfg
    ├── nrpe.cfg
    ├── objects
    │   ├── commands.cfg
    │   ├── atlanta
    │   │   ├── contacts.cfg
    │   │   ├── localhost.cfg
    │   │   ├── printers
    │   │       └── reception_printer.cfg
    │   │       └── 1st_floor_printer.cfg
    │   │       └── mailroom_printer.cfg
    │   │       └── 2nd_floor_printer.cfg
    │   │   ├── switches
    │   │       └── switch1.cfg
    │   │       └── switch2.cfg
    │   │       └── switch3.cfg
    │   │       └── switch4.cfg
    │   │   ├── servers
    │   │       └── server-1st-floor.cfg
    │   │       └── server-2nd-floor.cfg
    │   │       └── server-test.cfg
    │   │       └── server-website.cfg
    │   │       └── server-nfs.cfg
    │   │   ├── commands.cfg
    │   │   └── windows
    │   │       └── host1.cfg
    │   │       └── reception2.cfg
    │   │       └── host3.cfg
    │   │       └── host4.cfg
    │   ├── seattle
    │   │   ├── contacts.cfg
    │   │   ├── localhost.cfg
    │   │   ├── printers
    │   │       └── reception_printer.cfg
    │   │       └── 1st_floor_printer.cfg
    │   │       └── mailroom_printer.cfg
    │   │       └── 2nd_floor_printer.cfg
    │   │   ├── switches
    │   │       └── switch1.cfg
    │   │       └── switch2.cfg
    │   │       └── switch3.cfg
    │   │       └── switch4.cfg
    │   │   ├── servers
    │   │       └── server-1st-floor.cfg
    │   │       └── server-2nd-floor.cfg
    │   │       └── server-test.cfg
    │   │       └── server-website.cfg
    │   │       └── server-nfs.cfg
    │   │   ├── commands.cfg
    │   │   └── windows
    │   │       └── host1.cfg
    │   │       └── reception2.cfg
    │   │       └── host3.cfg
    │   │       └── host4.cfg
    ├── passwd
    └── private
        └── resource.cfg

## Keep in mind, the directories would need to be specified on the `nagios.cfg` file.