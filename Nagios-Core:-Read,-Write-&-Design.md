![](https://www.theurbanpenguin.com/wp-content/uploads/2016/09/nagios-core.png)


## Read section 1.4.2 of the Nagios book and document how you would test a nagios plugin on a remote host.

Each Nagios plugin is an independent and executable program. They can be run from the command line using `./`.

An important plugin for Nagios is the `check_icmp` plugin. It checks whether another computer can be reached via ping, and it is the only plugin to be used both as a service check and a host check. If it is not working correctly, Nagios will not work correctly either, since the system cannot perform any service checks as long as it categorizes a host as "down."

To test the `check_icmp` plugin, navigate to the plugin directory:

`cd /usr/lib64/nagios/plugins`

Then, use the following command:

`./check_icmp -H <remote.client.ip.address>`

The -H flag tells `check_icmp` that a host target is specified by IP address. You can see more options by using this command to display a limited help:

`check_icmp -h`

These procedures can be used to test any Nagios Plugin on a remote host.

## Read all of Chapter 2 and outline how you would design your object/config files for a large site.  What components will you need?

