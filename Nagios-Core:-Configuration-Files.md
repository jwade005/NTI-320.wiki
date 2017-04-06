![](https://www.theurbanpenguin.com/wp-content/uploads/2016/09/nagios-core.png)
# Configuration Files and Where to Find Them

## Main Configuration File

The main configuration file contains a number of directives that affect how the Nagios Core daemon operates. This config file is read by both the Nagios Core daemon and the CGIs. This is where you're going to want to get started in your configuration adventures.

Main Config File Location:

    /usr/local/nagios/etc/nagios.cfg

Main Config File Options: https://assets.nagios.com/downloads/nagioscore/docs/nagioscore/4/en/configmain.html

## Resource File(s)

Resource files can be used to store user-defined macros. The main point of having resource files is to use them to store sensitive configuration information (like passwords), without making them available to the CGIs.

You can specify one or more optional resource files by using the resource_file directive in your main configuration file.

Format:

    resource_file=<file_name>

Example:

    resource_file=/usr/local/nagios/etc/resource.cfg

This is used to specify an optional resource file that can contain $USERn$ macro definitions. $USERn$ macros are useful for storing usernames, passwords, and items commonly used in command definitions (like directory paths). The CGIs will not attempt to read resource files, so you can set restrictive permissions (600 or 660) on them to protect sensitive information. You can include multiple resource files by adding multiple resource_file statements to the main config file - Nagios will process them all. See the sample resource.cfg file in the sample-config/ subdirectory of the Nagios distribution for an example of how to define $USERn$ macros.

## Object Definition Files

Object definition files are used to define hosts, services, hostgroups, contacts, contact groups, commands, etc. This is where you define all the things you want monitor and how you want to monitor them.

You can specify one or more object definition files by using the cfg_file and/or cfg_dir directives in your main configuration file.

Object Definition Files location:

    /usr/local/nagios/etc/objects/

Object Definitions Resource: https://assets.nagios.com/downloads/nagioscore/docs/nagioscore/3/en/objectdefinitions.html

## CGI Configuration File

The CGI configuration file contains a number of directives that affect the operation of the CGIs. It also contains a reference the main configuration file, so the CGIs know how you've configured Nagios and where your object defintions are stored.

CGI Configuration File location:

    /usr/local/nagios/etc/cgi.cfg

CGI Configuration File Options: https://assets.nagios.com/downloads/nagioscore/docs/nagioscore/4/en/configcgi.html